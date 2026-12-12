# Azure High-Level Architecture (Visual Map)

A standalone, big-picture visual reference covering how your core Azure data services, security mechanisms, CI/CD flows, and access roles fit together end to end.

---

## 1A. Analytical Data Platform (Batch & Lakehouse)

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

Batch sources land through ADF (using SHIR for on-prem) while real-time events stream via Event Hubs, both saving raw files into ADLS Gen2 or OneLake. Databricks, Fabric, or Synapse read that Bronze layer to build curated Gold Delta tables that power Power BI Semantic Models and Azure SQL DB serving marts.

---

## 1B. Operational Apps, Serverless & CI/CD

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

Customer-facing APIs run on App Service or Container Apps and read/write live transactional data directly in Azure SQL DB or low-latency NoSQL documents in Cosmos DB. Azure Functions handle lightweight background triggers—upserting docs to Cosmos DB and archiving payloads to ADLS Gen2—while Azure DevOps automates deployments across every component.

---

## 2. Authentication, Secrets & Network Mechanisms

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

Services never store hardcoded passwords; instead, they ask Microsoft Entra ID for short-lived tokens using a Managed Identity or Service Principal and pull external secrets from Key Vault at runtime. Traffic stays off the public internet by routing through Private Endpoints, while on-premises sources connect outbound through a Self-Hosted Integration Runtime (SHIR).

---

## 3. Medallion Layers & Tool Ownership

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

Splitting the platform into four layers keeps ingestion cheap and replayable in Bronze while isolating heavy Spark transformations and business logic inside Databricks or Fabric. Clean Gold tables serve analytical dashboards directly through OneLake Direct Lake, whereas low-latency app queries and transactional workloads read from Azure SQL DB.

---

## 4. CI/CD Promotion Flow (Azure DevOps)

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

Developers edit code only inside Dev and open pull requests so Azure DevOps can run automated validation and package each tool into its native artifact—ARM templates, Databricks Asset Bundles, and SQL `.dacpac` files. Variable groups and Key Vault links swap connection strings per environment while manual approval gates protect Production from unreviewed deployments.

---

## 5. Roles & Access Control (Control vs Data Plane)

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

Azure separates who can manage a resource from who can read its data: Control Plane RBAC (`Contributor`, `Reader`) governs infrastructure in the portal, while Data Plane rules control actual rows and files. Assigning permissions to Entra security groups and Managed Identities—never individual accounts—lets Unity Catalog, ADLS ACLs, and SQL roles enforce least-privilege access cleanly.
