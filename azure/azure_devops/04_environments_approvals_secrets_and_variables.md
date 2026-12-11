# 4. Environments, Approvals, Secrets & Variables

## 1. Environments & Governance Gates (Why Not in YAML?)
```mermaid
flowchart LR
    DEV[("Deploy Dev<br/>(Auto)")] --> GATE{{"Environment: adf-prod<br/>Approval + Branch Check"}}
    GATE -->|"Rejected / Timeout"| STOP(["Blocked"])
    GATE -->|"Approved by Lead"| PRD[("Deploy Prod")]
```
Configure **Approvals and checks** (human sign-off, business hours, required `main` branch) on the **Environment** in the Azure DevOps UI—never inside YAML—so a developer editing a feature branch cannot delete or bypass production gates.

---

## 2. Variable Syntax: Compile-Time `${{ }}` vs. Runtime `$( )`
```mermaid
flowchart LR
    Q(["1. Pipeline Queued"]) --> CT{{"2. Compile-Time ${{ var }}<br/>Expands YAML structure"}}
    CT --> RT[["3. Runtime $(var)<br/>Injects values into tasks"]]
    RT --> VG[/"4. Variable Group<br/>vg-adf-dev / vg-adf-prod"/]
```
Use **`${{ parameters.env }}`** at compile time for `if` conditions, template loops, and stage names, and use **`$(var)`** at runtime for values from **Variable Groups** (`Pipelines → Library`)—mixing them up is the #1 Azure YAML bug.

---

## 3. Secrets & Azure Key Vault Integration
```mermaid
sequenceDiagram
    participant KV as Azure Key Vault
    participant VG as Variable Group
    participant T as Pipeline Task
    KV->>VG: Link secrets (via Service Connection)
    VG->>T: Inject $(SqlConnString)
    Note over T: Auto-masked as *** in logs
```
Link **Azure Key Vault** to a Variable Group instead of storing passwords in YAML or plain variables; Azure Pipelines auto-masks secrets (`***`) in logs, and scripts must explicitly map secret variables via `env:` to read them.

---

## 4. Branch Guards & Stage Conditions (`condition:`)
```mermaid
flowchart LR
    BLD[["Stage: Build"]] -->|"succeeded()"| DEV[("Stage: Dev<br/>(runs on PR & main)")]
    DEV -->|"and(succeeded(),<br/>eq(SourceBranch, 'refs/heads/main'))"| PRD[("Stage: Prod<br/>(main ONLY)")]
```
Guard production stages with `condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))` so feature-branch PRs can validate in CI and even test in `dev`, while `prod` remains strictly reachable only from `main`.
