# 3. YAML Pipelines: Triggers, Stages & Artifacts

## 1. YAML Pipeline Hierarchy (Pipeline → Stage → Job → Step)
```mermaid
flowchart TD
    P(["Pipeline (azure-pipelines.yml)"]) --> S1[["Stage 1: Build & Validate"]]
    P --> S2[["Stage 2: Deploy Dev"]]
    S1 --> J1["Job A: Lint SQL"]
    S1 --> J2["Job B: Build ADF ARM"]
    J2 --> ST1["Step 1: npm ci"] --> ST2["Step 2: Publish Artifact"]
```
A **Stage** is a logical phase (`Build`, `Dev`, `Prod`) that runs sequentially by default, while **Jobs** inside a stage run in parallel on fresh VMs; **Steps** inside a job share the same agent disk and run one after another.

---

## 2. Triggers & Path Filters (`trigger` vs `pr` vs `resources`)
```mermaid
flowchart LR
    PUSH(["Push to main<br/>paths: adf/**"]) --> CI[["CI Pipeline<br/>(adf-ci.yml)"]]
    PR(["Pull Request<br/>to main"]) --> CI
    CI -->|"resources.pipelines<br/>completed"| CD[["CD Pipeline<br/>(adf-cd.yml)"]]
    CRON(["Scheduled cron<br/>nightly 02:00"]) --> CI
```
Use `paths: include:` on `trigger` so editing `sql/` doesn't rebuild `adf/`, use `pr:` triggers for pre-merge validation, and chain `adf-cd.yml` via `resources: pipelines:` so CD fires automatically only when CI succeeds on `main`.

---

## 3. Build Once, Deploy Many (Immutable Artifacts)
```mermaid
flowchart LR
    SRC[/"Git Commit (main)"/] --> BLD[["CI: Validate & Export<br/>(1x Build)"]]
    BLD --> ART[("Pipeline Artifact<br/>adf-arm / .dacpac")]
    ART -->|"Same exact bits"| DEV[("Deploy Dev")]
    ART -->|"Same exact bits"| PRD[("Deploy Prod")]
```
Never re-compile or re-export from Git in `prod`—build and validate **once** in CI, publish an immutable **Pipeline Artifact** (`PublishPipelineArtifact@1`), and promote that exact tested bundle from `dev` to `prod`.

---

## 4. `deployment` Jobs vs. Standard `job`
```mermaid
flowchart LR
    J["Standard job:<br/>steps only"] -.->|"No Env link / no auto-download"| X["Skips Governance"]
    DJ[["deployment job:<br/>environment: adf-prod<br/>strategy: runOnce"]] -->|"Auto-downloads artifact"| ENV[("Environment Checks<br/>+ Audit History")]
```
Always use a **`deployment:`** job (with `environment:` and `strategy: runOnce:`) for releases instead of a plain `job:`—Azure DevOps automatically downloads your pipeline artifacts, enforces environment approvals, and logs commit-to-prod history.
