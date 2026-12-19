# 3. YAML Pipelines: Triggers, Stages & Artifacts

## 1. YAML Pipeline Hierarchy (Pipeline → Stage → Job → Step)

Azure YAML files feel confusing until you realize every block maps to a specific machine boundary and execution order. Knowing which layers run on fresh VMs versus the same disk prevents frustrating "why did my downloaded file disappear in the next step?" errors.

```mermaid
flowchart TD
    P(["Pipeline (azure-pipelines.yml)"]) --> S1[["Stage 1: Build & Validate"]]
    P --> S2[["Stage 2: Deploy Dev"]]
    S1 --> J1["Job A: Lint SQL"]
    S1 --> J2["Job B: Build ADF ARM"]
    J2 --> ST1["Step 1: npm ci"] --> ST2["Step 2: Publish Artifact"]
```

**Catch:** Because **Jobs** spin up on **brand-new isolated VMs**, a file created in Job A does *not* exist inside Job B unless you explicitly publish and download it as an artifact. Keep tightly coupled actions as **Steps** inside one job to reuse disk cache, and split independent checks (like SQL lint + ADF validation) into parallel jobs for faster feedback.

---

## 2. Triggers & Path Filters (`trigger` vs `pr` vs `resources`)

In a monorepo holding SQL, ADF, and Databricks code together, triggering every pipeline on every single commit wastes build minutes and floods your team with noisy runs. Combining path filters with pipeline chaining ensures only the component you actually touched rebuilds and deploys.

```mermaid
flowchart LR
    PUSH(["Push to main<br/>paths: adf/**"]) --> CI[["CI Pipeline<br/>(adf-ci.yml)"]]
    PR(["Pull Request<br/>to main"]) --> CI
    CI -->|"resources.pipelines<br/>completed"| CD[["CD Pipeline<br/>(adf-cd.yml)"]]
    CRON(["Scheduled cron<br/>nightly 02:00"]) --> CI
```

**Catch:** In Azure Repos (Git), the YAML `pr:` block is **ignored** unless you configure **Build Validation** in Branch Policies — a classic gotcha that makes teams think PR checks are broken. Use `resources.pipelines` to decouple CI from CD cleanly so you can re-run a failed deployment without rebuilding from scratch.

---

## 3. Build Once, Deploy Many (Immutable Artifacts)

Re-running `npm build` or `dotnet build` separately inside your `dev` and `prod` stages looks harmless — until a dependency upgrades silently between Tuesday's Dev test and Friday's Prod push. Freezing your output once into an immutable artifact guarantees Production receives the exact bytes you tested.

```mermaid
flowchart LR
    SRC[/"Git Commit (main)"/] --> BLD[["CI: Validate & Export<br/>(1x Build)"]]
    BLD --> ART[("Pipeline Artifact<br/>adf-arm / .dacpac")]
    ART -->|"Same exact bits"| DEV[("Deploy Dev")]
    ART -->|"Same exact bits"| PRD[("Deploy Prod")]
```

**Why this matters in production:** Think of the **Pipeline Artifact** like a sealed shipping crate — you pack and inspect it once in CI, then move the exact same crate to Dev, UAT, and Prod while swapping only environment labels (**variable groups**). If a release breaks in Prod, you also have an instant, known-good older artifact to roll back to without rebuilding old Git commits.

---

## 4. `deployment` Jobs vs. Standard `job`

You can technically deploy to Production using a plain `job:` block, and it will appear to work — right up until auditors ask who approved the release or which Git commit is currently live. Switching to a `deployment:` job unlocks Azure DevOps's built-in governance and audit trail automatically.

```mermaid
flowchart LR
    J["Standard job:<br/>steps only"] -.->|"No Env link / no auto-download"| X["Skips Governance"]
    DJ[["deployment job:<br/>environment: adf-prod<br/>strategy: runOnce"]] -->|"Auto-downloads artifact"| ENV[("Environment Checks<br/>+ Audit History")]
```

**Catch:** A plain `job:` **silently bypasses** every approval gate and branch check configured on your Environment. Remember one small behavior difference when switching: `deployment:` jobs **skip checking out the Git repo by default** (and auto-download artifacts into `$(Pipeline.Workspace)`), so add `checkout: self` only if your deploy step also needs helper scripts from Git.

---

<details>
<summary><strong>Reference: Output Variables, Dependencies, Matrix & Scale-Out Agents</strong></summary>

- **Execution order (`dependsOn`)**: Stages/jobs run in parallel unless you chain them explicitly with `dependsOn:`.
- **Cross-job / cross-stage outputs**: Emit `##vso[task.setvariable variable=out;isOutput=true]value`, then read via `dependencies.<Job>.outputs['<Step>.out']` (or `stageDependencies.` across stages).
- **Concurrency & speed**: `batch: true` coalesces rapid commits into one run; `strategy: matrix:` runs jobs across versions/targets in parallel; `Cache@2` speeds up `npm`/`pip` installs.
- **Elastic private agents**: Run **VMSS (Virtual Machine Scale Set)** agent pools inside your Azure VNet so self-hosted agents auto-scale up for deploys and down to `0` when idle.

</details>
