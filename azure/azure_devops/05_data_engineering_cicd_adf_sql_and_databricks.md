# 5. Data Engineering CI/CD: ADF, SQL & Databricks

## 1. Azure Data Factory (ADF) CI/CD Flow

Traditional ADF deployments rely on the portal's "Publish" button and a messy `adf_publish` branch, which makes PR reviews painful and lets unvalidated changes overwrite live factories. Automating validation and ARM export directly from `main` keeps every ADF release reproducible and safe.

```mermaid
flowchart LR
    GIT[/"adf/ JSONs (main)"/] --> VAL[["npm run build validate<br/>& export ARM"]]
    VAL --> ART[("adf-arm Artifact")]
    ART --> PRE{{"Stop Active Triggers"}}
    PRE --> DEP[["Deploy ARM +<br/>Override Params"]]
    DEP --> POST{{"Restart Triggers"}}
```

**Catch:** Skipping the **pre-deploy trigger stop script** is the #1 ADF deployment failure — Azure refuses to modify any pipeline or dataset currently referenced by an active trigger. Always wrap the ARM deploy between stop/start scripts (see [`repo2/devops/example1/adf-devops-cicd/`](https://github.com/cser97/repo2/tree/main/devops/example1/adf-devops-cicd)) so updates succeed cleanly and deleted triggers do not linger in Prod.

---

## 2. Azure SQL CI/CD: SDK-Style `.sqlproj` & `.dacpac`

Managing database changes with hundreds of hand-numbered `V001__...sql` scripts gets fragile fast once someone applies an emergency fix directly in Prod. An SDK-style SQL project builds a declarative `.dacpac` snapshot so deployment calculates the exact diff against whatever state the live database is in.

```mermaid
flowchart LR
    SQL[/"SDK .sqlproj<br/>(Tables, Views, SPs)"/] --> BLD[["dotnet build<br/>-> .dacpac"]]
    BLD --> ART[("SQL Artifact")]
    ART --> SH[["Self-Hosted Agent<br/>SqlAzureDacpacDeployment@1"]]
    SH --> DB[("Azure SQL (Dev/Prod)")]
```

**Catch:** **`.dacpac`** is declarative, which means renaming a column in Git can look like "drop old column + add new column" — wiping data unless you add a **refactorlog** or pre-deployment migration script. Also expect connection timeouts if you leave `SqlAzureDacpacDeployment@1` on a Microsoft-hosted agent when Production sits behind a Private Endpoint.

---

## 3. Databricks Asset Bundles (DABs) CI/CD

Clicking through Databricks UI menus to create jobs, tweak cluster sizes, and set permissions works in Dev — until you have to rebuild the exact same setup in Production without missing a single flag. DABs turn those workspace assets into one `databricks.yml` file you can validate and promote like regular software.

```mermaid
flowchart LR
    DAB[/"databricks.yml +<br/>Notebooks & Jobs"/] --> VAL[["databricks bundle validate<br/>(CI on PR)"]]
    VAL --> DEV[["bundle deploy -t dev"]]
    DEV --> GATE{{"Prod Approval"}}
    GATE --> PRD[["bundle deploy -t prod"]]
```

**Why this matters in production:** Running **`databricks bundle validate`** on every PR catches broken cluster specs, missing variables, and bad YAML indentation before anything hits a workspace. In Prod, deploy with a dedicated **OIDC Service Principal** rather than a personal access token (PAT) — otherwise the scheduled job dies the day that engineer leaves.

---

## 4. Zero-Secret Linked Services & Environment Overrides

When a linked service works in Dev with a hardcoded storage key or Dev server URL, promoting that ARM template to Production either leaks secrets in Git or accidentally reads Dev data from Prod pipelines. Parameterizing targets while using Managed Identity keeps deployments clean and completely passwordless.

```mermaid
sequenceDiagram
    participant CD as CD Pipeline (ARM Params)
    participant ADF as Target ADF (Managed Identity)
    participant AZ as ADLS Gen2 / Azure SQL
    CD->>ADF: Swap storage URL & SQL server per env
    ADF->>AZ: Authenticate via Managed Identity (RBAC / Entra)
    AZ-->>ADF: Grant Storage Blob Contributor & db_datawriter
```

**Catch:** Check **`arm-template-parameters-definition.json`** whenever you add a new ADF linked service type — if a URL field is missing from that file, the ARM exporter hardcodes your **Dev URL** silently into the template. Grant permissions to each environment's **Managed Identity** *before* the first deploy so pipelines do not fail with `403` on go-live.
