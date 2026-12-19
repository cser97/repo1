# 4. Environments, Approvals, Secrets & Variables

## 1. Environments & Governance Gates (Why Not in YAML?)

Putting manual approval rules or allowed-branch lists inside your YAML file sounds convenient, because everything lives together in Git. The flaw is obvious once you think like an attacker or rushed engineer: anyone who can edit a feature branch can simply delete the approval check from their copy of the YAML.

```mermaid
flowchart LR
    DEV[("Deploy Dev<br/>(Auto)")] --> GATE{{"Environment: adf-prod<br/>Approval + Branch Check"}}
    GATE -->|"Rejected / Timeout"| STOP(["Blocked"])
    GATE -->|"Approved by Lead"| PRD[("Deploy Prod")]
```

**Why this matters in production:** Moving **Approvals and checks** into the **Environment UI** creates a hard trust boundary outside Git — developers control *how* the code builds, while leads and platform owners control *when* it can touch Production. Pair human sign-off with a **Branch Control check** (`refs/heads/main`) so even a rushed approval cannot ship an unmerged feature branch.

---

## 2. Variable Syntax: Compile-Time `${{ }}` vs. Runtime `$( )`

Azure YAML evaluates expressions at **two completely different moments** — first when drawing the pipeline graph, and later while tasks actually execute on an agent. Using the wrong bracket syntax is the #1 reason teams see empty conditions or literal `$(myVar)` strings in logs.

```mermaid
flowchart LR
    Q(["1. Pipeline Queued"]) --> CT["2. Compile-Time ${{ var }}<br/>Expands YAML structure"]
    CT --> RT[["3. Runtime $(var)<br/>Injects values into tasks"]]
    RT --> VG[/"4. Variable Group<br/>vg-adf-dev / vg-adf-prod"/]
```

**Catch:** If a value comes from a **Variable Group** or gets computed inside an earlier task, it does **not exist yet** at compile time — so `${{ variables.foo }}` evaluates to empty! Reserve `${{ }}` for static `parameters`, template loops, and `if` blocks, and use `$(var)` for runtime values injected into tasks.

---

## 3. Secrets & Azure Key Vault Integration

Copying connection strings or API tokens into plain pipeline variables spreads secrets across dozens of pipelines that all break the day a credential rotates. Linking Variable Groups directly to Azure Key Vault keeps one central source of truth and lets Azure mask values automatically.

```mermaid
sequenceDiagram
    participant KV as Azure Key Vault
    participant VG as Variable Group
    participant T as Pipeline Task
    KV->>VG: Link secrets (via Service Connection)
    VG->>T: Inject $(SqlConnString)
    Note over T: Auto-masked as *** in logs
```

**Catch:** Azure DevOps intentionally refuses to pass **secret variables** into Bash or PowerShell scripts as automatic environment variables. If your script reads `process.env` or `$env:SECRET`, you must explicitly map it in the task's `env:` block — otherwise it arrives blank without throwing an obvious error.

---

## 4. Branch Guards & Stage Conditions (`condition:`)

Without an explicit branch guard on your Production stage, a pipeline triggered by a feature branch or PR could happily deploy unreviewed code straight past `dev` into `prod`. Adding a clear `condition:` expression locks every stage to the exact branch and upstream status it deserves.

```mermaid
flowchart LR
    BLD[["Stage: Build"]] -->|"succeeded()"| DEV[("Stage: Dev<br/>(runs on PR & main)")]
    DEV -->|"and(succeeded(),<br/>eq(SourceBranch, 'refs/heads/main'))"| PRD[("Stage: Prod<br/>(main ONLY)")]
```

**Catch:** Writing a custom `condition:` **replaces** the default `succeeded()` check — if you forget to wrap your branch rule inside `and(succeeded(), ...)`, Azure DevOps will happily run your Production stage even when the Dev stage just **failed**! Always include `succeeded()` explicitly unless you are writing a cleanup step.

---

<details>
<summary><strong>Reference: Extra Environment Checks & DevSecOps Gates</strong></summary>

- **Exclusive Lock**: Prevents two simultaneous runs from overwriting `prod` ADF/SQL at the same time (queues or cancels older run).
- **Business Hours / Maintenance Windows**: Restricts Prod deployments to approved change windows.
- **Invoke REST API / Service Health Gate**: Checks external change-ticket status or monitoring health before unlocking deploy.
- **Secret & Code Scanning**: Wire **`gitleaks`** / **Defender for DevOps** + SAST/lint checks into CI Build Validation so leaked tokens or vulnerable packages fail the PR before merge.

</details>
