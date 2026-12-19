# 06 — ADF CI/CD, ARM Templates & Deployment

Visual-first guide to promoting Azure Data Factory safely across Dev, UAT, and Prod using Git integration, ARM template generation, parameter overrides, and trigger stop/start hooks. Hands-on starter lives in [`repo2/devops/example1/adf-devops-cicd`](https://github.com/cser97/repo2/tree/main/devops/example1/adf-devops-cicd).

---

## 1. Git Mode (Dev) vs Live Mode (UAT & Prod)

Letting engineers click directly inside UAT or Prod ADF breaks audit trails, invites accidental overwrites, and guarantees "works in Dev, broken in Prod" drift. At the same time, linking all three environments to the same Git branch creates a mess of conflicting publishes. The flow below separates **authoring** (Git Mode) from **execution** (Live Mode) so changes move in one controlled direction.

```mermaid
flowchart TD
    DEV["ADF Dev<br/>(Connected to Git repo)"] -->|"Save drafts on feature branch"| PR{{"Pull Request -> main"}}
    PR -->|"CI Build generates ARM"| ART[/"ARMTemplateForFactory.json<br/>+ Parameters.json"/]
    ART -->|"Azure DevOps Release"| UAT["ADF UAT<br/>(Live mode — NO Git!)"]
    ART -->|"Approval Gate"| PROD["ADF Prod<br/>(Live mode — NO Git!)"]
```

**Why this matters in production:** Only **Dev** connects to Git — **UAT and Prod stay strictly in Live Mode** so every change arrives via an approved CI/CD artifact rather than a manual portal edit. The non-obvious catch is **RBAC permissions**: if engineers still have `Contributor` rights on Prod ADF, someone *will* hotfix a pipeline in the portal during an outage, creating silent drift that gets wiped out on the next ARM deployment.

---

## 2. Automated Build & Environment Parameter Overrides

In older ADF setups, engineers had to manually click **Publish** in the Dev UI just to populate the `adf_publish` branch — turning a missed click into a stale deployment. Worse, Dev JSON files point to Dev Key Vaults, Dev storage accounts, and Dev SQL servers that must never leak into Prod. The build flow below generates fresh ARM templates straight from `main` and swaps environment endpoints cleanly at deploy time.

```mermaid
flowchart TD
    GIT(["main branch (ADF JSON)"]) --> NPM[["@microsoft/azure-data-factory-utils<br/>(npm run build validate + export)"]]
    NPM --> TPL[/"ARMTemplateForFactory.json"/]
    NPM --> PRM[/"ARMTemplateParametersForFactory.json"/]
    PRM -->|"Override per stage"| OVR["Prod Overrides:<br/>KV URL | ADLS URL | SQL Server | SHIR Name"]
    TPL --> DEP[["AzureResourceManagerTemplateDeployment"]]
    OVR --> DEP
```

**Catch:** Using **`@microsoft/azure-data-factory-utils`** builds ARM templates directly from `main`, so one immutable artifact promotes identically through Dev, UAT, and Prod — no manual `Publish` click required. The classic production gotcha is **missing custom parameters**: by default, ADF only parameterizes certain properties (like connection strings). If you hardcode an environment-specific URL, folder name, or Linked SHIR inside an activity, you have to expose it via `arm-template-parameters-definition.json` or Prod will quietly keep talking to Dev.

---

## 3. Pre/Post Deployment Script (Safe Trigger Handling)

Even a perfectly valid ARM template will fail in CI/CD the moment it tries to update a trigger that is currently **Started** — Azure refuses to overwrite active triggers mid-schedule. And on top of that, standard incremental ARM deployments **don't delete** pipelines or datasets you removed from Git, leaving zombies behind. The 3-step wrapper below handles both problems safely around every release.

```mermaid
flowchart TD
    PRE["1. Pre-Deployment Script<br/>(Stop active triggers in target ADF)"] --> ARM[["2. Deploy ARM Template<br/>(Cleanly update pipelines + triggers)"]]
    ARM --> POST["3. Post-Deployment Script<br/>(Delete stale objects + Restart triggers)"]
```

**Why this matters in production:** Microsoft's **`PrePostDeploymentScript.ps1`** helper pauses triggers before deployment, swaps in the new definitions, clears out orphaned resources deleted from Git, and turns triggers back on afterward. The subtle trap is **unwanted auto-starts**: if you deploy to a DR or QA factory where triggers are supposed to stay *paused*, pass explicit flags/lists so the post-deployment script doesn't accidentally fire every Prod trigger against a non-Prod environment.

*(Tip: In classic UI-publish mode, ADF commits raw JSON to the **collaboration branch** `main` and compiles ARM templates to `adf_publish`; prefer the modern `npm run build` / `@microsoft/azure-data-factory-utils` flow above so CI builds directly from `main`.)*
