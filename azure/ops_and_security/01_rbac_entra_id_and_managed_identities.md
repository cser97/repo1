# 01 — RBAC, Entra ID & Managed Identities

Visual-first guide to how Azure decides **who you are**, **where you can touch**, and **what you are allowed to do** — without hardcoded passwords or surprise `403` errors.

---

## 1. The 3 Identity Types in Microsoft Entra ID

Every person, pipeline, and app inside Azure needs a badge issued by your **Entra ID tenant** before it can touch any resource. Picking the wrong badge type forces you to rotate passwords manually or breaks production releases the day an engineer leaves.

```mermaid
flowchart TD
    ENT["Microsoft Entra ID Tenant<br/>(One company directory)"] --> U["1. Human User / Group<br/>(SSO + MFA login)"]
    ENT --> MI["2. Managed Identity (MI)<br/>(Azure resource -> Azure resource, zero secrets)"]
    ENT --> SP["3. Service Principal (SP)<br/>(External app / CI/CD via OIDC or Key Vault)"]
```

**Why this matters in production:** Default to **Managed Identity** whenever one Azure service calls another (ADF → ADLS, Container App → Key Vault) — Microsoft rotates credentials automatically so there are zero secrets to leak. Use a **Service Principal with OIDC (Workload Identity Federation)** for external CI/CD instead of storing long-lived client secrets.

---

## 2. Scope Inheritance (Top-Down Permissions)

Permissions in Azure flow **downward** like a waterfall: if you grant a role high up, it silently unlocks every resource underneath it. Granting `Owner` at the Subscription level for convenience hands someone keys to every production database inside it.

```mermaid
flowchart TD
    MG["Management Group<br/>(All subscriptions)"] --> SUB["Subscription<br/>(Billing boundary)"]
    SUB --> RG["Resource Group<br/>(e.g. rg-data-prod)"]
    RG --> RES["Single Resource<br/>(e.g. Sales-SQL-DB / ADLS)"]
```

**Why this matters in production:** Always follow **least privilege** — assign roles at the **lowest scope** that works (usually a single Resource Group or single Resource, never Subscription). Remember **Azure Deny Assignments** (and Resource Locks) can block even an `Owner` from accidentally deleting production data.

---

## 3. Control Plane vs Data Plane (The `Contributor` 403 Trap)

The #1 permission surprise in Azure happens when an engineer has **`Contributor`** on a Storage Account or Key Vault, opens a folder or secret, and immediately hits **`403 Forbidden`**. That happens because Azure splits **managing the box** from **reading what's inside**.

```mermaid
flowchart TD
    ROLE["Assigned Azure Role"] --> CP["Control Plane<br/>(Owner | Contributor | Reader)<br/>Create, configure, delete the box"]
    ROLE --> DP["Data Plane<br/>(Storage Blob Data Reader | Key Vault Secrets User)<br/>Read/write files, secrets, rows inside"]
    CP -.->|"Still gets 403 on data!"| DP
```

**Why this matters in production:** Think of `Contributor` as owning the **filing cabinet** — you can move, rename, or throw away the cabinet, but **Data Plane roles** (or SQL roles like `db_datareader` and ADLS POSIX ACLs) are the keys that open the folders inside. Always check *both* layers when debugging a `403`. *(For the full Portal → Private Endpoint → SQL walkthrough, see [`../azure_high_level_architecture.md`](../azure_high_level_architecture.md).)*

---

<details>
<summary><strong>Reference: Everyday DE & AI Roles Cheat Sheet</strong></summary>

| Service | Control Plane Role | Data Plane Role (Actual Access) |
| :--- | :--- | :--- |
| **ADLS Gen2 / Blob** | `Contributor` | `Storage Blob Data Reader` / `Contributor` (+ ACL `Execute` on parent dirs) |
| **Azure Key Vault** | `Key Vault Contributor` | `Key Vault Secrets User` (read secrets — prefer RBAC over legacy Access Policies) |
| **Azure SQL DB** | `SQL DB Contributor` | Inside SQL: `db_datareader`, `db_datawriter`, or contained Entra user |
| **Azure AI / Foundry** | `Contributor` | `Cognitive Services OpenAI User` / `Search Index Data Reader` |
| **Log Analytics** | `Log Analytics Contributor` | `Log Analytics Reader` (run KQL queries) |

</details>

<details>
<summary><strong>Reference: Custom Role JSON &amp; Auditing Role Changes (AZ-104)</strong></summary>

When built-in roles are too broad, create a minimal **custom RBAC role** in JSON:

```json
{
  "Name": "Pipeline Support Operator",
  "IsCustom": true,
  "Actions": ["Microsoft.DataFactory/factories/pipelines/read", "Microsoft.DataFactory/factories/pipelineruns/query/action"],
  "NotActions": ["Microsoft.DataFactory/factories/delete"],
  "DataActions": [],
  "AssignableScopes": ["/subscriptions/<sub-id>/resourceGroups/rg-data-prod"]
}
```

- **Audit who changed access:** Check **Activity Log** filtered to `Write roleAssignments` / `Delete roleAssignments` (retained 90 days; export to Log Analytics for longer history).

</details>
