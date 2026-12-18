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

### 4A. Step 1A — Who Are You? (The 3 Identity Types in Entra ID)

Think of **Microsoft Entra ID** (formerly Azure AD) as your company's master ID badge office. Instead of giving out shared database passwords, Entra ID issues **three kinds of badges** depending on who is logging in:

1. **Humans & Security Groups**: Employees logging in with email + MFA (plus **PIM** for temporary 1–4 hr admin access).
2. **Managed Identity (MI)**: An automatic badge Azure gives to an Azure service (like ADF or an App) so it logs in with **zero passwords**.
3. **Service Principal (via OIDC)**: A badge for external tools like GitHub Actions or Azure DevOps to deploy into Azure without storing expiring client secrets.

```mermaid
flowchart TD
    TENANT(["Microsoft Entra ID Tenant<br/>(Master ID Badge Office)"])
    TENANT --> HUM["1. Humans & Groups<br/>(+ MFA & PIM Just-In-Time)"]
    TENANT --> MI["2. Managed Identity<br/>(For Azure Services: ADF, Apps)"]
    TENANT --> OIDC["3. Service Principal (OIDC)<br/>(For CI/CD: GitHub, Azure DevOps)"]
```

| Identity Term | What It Means in Plain English |
| :--- | :--- |
| **Entra ID Tenant** | Your company's master ID directory (the login system all your Azure subscriptions trust). |
| **Subscription** | Your Azure billing boundary and folder for resources (e.g., Dev, UAT, Prod). |
| **Managed Identity (MI)** | An automatic ID badge Azure gives to a service (like ADF or an App) so it logs in with **zero passwords**. |
| **Service Principal** | A login badge for external tools like GitHub Actions or Azure DevOps to deploy into Azure. |
| **PIM (Just-In-Time)** | Temporary admin access (e.g., 2 hours with MFA) instead of leaving someone as permanent `Owner`. |

---

### 4B. Step 1B — How Passwordless Auth Works at Runtime

Once a service like **ADF** or **Databricks** has a Managed Identity badge, here is what happens every time a pipeline runs—without any password stored in code:

1. **Get a temporary pass**: ADF asks Entra ID for a short-lived OAuth2 token using its Managed Identity.
2. **Fetch external secrets (if needed)**: If it needs an external API key (not an Azure service), it shows that token to **Key Vault** to grab the secret at runtime.
3. **Connect privately**: It talks to **ADLS** or **Azure SQL** over a **Private Endpoint** (no public internet), and the target checks **RBAC / ACLs** before returning data.

```mermaid
sequenceDiagram
    participant APP as ADF / Databricks
    participant ID as Entra ID (MI)
    participant KV as Key Vault
    participant DATA as ADLS / SQL (Private Endpoint)
    APP->>ID: 1. Request short-lived token
    ID-->>APP: Scoped OAuth2 token
    APP->>KV: 2. Fetch external secret (optional)
    APP->>DATA: 3. Read data over Private Endpoint (RBAC/ACL checked)
```

---

### 5A. Step 2A — Where Can You Touch? (Scope Inheritance)

Azure permissions flow **top-down** like nested folders. Granting a role at a parent level (like `Subscription`) automatically applies to every Resource Group and service underneath it.

```mermaid
flowchart LR
    MG["Management Group"] --> SUB["Subscription"] --> RG["Resource Group"] --> RES["Resource (ADLS / SQL / KV)"]
```

**Rule:** Assign permissions at the **lowest scope** possible (usually the Resource Group or single Resource), never at the Subscription level unless you truly mean "everything."

---

### 5B. Step 2B — What Can You Touch? (Control Plane vs. Data Plane)

Azure splits **managing a service** (Control Plane) from **reading the data inside it** (Data Plane). That is why `Contributor` can resize or delete a Storage Account in the Portal, yet still gets `403 Access Denied` when reading files inside it.

```mermaid
flowchart TD
    ID(["Entra Identity (Group / MI / SP)"]) --> SPLIT{{"Two Permission Planes"}}
    SPLIT -->|"Manage service in Portal"| CTRL["Control Plane (Azure RBAC)<br/>Owner | Contributor | Reader"]
    SPLIT -->|"Read / write data inside"| DATA["Data Plane (Service Roles)<br/>ADLS: Storage Blob Data Contributor<br/>KV: Key Vault Secrets User | SQL: db_datareader"]
```

**Catch:** A **Private Endpoint** only puts your service inside a locked private network so the public internet cannot reach it—it never replaces RBAC badge checks.

---

### 6. Step 3 — Visual Walkthrough: Azure Portal → `Sales-SQL-DB`

Follow one concrete request from the **Azure Portal** (`rg-sales-prod`) down into **one database (`Sales-SQL-DB`)**. Notice how Portal roles manage the server box, while SQL roles control the tables inside.

```mermaid
flowchart TD
    PORTAL(["Azure Portal: rg-sales-prod<br/>(Control Plane)"])
    PORTAL -->|"View only"| R["Reader"]
    PORTAL -->|"Create / resize / delete"| C["Contributor"]
    PORTAL -->|"Assign IAM roles"| U["User Access Admin"]
    PORTAL -->|"Full Portal + IAM"| O["Owner"]

    C -->|"Network traffic"| PE{{"Private Endpoint<br/>(Private Network Door)"}}
    O -->|"Network traffic"| PE
    PE -->|"Pass RBAC + SQL auth"| DB(["Inside Sales-SQL-DB<br/>(Data Plane)"])

    DB -->|"Full SQL + DDL"| DBO["db_owner"]
    DB -->|"Read all tables"| DBR["db_datareader"]
    DB -->|"Run procs only (Prod App)"| APP["WebAppRole"]
```

**Catch:** Being `Contributor` on `rg-sales-prod` lets you delete `Sales-SQL-DB`, but **does not** let you `SELECT` a single row inside it. Even `db_owner` inside SQL cannot read **Always Encrypted** columns without Key Vault access.

| Layer | Role | Can Do | Cannot Do |
| :--- | :--- | :--- | :--- |
| **Portal (Control)** | **`Reader`** | View settings, CPU metrics, and logs. | Cannot edit/delete `Sales-SQL-DB` or read table rows. |
| **Portal (Control)** | **`Contributor`** | Create, resize, restart, or delete `Sales-SQL-DB`. | **Cannot** assign IAM roles; **cannot** read SQL rows by default. |
| **Portal (Control)** | **`User Access Admin`** | Assign IAM roles in Access Control (IAM). | Cannot create, edit, or delete resources. |
| **Portal (Control)** | **`Owner`** | Full `Contributor` + `User Access Admin`. | Cannot bypass **Always Encrypted** (keys live in Key Vault). |
| **Inside DB (Data)** | **`db_owner`** | Create/drop tables, run any query, manage DB users. | Cannot decrypt **Always Encrypted** without Key Vault access. |
| **Inside DB (Data)** | **`db_datareader`** | Run `SELECT` on all tables and views. | Cannot `INSERT`, `UPDATE`, `DELETE`, or `DROP`. |
| **Inside DB (Data)** | **`WebAppRole`** | Call `EXEC dbo.usp_PlaceOrder`; see own tenant rows (RLS). | Cannot run `SELECT *` on raw tables; sees masked emails (DDM). |
