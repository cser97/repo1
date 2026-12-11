# 5. Data Engineering CI/CD: ADF, SQL & Databricks

## 1. Azure Data Factory (ADF) CI/CD Flow
```mermaid
flowchart LR
    GIT[/"adf/ JSONs (main)"/] --> VAL[["npm run build validate<br/>& export ARM"]]
    VAL --> ART[("adf-arm Artifact")]
    ART --> PRE{{"Stop Active Triggers"}}
    PRE --> DEP[["Deploy ARM +<br/>Override Params"]]
    DEP --> POST{{"Restart Triggers"}}
```
Use `@microsoft/azure-data-factory-utilities` in CI to validate and export ARM templates directly from `main` (skipping `adf_publish`), and always stop active triggers before deploying ARM updates in CD; see [`repo2/devops/example1/adf-devops-cicd/`](https://github.com/cser97/repo2/tree/main/devops/example1/adf-devops-cicd).

---

## 2. Azure SQL CI/CD: SDK-Style `.sqlproj` & `.dacpac`
```mermaid
flowchart LR
    SQL[/"SDK .sqlproj<br/>(Tables, Views, SPs)"/] --> BLD[["dotnet build<br/>-> .dacpac"]]
    BLD --> ART[("SQL Artifact")]
    ART --> SH[["Self-Hosted Agent<br/>SqlAzureDacpacDeployment@1"]]
    SH --> DB[("Azure SQL (Dev/Prod)")]
```
Unlike brittle numbered migration scripts, a **`.dacpac`** compares your declared schema against the live database and generates idempotent `ALTER`/`CREATE` diffs automatically; run it on a Self-Hosted Agent if Azure SQL uses a Private Endpoint.

---

## 3. Databricks Asset Bundles (DABs) CI/CD
```mermaid
flowchart LR
    DAB[/"databricks.yml +<br/>Notebooks & Jobs"/] --> VAL[["databricks bundle validate<br/>(CI on PR)"]]
    VAL --> DEV[["bundle deploy -t dev"]]
    DEV --> GATE{{"Prod Approval"}}
    GATE --> PRD[["bundle deploy -t prod"]]
```
**Databricks Asset Bundles (DABs)** define jobs, clusters, and permissions as code in `databricks.yml`—validate on every PR with `bundle validate`, then deploy identically to `dev` and `prod` targets using an OIDC Service Principal.

---

## 4. Zero-Secret Linked Services & Environment Overrides
```mermaid
sequenceDiagram
    participant CD as CD Pipeline (ARM Params)
    participant ADF as Target ADF (Managed Identity)
    participant AZ as ADLS Gen2 / Azure SQL
    CD->>ADF: Swap storage URL & SQL server per env
    ADF->>AZ: Authenticate via Managed Identity (RBAC / Entra)
    AZ-->>ADF: Grant Storage Blob Contributor & db_datawriter
```
Never commit storage keys or SQL passwords: use **`arm-template-parameters-definition.json`** to swap resource URLs per environment at deploy time, and grant each environment's **Managed Identity** least-privilege RBAC/SQL access.
