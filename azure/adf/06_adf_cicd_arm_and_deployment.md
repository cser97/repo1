# 06 — ADF CI/CD, ARM Templates & Deployment

Visual-first guide to promoting Azure Data Factory safely across Dev, UAT, and Prod using Git integration, ARM template generation, parameter overrides, and trigger stop/start hooks. Hands-on starter lives in [`repo2/devops/example1/adf-devops-cicd`](https://github.com/cser97/repo2/tree/main/devops/example1/adf-devops-cicd).

---

## 1. Git Mode (Dev) vs Live Mode (UAT & Prod)

```mermaid
flowchart TD
    DEV["ADF Dev<br/>(Connected to Git repo)"] -->|"Save drafts on feature branch"| PR{{"Pull Request -> main"}}
    PR -->|"CI Build generates ARM"| ART[/"ARMTemplateForFactory.json<br/>+ Parameters.json"/]
    ART -->|"Azure DevOps Release"| UAT["ADF UAT<br/>(Live mode — NO Git!)"]
    ART -->|"Approval Gate"| PROD["ADF Prod<br/>(Live mode — NO Git!)"]
```

Connect **only the Dev ADF** to your Git repository so engineers collaborate safely on feature branches and validate JSON via pull requests. Keep **UAT and Prod strictly in Live Mode** (no Git link) so the only way changes reach production is through automated, approved Azure DevOps deployments from build artifacts.

---

## 2. Automated Build & Environment Parameter Overrides

```mermaid
flowchart TD
    GIT(["main branch (ADF JSON)"]) --> NPM[["@microsoft/azure-data-factory-utils<br/>(npm run build validate + export)"]]
    NPM --> TPL[/"ARMTemplateForFactory.json"/]
    NPM --> PRM[/"ARMTemplateParametersForFactory.json"/]
    PRM -->|"Override per stage"| OVR["Prod Overrides:<br/>KV URL | ADLS URL | SQL Server | SHIR Name"]
    TPL --> DEP[["AzureResourceManagerTemplateDeployment"]]
    OVR --> DEP
```

Modern ADF CI/CD uses the **`@microsoft/azure-data-factory-utils`** npm package inside Azure DevOps to validate pipelines and export ARM templates straight from `main`—removing the need to manually click Publish in Dev. Supply environment-specific values (Key Vault URLs, ADLS accounts, Linked SHIR names) through YAML parameter overrides so one artifact promotes identically across UAT and Prod.

---

## 3. Pre/Post Deployment Script (Safe Trigger Handling)

```mermaid
flowchart TD
    PRE["1. Pre-Deployment Script<br/>(Stop active triggers in target ADF)"] --> ARM[["2. Deploy ARM Template<br/>(Cleanly update pipelines + triggers)"]]
    ARM --> POST["3. Post-Deployment Script<br/>(Delete stale objects + Restart triggers)"]
```

Azure blocks overwriting an active trigger definition during an ARM deployment, causing CI/CD failures if triggers are left running. Always wrap the ARM deployment task with Microsoft's **`PrePostDeploymentScript.ps1`** helper to pause active triggers beforehand, remove deleted orphaned resources, and cleanly restart only the triggers meant to run in that environment.
