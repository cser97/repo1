# 6. Pipeline Troubleshooting, Templates & Checklist

## 1. 4-Bucket Failure Triage Flow
```mermaid
flowchart TD
    FAIL(["Pipeline Run Failed"]) --> LOG[/"Inspect Failed Step Logs"/]
    LOG --> C1{{"1. Syntax / Code?<br/>(SQL, JSON, Python)"}}
    LOG --> C2{{"2. YAML / Variable?<br/>(Unexpanded $(var))"}}
    LOG --> C3{{"3. Auth / RBAC?<br/>(401 / 403 / Login failed)"}}
    LOG --> C4{{"4. Network / Firewall?<br/>(Timeout / Private Endpoint)"}}
```
Never blindly click **Rerun** on a failed deployment—open the failed step's raw log and classify the root cause into **Code**, **YAML/Variable**, **Auth/RBAC**, or **Network/Firewall** before touching production.

---

## 2. Common Data Pipeline Traps & Fixes
```mermaid
flowchart LR
    E1["403 / Login failed"] --> F1(["Add Managed Identity /<br/>Service Connection RBAC"])
    E2["SQL Connection Timeout"] --> F2(["Switch to Self-Hosted<br/>Agent inside VNet"])
    E3["Literal '$(myVar)'"] --> F3(["Link Variable Group or<br/>map secret via env:"])
    E4["ADF Trigger Error"] --> F4(["Run Pre/Post-deploy<br/>trigger stop/start script"])
```
Most data CI/CD failures boil down to missing Managed Identity permissions (`Storage Blob Data Contributor` / `db_owner`), a hosted agent hitting a Private Endpoint firewall, or an unlinked Variable Group / forgotten ADF trigger-stop script.

---

## 3. Reusable YAML Templates (`templates/`)
```mermaid
flowchart LR
    TPL[["templates/deploy-adf.yml<br/>(parameters: env, sc)"]] --> D["Stage: Dev<br/>(env: dev)"]
    TPL --> Q["Stage: QA<br/>(env: qa)"]
    TPL --> P["Stage: Prod<br/>(env: prod)"]
```
Extract repeated `dev`/`qa`/`prod` deployment steps into parameterized **`templates/*.yml`** files—when you fix a deployment bug or upgrade a task version once in the template, every environment and pipeline inherits it cleanly.

---

## 4. End-to-End CI/CD Release Checklist
```mermaid
flowchart LR
    B(["1. Feature Branch<br/>+ PR Policies"]) --> CI[["2. CI Validates<br/>& Publishes Artifact"]]
    CI --> DEV[("3. Auto-Deploy<br/>to Dev")]
    DEV --> GATE{{"4. Prod Approval<br/>(main branch only)"}}
    GATE --> PRD[("5. Deploy Same<br/>Artifact to Prod")]
```
Every production-grade data pipeline follows these five non-negotiable rules: **PR-protected `main`**, **single immutable artifact**, **OIDC + Key Vault (zero secrets in Git)**, **UI Environment approvals**, and **verified post-deploy checks**.
