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

## 5. Roles & Access Control (Control vs Data Plane)

One of the most confusing Azure bugs is having `Owner` or `Contributor` on a storage account or database and still getting a `403 Access Denied` error when reading data. That happens because Azure splits **managing the resource** from **reading the rows inside it** across two separate permission layers.

```mermaid
flowchart TD
    ENTRA(["Microsoft Entra ID"]) --> MI["Managed Identity / Service Principal"]
    ENTRA --> GRP["Human Security Groups"]
    MI --> CTRL{{"Control Plane (Azure RBAC)"}}
    GRP --> CTRL
    CTRL -->|"Manage resource"| OPS["Owner / Contributor / Reader"]
    MI --> DATA{{"Data Plane (Row / File / Table)"}}
    GRP --> DATA
    DATA -->|"ADLS files"| ACL["Storage Blob Data Contributor + ACLs"]
    DATA -->|"Delta tables"| UC["Unity Catalog (USE / SELECT / MODIFY)"]
    DATA -->|"SQL tables"| SQLR["db_datareader / db_datawriter"]
```

**Catch:** Think of the **Control Plane** as holding the keys to rename or delete the filing cabinet, while the **Data Plane** controls who is allowed to open the folders inside. Always bind both layers to **Entra security groups** or **Managed Identities** rather than named individuals — otherwise every team transfer turns into a broken pipeline or an orphaned admin account.
