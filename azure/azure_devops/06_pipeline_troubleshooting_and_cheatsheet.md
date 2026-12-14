# 6. Pipeline Troubleshooting, Templates & Checklist

## 1. 4-Bucket Failure Triage Flow

Clicking **Rerun** blindly on a red pipeline wastes ten minutes and can leave half-deployed resources even messier. Open the failed step's raw log first and drop the error into one of four buckets so you jump straight to the real fix.

```mermaid
flowchart TD
    FAIL(["Pipeline Run Failed"]) --> LOG[/"Inspect Failed Step Logs"/]
    LOG --> C1{{"1. Syntax / Code?<br/>(SQL, JSON, Python)"}}
    LOG --> C2{{"2. YAML / Variable?<br/>(Unexpanded $(var))"}}
    LOG --> C3{{"3. Auth / RBAC?<br/>(401 / 403 / Login failed)"}}
    LOG --> C4{{"4. Network / Firewall?<br/>(Timeout / Private Endpoint)"}}
```

**Why this matters in production:** The bucket tells you *who* can fix it in seconds — **Code** and **YAML** errors belong to your PR, while **Auth** and **Network** errors almost always point to missing RBAC, an expired token, or a Private Endpoint firewall. Only rerun blindly when the log clearly shows a transient cloud blip like HTTP `429` or `503`.

---

## 2. Common Data Pipeline Traps & Fixes

Most CI/CD outages on Azure data teams are not exotic bugs — they are the same four configuration slips showing up across ADF, SQL, and Databricks projects. Memorizing these symptom-to-fix pairs turns an hour of frantic log reading into a two-minute diagnosis.

```mermaid
flowchart LR
    E1["403 / Login failed"] --> F1(["Add Managed Identity /<br/>Service Connection RBAC"])
    E2["SQL Connection Timeout"] --> F2(["Switch to Self-Hosted<br/>Agent inside VNet"])
    E3["Literal '$(myVar)'"] --> F3(["Link Variable Group or<br/>map secret via env:"])
    E4["ADF Trigger Error"] --> F4(["Run Pre/Post-deploy<br/>trigger stop/start script"])
```

**Catch:** Notice how **literal `'$(myVar)'`** is uniquely deceptive — Azure DevOps does not throw a missing-variable error; it passes the raw text straight into your SQL script or CLI command. Always double-check **data-plane** RBAC too (`Storage Blob Data Contributor`, `db_datawriter`), because holding `Contributor` at the resource level still triggers a `403`.

---

## 3. Reusable YAML Templates (`templates/`)

Copy-pasting the same 80 lines of deployment YAML for `dev`, `qa`, and `prod` feels fast on week one, until someone fixes a bug in `dev` and forgets to copy it to `prod`. Parameterized YAML templates give every environment the exact same battle-tested steps from one file.

```mermaid
flowchart LR
    TPL[["templates/deploy-adf.yml<br/>(parameters: env, sc)"]] --> D["Stage: Dev<br/>(env: dev)"]
    TPL --> Q["Stage: QA<br/>(env: qa)"]
    TPL --> P["Stage: Prod<br/>(env: prod)"]
```

**Catch:** Do not over-abstract templates too early — keep parameters explicit (`env`, `serviceConnection`, `variableGroup`) and pin template references to a Git tag or release branch if multiple teams share them. Otherwise, one hasty edit in a central templates repo can break ten unrelated pipelines at once.

---

## 4. End-to-End CI/CD Release Checklist

Before promoting any new ADF, Azure SQL, or Databricks pipeline to Production, it helps to run one fast sanity check across the entire delivery path. Missing even a single link — like UI approvals or immutable artifacts — quietly reopens the door to manual mistakes.

```mermaid
flowchart LR
    B(["1. Feature Branch<br/>+ PR Policies"]) --> CI[["2. CI Validates<br/>& Publishes Artifact"]]
    CI --> DEV[("3. Auto-Deploy<br/>to Dev")]
    DEV --> GATE{{"4. Prod Approval<br/>(main branch only)"}}
    GATE --> PRD[("5. Deploy Same<br/>Artifact to Prod")]
```

**Why this matters in production:** Think of these five checkpoints as **seatbelts, not speed bumps** — once wired up with **OIDC + Key Vault** and **UI Environment approvals**, releasing to Production becomes boring, fast, and auditable. A mature team never celebrates a hero hotfix; it celebrates shipping the exact same tested artifact five times a week without surprises.
