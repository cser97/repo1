# Azure High-Level Architecture (Visual Map)

A standalone, big-picture visual reference covering how your core Azure data services, security mechanisms, CI/CD flows, and access roles fit together end to end.

---

## 1A. Analytical Data Platform (Batch & Lakehouse)

Enterprise data rarely arrives in one shape — some sits inside on-prem databases you pull overnight, while other feeds stream in continuously from apps and devices. Rather than building separate pipelines and storage silos for each source, this flow funnels **both** paths into one shared lakehouse before serving dashboards and marts.

```mermaid
flowchart TD
    ONP[/"On-Prem / ERP / Files"/] -->|"SHIR / Batch copy"| ADF[["ADF"]]
    API[/"APIs / Telemetry"/] -->|"Live stream"| EH[["Event Hubs / Service Bus"]]
    ADF -->|"Raw Parquet / CSV"| ADLS[("ADLS Gen2 / OneLake")]
    EH -->|"Capture events"| ADLS
    ADLS -->|"Read Bronze"| DBX[["Databricks / Fabric / Synapse"]]
    DBX -->|"Write Silver & Gold"| GOLD[("Curated Gold Delta")]
    GOLD -->|"Direct Lake / Import"| PBI[("Power BI Semantic Model")]
    GOLD -->|"Publish data mart"| SQL[("Azure SQL DB")]
    PBI -->|"DAX queries"| DASH(["Reports / Users"])
```

**Why this matters in production:** The lakehouse is not just cheap storage — landing raw data in **ADLS Gen2 / OneLake** first means a bad transform never destroys your source history, so you can wipe and replay downstream tables anytime. The real cost trap happens at the serving layer: push heavy aggregations into **Gold** and **Direct Lake** instead of copying terabytes into **Azure SQL DB**, which is priced for fast serving rather than bulk analytics.

---

## 1B. Operational Apps, Serverless & CI/CD

Live customer apps have completely different latency needs than BI dashboards — a checkout API cannot wait ten seconds for a Spark cluster to spin up. This architecture separates fast transactional traffic and short event-driven tasks onto dedicated operational services while keeping deployments automated from one place.

```mermaid
flowchart LR
    USR(["End Users / Clients"]) -->|"HTTPS requests"| APP(["App Service / Container Apps"])
    APP -->|"OLTP reads / writes"| SQL[("Azure SQL DB")]
    APP -->|"Fast JSON lookups"| COS[("Cosmos DB (NoSQL)")]
    HOOK[/"Webhooks / Queues"/] -->|"Event trigger"| FN[["Azure Functions"]]
    FN -->|"Upsert doc"| COS
    FN -->|"Archive raw JSON"| ADLS[("ADLS Gen2 / OneLake")]
    ADO[["Azure DevOps"]] -.->|"Deploy containers"| APP
    ADO -.->|"Deploy code"| FN
    ADO -.->|"Deploy .dacpac"| SQL
```

**Catch:** Never point operational apps directly at your analytical lakehouse, and avoid running complex joins inside **Cosmos DB** — pay for **Azure SQL DB** when you need strict relational transactions and **Cosmos DB** when you need single-digit-millisecond key/JSON lookups. The quiet hero here is archiving raw webhook JSON from **Azure Functions** straight to **ADLS**, giving data engineers a clean replay log without taxing the live app database.

---

## 2. Authentication, Secrets & Network Mechanisms

Hardcoding database passwords in pipelines or exposing storage accounts to the public internet are the two fastest ways to fail a security review. This sequence shows how Azure services prove who they are, fetch only the secrets they genuinely need, and talk to data without ever touching public routing.

```mermaid
sequenceDiagram
    participant ADF as ADF / Databricks
    participant ID as Entra ID (MI / SP)
    participant KV as Key Vault
    participant DATA as ADLS / Azure SQL
    ADF->>ID: Request short-lived token (Managed Identity)
    ID-->>ADF: Return scoped OAuth2 token
    ADF->>KV: Fetch external API secret (via token)
    KV-->>ADF: Return secret value at runtime
    ADF->>DATA: Query over Private Endpoint (no public IP)
    DATA-->>ADF: Return data after RBAC / ACL check
```

**Why this matters in production:** Think of **Managed Identity** as an employee badge issued by the building itself — there is no password to rotate, leak in Git, or forget when an engineer leaves. The common gotcha is assuming a **Private Endpoint** replaces permissions: networking only hides the door from the internet, so **RBAC / ACL checks** still block your pipeline until you grant explicit data-plane access.

---

## 3. Medallion Layers & Tool Ownership

When every team runs transforms in the same place where raw files land, one buggy script can corrupt source data and stall every dashboard downstream. Splitting the platform into clear ownership layers keeps ingestion simple, isolates heavy compute, and lets each tool do the one job it is built for.

```mermaid
flowchart TB
    subgraph TOP[" "]
        direction LR
        subgraph L1["1. Ingest"]
            direction TB
            A1[["ADF Copy / SHIR"]]
            A2[["Event Hubs / APIs"]]
        end
        subgraph L2["2. Bronze (Raw)"]
            direction TB
            B1[("ADLS Gen2 / OneLake")]
            B2[/"Immutable JSON / CSV"/]
        end
        L1 --> L2
    end

    subgraph BOT[" "]
        direction LR
        subgraph L3["3. Silver & Gold"]
            direction TB
            C1[["Databricks / Fabric"]]
            C2[("Delta Lake + Unity Catalog")]
        end
        subgraph L4["4. Serve"]
            direction TB
            D1[("Azure SQL DB")]
            D2(["Power BI / Direct Lake"])
        end
        L3 --> L4
    end

    TOP --> BOT
    style TOP fill:none,stroke:none
    style BOT fill:none,stroke:none
```

**Catch:** The biggest mistake teams make is stuffing business rules into **ADF** mapping data flows or SQL stored procedures instead of keeping **Bronze** boring and immutable. Keep ingestion dumb and cheap so you can always re-derive **Silver** and **Gold** in Spark when business definitions change — without ever asking the source team for another historical backfill.

---

## 4. CI/CD Promotion Flow (Azure DevOps)

Editing pipelines, notebooks, or SQL tables directly inside a Production portal works until someone overwrites a live job on a Friday afternoon with no rollback plan. This flow enforces one disciplined path from a developer's branch through automated packaging and human approval before anything touches Production.

```mermaid
flowchart LR
    DEV(["Dev Branch"]) -->|"Pull Request"| BUILD{{"CI Build & Test"}}
    BUILD -->|"ARM Template"| ADF_D[["ADF (UAT -> Prod)"]]
    BUILD -->|"DABs Bundle"| DBX_D[["Databricks (UAT -> Prod)"]]
    BUILD -->|"SQL .dacpac"| SQL_D[["Azure SQL (UAT -> Prod)"]]
    ADF_D --> GATE{"Approval Gate"}
    DBX_D --> GATE
    SQL_D --> GATE
    GATE -->|"Approved"| PROD[("Production")]
```

**Why this matters in production:** The core rule is **build once, promote many** — you never re-export from Git when deploying to Prod, because a hidden drift between UAT and Prod defeats the whole point of testing. Use **variable groups** to swap connection targets per environment and keep approval gates in the DevOps UI so a feature branch cannot quietly disable them.

---

## 5. Roles & Access Control (Scope, Identities & Two Planes)

One of the most confusing Azure bugs is having `Owner` or `Contributor` on a storage account or Key Vault and still getting a `403 Access Denied` error when reading data. That happens because Azure RBAC inherits **top-down** by scope, and splits **managing the resource** from **reading the data inside it** across two separate permission planes.

```mermaid
flowchart TD
    SCOPE(["RBAC Inheritance (Top-Down)"])
    SCOPE --> MG["Management Group"] --> SUB["Subscription"] --> RG["Resource Group"] --> RES["Resource (ADLS / SQL / KV)"]

    ID(["Entra ID Identities"])
    ID -->|"Humans"| GRP["Entra Security Groups"]
    ID -->|"Azure Services"| MI["Managed Identity<br/>(System or User-Assigned)"]
    ID -->|"CI/CD (DevOps / GitHub)"| SP["Service Principal / OIDC<br/>(Passwordless Federation)"]

    GRP --> SPLIT
    MI --> SPLIT
    SP --> SPLIT

    SPLIT{{"Two Separate Permission Planes"}}
    SPLIT -->|"Manage the resource"| CTRL["Control Plane (Azure RBAC)<br/>Owner | Contributor | Reader<br/>User Access Administrator"]
    SPLIT -->|"Read/write actual data"| DATA["Data Plane (Service-Specific)<br/>ADLS: Storage Blob Data Contributor + ACLs<br/>KV: Key Vault Secrets User<br/>Databricks: Unity Catalog (USE/SELECT)<br/>SQL: db_datareader / Custom Role"]
```

| Concept | Plain-English Rule | Production Gotcha |
| :--- | :--- | :--- |
| **RBAC Inheritance** | Permissions flow down (`Subscription` → `RG` → `Resource`) | Granting `Contributor` at Subscription level gives write access to **every** resource underneath. |
| **Control vs. Data Plane** | `Contributor` manages the resource; Data roles read data | `Contributor` on ADLS Gen2 or Key Vault **still gets `403`** when reading files/secrets without a Data Plane role. |
| **`Owner` vs. `Contributor`** | `Owner` = `Contributor` + manage RBAC | `Contributor` **cannot** assign roles to others (e.g., can't grant an app's Managed Identity access to Storage). |
| **System vs. User-Assigned MI** | **System** = 1:1 with resource; **User-Assigned** = standalone & shared | Use **User-Assigned MI** when multiple apps/pipelines share one identity or need permissions *before* deploy. |
| **Key Vault RBAC** | **Azure RBAC** (modern) vs. Vault Access Policy (legacy) | Prefer **Azure RBAC** (`Key Vault Secrets User` to read, `Key Vault Secrets Officer` to manage). |

**Catch:** Think of the **Control Plane** as holding the keys to rename or delete the filing cabinet, while the **Data Plane** controls who is allowed to open the folders inside. Always bind both layers to **Entra security groups** or **Managed Identities** rather than named individuals — otherwise every team transfer turns into a broken pipeline or an orphaned admin account.

---

## 6. Entra ID & Identity Essentials

Before any RBAC role can be checked, **Microsoft Entra ID** (formerly Azure AD) acts as the single identity directory for all your subscriptions, humans, apps, and CI/CD pipelines.

```mermaid
flowchart TD
    TENANT(["Microsoft Entra ID Tenant<br/>(One Identity Directory)"])
    TENANT -->|"Trusts"| SUBS["Multiple Azure Subscriptions<br/>(Dev / UAT / Prod)"]
    TENANT --> HUM["Human Users & Groups<br/>+ MFA / Conditional Access"]
    TENANT --> PIM["PIM (Just-In-Time)<br/>Eligible -> Active for 1-4 hrs"]
    TENANT --> APPREG["App Registration (Blueprint)<br/>-> Service Principal (Local Identity)"]
    APPREG -->|"OIDC Federation"| CICD["Azure DevOps / GitHub<br/>(No client secrets needed)"]
    TENANT --> MI["Managed Identity<br/>(Azure-managed Service Principal)"]
```

| Identity Concept | Plain-English Rule | Production Gotcha |
| :--- | :--- | :--- |
| **Tenant vs. Subscription** | 1 Entra **Tenant** = identity directory; **Subscriptions** = billing & resource boundaries | Moving a subscription to a different Tenant wipes or breaks existing RBAC role assignments. |
| **App Registration vs. Service Principal** | **App Registration** = global app blueprint; **Service Principal** = local instance in your tenant | You assign RBAC roles to the **Service Principal**, not the App Registration. |
| **Managed Identity (MI)** | A Service Principal whose credentials Azure rotates automatically | Zero secrets to store; always prefer MI over raw Service Principal client secrets. |
| **OIDC Workload Federation** | CI/CD exchanges a short-lived GitHub/ADO token for an Entra token | Replaces expiring client secrets in pipeline variable groups. |
| **PIM (Privileged Identity Mgmt)** | Users are **Eligible** for `Owner`/`Contributor`, not permanently active | Forces MFA + justification + time limit (e.g., 2 hrs) before prod changes. |

---

## 7. Walkthrough: Root Portal → Roles → Inside 1 App (`Sales-SQL-DB`)

Tracing one concrete path from the **Root Azure Portal** (`Entra Tenant` → `Subscription` → `Resource Group`) down into each **Portal Role**, and finally **inside 1 app (`Sales-SQL-DB`)**.

```mermaid
flowchart TD
    PORTAL(["1. Root Azure Portal<br/>Entra Tenant -> Subscription -> rg-sales-prod"])
    PORTAL -->|"IAM Tab (Control Plane)"| ROLES["2. Portal Roles on Resource Group<br/>Reader | Contributor | User Access Admin | Owner"]
    ROLES -->|"Connect inside 1 App"| APP["3. Inside 1 App: Sales-SQL-DB (Data Plane)<br/>Entra Admin | db_datareader | WebAppRole"]
```

### Level 1: Portal Roles on `rg-sales-prod` (Control Plane)

| Portal Role | Can See / Do in Portal | Cannot See / Do |
| :--- | :--- | :--- |
| **`Reader`** | View `Sales-SQL-DB` settings, CPU metrics, and logs. | Cannot resize/delete the DB, edit firewall, or assign roles. Cannot read SQL rows. |
| **`Contributor`** | Create, resize, restart, or delete `Sales-SQL-DB`; edit firewall/networking. | **Cannot** grant roles in IAM. **Cannot** automatically query rows inside SQL. |
| **`User Access Administrator`** | Open **Access Control (IAM)** and assign roles to users, groups, or Managed Identities. | Cannot create, edit, or delete `Sales-SQL-DB` or read data. |
| **`Owner`** | Full `Contributor` + `User Access Administrator` control. | Still cannot bypass inside-app locks like **Always Encrypted** (keys live in Key Vault). |

### Level 2: Stepping Inside 1 App (`Sales-SQL-DB` — Data Plane)

| Inside `Sales-SQL-DB` | Can See / Do Inside the DB | Cannot See / Do |
| :--- | :--- | :--- |
| **Entra Admin / `db_owner`** | Create/drop tables, run any query, manage DB users. | Cannot read `Always Encrypted` columns without Key Vault key access. |
| **`db_datareader`** | Run `SELECT` on tables and views. | Cannot `INSERT`, `UPDATE`, `DELETE`, or `DROP` tables. |
| **`WebAppRole` (Least Privilege)** | Call `EXEC dbo.usp_PlaceOrder`; see only its own tenant rows (RLS). | Cannot run `SELECT *` or `DROP` on `dbo.Orders`; sees masked emails (DDM). |
