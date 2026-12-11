# 2. Azure DevOps Services & Project Anatomy

## 1. The 5 Azure DevOps Services
```mermaid
flowchart TD
    B(["Azure Boards<br/>Tickets & Sprints"]) -->|"Links to PR"| R[("Azure Repos<br/>Git + Branch Policies")]
    R -->|"Push / PR triggers"| P[["Azure Pipelines<br/>YAML CI/CD"]]
    A[("Azure Artifacts<br/>Private PyPI / npm")] -->|"Packages"| P
    T{{"Azure Test Plans<br/>Manual QA / UAT"}} -.->|"Tracks QA"| B
```
For Data Engineering, **Repos** (Git + PRs) and **Pipelines** (YAML CI/CD) do 90% of the daily work, while **Boards** links tickets for audit compliance, **Artifacts** hosts private Python/npm packages, and **Test Plans** tracks manual UAT sign-off.

---

## 2. Project Wiring (Under *Project Settings*)
```mermaid
flowchart LR
    Y[["YAML Pipeline"]] --> SC{{"Service Connection<br/>Azure RBAC"}}
    Y --> VG[/"Variable Group<br/>+ Key Vault Secrets"/]
    Y --> ENV[("Environments<br/>dev -> prod gate")]
```
Keep YAML reusable across environments by separating secrets and targets: **Variable Groups** hold per-env config (`vg-dev`, `vg-prod`) + Key Vault links, **Service Connections** grant Azure RBAC access, and **Environments** enforce `prod` approval gates.

---

## 3. Passwordless Auth: Workload Identity Federation (OIDC)
```mermaid
sequenceDiagram
    participant P as Azure Pipeline
    participant E as Microsoft Entra ID
    participant A as Azure SQL / ADLS
    P->>E: Request short-lived OIDC token
    E-->>P: Signed JWT (no stored secret)
    P->>A: Deploy .dacpac / ARM with JWT
```
Always choose **Workload Identity Federation (OIDC)** when creating an Azure Resource Manager Service Connection—Entra ID issues a short-lived JWT per pipeline run, eliminating expiring client secrets that break production deployments or leak in logs.

---

## 4. Hosted vs. Self-Hosted Agents (Networking)
```mermaid
flowchart LR
    MH[["Microsoft-Hosted Agent<br/>(Public Internet)"]] -.->|"Blocked"| PE{{"Private Endpoint<br/>VNet Firewall"}}
    SH[["Self-Hosted Agent<br/>(Inside Azure VNet)"]] -->|"Allowed"| PE --> DB[("Azure SQL / ADLS")]
```
Use **Microsoft-hosted** agents (`ubuntu-latest`) for public tasks like ADF ARM template builds, linting, or `pytest`, and deploy a **Self-hosted** agent VM/container inside your Azure VNet whenever pipelines must reach Private-Endpoint Azure SQL or ADLS.
