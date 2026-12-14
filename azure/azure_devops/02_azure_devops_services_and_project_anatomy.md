# 2. Azure DevOps Services & Project Anatomy

## 1. The 5 Azure DevOps Services

Azure DevOps bundles five separate tools under one roof, which makes it easy for new data engineers to wonder which ones they actually need to learn first. This map shows how each service connects so you can focus daily effort where the delivery leverage is highest.

```mermaid
flowchart TD
    B(["Azure Boards<br/>Tickets & Sprints"]) -->|"Links to PR"| R[("Azure Repos<br/>Git + Branch Policies")]
    R -->|"Push / PR triggers"| P[["Azure Pipelines<br/>YAML CI/CD"]]
    A[("Azure Artifacts<br/>Private PyPI / npm")] -->|"Packages"| P
    T{{"Azure Test Plans<br/>Manual QA / UAT"}} -.->|"Tracks QA"| B
```

**Why this matters in production:** You do not need to turn on all five services on day one — **Repos** and **Pipelines** deliver roughly 90% of data engineering value right away. Keep **Boards** lightweight (simple ticket-to-PR links for audit trails) and add **Artifacts** only when teams start sharing internal Python wheels or npm packages across multiple repos.

---

## 2. Project Wiring (Under *Project Settings*)

Hardcoding subscription IDs, passwords, and approver emails directly inside your YAML file forces you to copy-paste pipelines for every environment and exposes sensitive targets in Git. Azure DevOps solves this by storing those moving parts in three reusable objects under Project Settings.

```mermaid
flowchart LR
    Y[["YAML Pipeline"]] --> SC{{"Service Connection<br/>Azure RBAC"}}
    Y --> VG[/"Variable Group<br/>+ Key Vault Secrets"/]
    Y --> ENV[("Environments<br/>dev -> prod gate")]
```

**Catch:** Treat **Service Connections** and **Variable Groups** as locked-down infrastructure — restrict pipeline permissions on `prod` resources so a random test YAML file cannot quietly reference your production credentials. That separation lets one clean YAML template safely drive `dev`, `qa`, and `prod` without duplicating deployment logic.

---

## 3. Passwordless Auth: Workload Identity Federation (OIDC)

Classic Service Principal connections rely on a long-lived client secret stored inside Azure DevOps — which inevitably expires at the worst possible moment and breaks your production release. Workload Identity Federation replaces that static password with a short-lived token minted fresh on every pipeline run.

```mermaid
sequenceDiagram
    participant P as Azure Pipeline
    participant E as Microsoft Entra ID
    participant A as Azure SQL / ADLS
    P->>E: Request short-lived OIDC token
    E-->>P: Signed JWT (no stored secret)
    P->>A: Deploy .dacpac / ARM with JWT
```

**Why this matters in production:** With **OIDC**, there is literally no secret to leak in logs or remember to rotate every 12 months. The catch is that federated credentials match your **exact DevOps org, project, and service connection name** — renaming the connection later breaks the trust until you update the subject string in Entra ID.

---

## 4. Hosted vs. Self-Hosted Agents (Networking)

The moment your security team disables public access on Azure SQL or ADLS Gen2 with a Private Endpoint, your cloud-hosted CI/CD deployments suddenly start timing out. That happens because Microsoft-hosted build agents live outside your corporate VNet and get dropped straight at the firewall.

```mermaid
flowchart LR
    MH[["Microsoft-Hosted Agent<br/>(Public Internet)"]] -.->|"Blocked"| PE{{"Private Endpoint<br/>VNet Firewall"}}
    SH[["Self-Hosted Agent<br/>(Inside Azure VNet)"]] -->|"Allowed"| PE --> DB[("Azure SQL / ADLS")]
```

**Catch:** Do not run *everything* on self-hosted agents — they require OS patching, scaling, and ongoing maintenance. Keep fast stateless CI work (linting, ADF ARM exports, unit tests) on disposable **Microsoft-hosted** agents, and reserve **Self-hosted** agents strictly for CD steps that must reach private network endpoints.
