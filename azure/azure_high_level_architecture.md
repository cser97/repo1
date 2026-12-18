# Azure High-Level Architecture (Visual Map)

A big-picture visual reference ordered in two halves: **Data & Delivery Flows** first, followed by **Security & Roles (`Who → Where → What`)** so every diagram builds cleanly on the previous one.

---

## Part 1: Data, Apps & Delivery Flows

### 1. Analytical Lakehouse & Medallion Flow

Enterprise data arrives in both overnight batches and live streams. Funneling **both** into immutable raw storage (**Bronze**) before transforming (**Silver & Gold**) lets you replay any pipeline without re-querying source systems.

```mermaid
flowchart TD
    ONP[/"On-Prem / ERP / Files"/] -->|"1. Ingest (ADF / SHIR)"| ADLS[("2. Bronze: ADLS Gen2 / OneLake<br/>Immutable Raw Files")]
    API[/"APIs / Telemetry"/] -->|"1. Stream (Event Hubs)"| ADLS
    ADLS -->|"3. Transform (Databricks / Fabric)"| GOLD[("3. Silver & Gold Delta<br/>+ Unity Catalog")]
    GOLD -->|"4. Serve BI (Direct Lake)"| PBI(["Power BI / Users"])
    GOLD -->|"4. Serve Mart"| SQL[("Azure SQL DB")]
```

**Catch:** Keep **ADF** ingestion boring and cheap—never put heavy business transforms in ADF or SQL stored procedures before **Bronze**. Push bulk aggregations into **Gold** and **Direct Lake** instead of copying terabytes into **Azure SQL DB**.

---

### 2. Operational Apps & Serverless

Customer-facing apps need millisecond responses and cannot wait for a Spark cluster to spin up. Operational traffic stays on **Azure SQL DB** or **Cosmos DB**, while **Azure Functions** handles event webhooks and archives raw JSON to the lakehouse.

```mermaid
flowchart LR
    USR(["End Users"]) -->|"HTTPS"| APP(["App Service / Container Apps"])
    APP -->|"Relational OLTP"| SQL[("Azure SQL DB")]
    APP -->|"Fast JSON Key-Value"| COS[("Cosmos DB")]
    HOOK[/"Webhooks / Queues"/] -->|"Trigger"| FN[["Azure Functions"]]
    FN -->|"Upsert"| COS
    FN -->|"Archive raw JSON"| ADLS[("ADLS Gen2 / OneLake")]
```

**Catch:** Never point live apps at your analytical lakehouse. Pay for **Azure SQL DB** when you need strict transactions, and **Cosmos DB** when you need single-digit-millisecond JSON lookups.

---

### 3. CI/CD Promotion Flow (Azure DevOps)

Never edit pipelines or schemas directly in Production. **Build once, promote many**—compile artifacts once from `Dev`, deploy to `UAT`, pause at an approval gate, and promote the exact same artifact to `Prod`.

```mermaid
flowchart LR
    DEV(["Dev Branch"]) -->|"Pull Request"| BUILD{{"CI Build Once"}}
    BUILD -->|"ARM / DABs / .dacpac"| UAT[["UAT Environment"]]
    UAT --> GATE{"Approval Gate"}
    GATE -->|"Approved"| PROD[("Production")]
```

**Why this matters:** Swap connection strings per environment using **variable groups** and keep approval gates locked in the DevOps UI so feature branches cannot bypass them.

---

## Part 2: Security & Roles (`Who → Where → What`)

### 4. Step 1 — Who Are You? (Entra ID & Passwordless Auth)

Before any permission is checked, **Microsoft Entra ID** (formerly Azure AD) serves as the single identity directory for all humans, apps, and pipelines—replacing hardcoded passwords with short-lived tokens.

```mermaid
flowchart TD
    TENANT(["Microsoft Entra ID Tenant<br/>(Single Identity Directory)"])
    TENANT --> HUM["Humans & Security Groups<br/>(+ MFA & PIM Just-In-Time)"]
    TENANT --> MI["Managed Identity<br/>(Azure-rotated, zero secrets)"]
    TENANT --> OIDC["App Registration -> Service Principal<br/>(OIDC Federation for CI/CD)"]
```

```mermaid
sequenceDiagram
    participant APP as ADF / Databricks
    participant ID as Entra ID (MI)
    participant KV as Key Vault
    participant DATA as ADLS / SQL (Private Endpoint)
    APP->>ID: Request short-lived token
    ID-->>APP: Scoped OAuth2 token
    APP->>KV: Fetch external secret (optional)
    APP->>DATA: Read data over Private Endpoint (RBAC/ACL checked)
```

| Identity Term | Plain-English Rule | Production Gotcha |
| :--- | :--- | :--- |
| **Tenant vs. Subscription** | **Tenant** = identity directory; **Subscriptions** = billing/resource boundaries | Moving a subscription to a new Tenant breaks existing RBAC assignments. |
| **App Reg vs. Service Principal** | **App Registration** = blueprint; **Service Principal** = local identity | Always assign RBAC roles to the **Service Principal**. |
| **Managed Identity (MI)** | Service Principal whose credentials Azure rotates automatically | **System-assigned** = 1:1 with resource; **User-assigned** = shared across apps. |
| **PIM (Just-In-Time)** | Users are **Eligible** for admin roles, not permanently active | Forces MFA + justification + 1–4 hr expiry before Prod changes. |

---

### 5. Step 2 — Where & What Can You Touch? (Scope & Two Planes)

Azure RBAC inherits **top-down** by scope, and splits **managing the resource** (Control Plane) from **reading data inside it** (Data Plane)—which is why `Contributor` still gets `403` when reading Storage or Key Vault data.

```mermaid
flowchart LR
    MG["Management Group"] --> SUB["Subscription"] --> RG["Resource Group"] --> RES["Resource (ADLS / SQL / KV)"]
```

```mermaid
flowchart TD
    ID(["Entra Identity (Group / MI / SP)"]) --> SPLIT{{"Two Separate Permission Planes"}}
    SPLIT -->|"Manage the resource (Portal / ARM)"| CTRL["Control Plane (Azure RBAC)<br/>Owner | Contributor | Reader | User Access Admin"]
    SPLIT -->|"Read / write actual data"| DATA["Data Plane (Service-Specific)<br/>ADLS: Storage Blob Data Contributor<br/>KV: Key Vault Secrets User<br/>Databricks: Unity Catalog (USE/SELECT)<br/>SQL: db_datareader / Custom Role"]
```

**Catch:** Think of the **Control Plane** as holding keys to rename or delete the filing cabinet, while the **Data Plane** controls who can open the folders inside. A **Private Endpoint** only hides the network door—it never replaces RBAC.

---

### 6. Step 3 — Concrete Walkthrough: Portal → `Sales-SQL-DB`

Follow one real example from the **Azure Portal** (`rg-sales-prod`) down into **one database (`Sales-SQL-DB`)** to see the two planes in action.

```mermaid
flowchart TD
    P["1. Portal IAM on rg-sales-prod (Control Plane)<br/>Reader (view) | Contributor (resize/delete) | User Access Admin (grant roles) | Owner (all)"]
    P -->|"Connect inside the database"| DB["2. Inside Sales-SQL-DB (Data Plane)<br/>db_owner (full SQL) | db_datareader (SELECT) | WebAppRole (EXEC proc only)"]
```

| Layer | Role | Can Do | Cannot Do |
| :--- | :--- | :--- | :--- |
| **Portal (Control)** | **`Reader`** | View settings, CPU metrics, and logs. | Cannot edit/delete `Sales-SQL-DB` or read table rows. |
| **Portal (Control)** | **`Contributor`** | Create, resize, restart, or delete `Sales-SQL-DB`. | **Cannot** assign IAM roles; **cannot** read SQL rows by default. |
| **Portal (Control)** | **`User Access Admin`** | Assign IAM roles in Access Control (IAM). | Cannot create, edit, or delete resources. |
| **Portal (Control)** | **`Owner`** | Full `Contributor` + `User Access Admin`. | Cannot bypass **Always Encrypted** (keys live in Key Vault). |
| **Inside DB (Data)** | **`db_owner`** | Create/drop tables, run any query, manage DB users. | Cannot decrypt **Always Encrypted** without Key Vault access. |
| **Inside DB (Data)** | **`db_datareader`** | Run `SELECT` on all tables and views. | Cannot `INSERT`, `UPDATE`, `DELETE`, or `DROP`. |
| **Inside DB (Data)** | **`WebAppRole`** | Call `EXEC dbo.usp_PlaceOrder`; see own tenant rows (RLS). | Cannot run `SELECT *` on raw tables; sees masked emails (DDM). |
