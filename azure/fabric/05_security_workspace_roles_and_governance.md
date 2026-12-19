# 05 — Security, Workspace Roles & Governance

Visual-first guide to locking down Microsoft Fabric cleanly using Workspace Roles, item-level sharing, granular RLS/OLS/CLS security, and Domains.

---

## 1. Workspace Roles (Principle of Least Privilege)

Because a single Fabric workspace holds everything together—raw Lakehouse files, ETL pipelines, Gold tables, and executive reports—giving someone too much access is way riskier than in standalone Power BI. One over-permissioned user can accidentally overwrite a production pipeline or drop a shared table. The hierarchy below maps the four workspace roles by blast radius.

```mermaid
flowchart TD
    WS["Fabric Workspace"] --> ADM["Admin<br/>(Manage roles, delete workspace, Git link)"]
    WS --> MEM["Member<br/>(Add items, publish apps, share items)"]
    WS --> CON["Contributor<br/>(Create/edit items; CANNOT manage access)"]
    WS --> VWR["Viewer<br/>(Read-only reports & SQL endpoints)"]
    CON --> TRAP{{"Never give business users Contributor<br/>(They can edit or delete tables!)"}}
```

**Why this matters in production:** The most common real-world mistake is handing business analysts **Contributor** just so they can build a quick report—that silently gives them edit and delete power over production tables in the same workspace. Keep Dev/Build workspaces separate from Prod, restrict **Member**/**Admin** tightly to stop accidental oversharing, and let business consumers live in **Viewer** (or even better, a published Power BI App).

---

## 2. Granular Data Security (RLS vs OLS vs CLS)

Workspace roles only control *who can enter the room*—they can't stop a regional manager inside that workspace from seeing another region's sales, or hide a salary column inside a shared table. Once multiple teams query the same Gold data, you need finer-grained locks directly on rows, columns, and cell values. The diagram below splits those three security layers by what they hide.

```mermaid
flowchart TD
    U(["User runs query / opens report"]) --> SEC{{"What needs to be hidden?"}}
    SEC -->|"Specific rows (e.g. Region = 'India')"| RLS["Row-Level Security (RLS)<br/>(Semantic Model / SQL Endpoint / OneLake)"]
    SEC -->|"Entire table or column"| OLS["Object-Level Security (OLS)<br/>(Blocks schema visibility completely)"]
    SEC -->|"Sensitive cell text (e.g. SSN)"| CLS["Dynamic Data Masking / CLS<br/>(Masks output in SQL Endpoint)"]
```

**Catch:** In Fabric, the same table can be read through **three doors**—the SQL Analytics Endpoint, Power BI Direct Lake, and OneLake directly via Spark. Securing only the semantic model leaves a wide-open side door if users also have read access to the SQL Endpoint or Lakehouse files; align **OneLake security** with your semantic model rules so nothing leaks *and* Direct Lake doesn't silently fall back to DirectQuery.

---

## 3. Sharing Outside the Workspace & Governance Domains

When a company grows from three workspaces to three hundred, central IT quickly becomes a bottleneck trying to manage everyone's access requests and data catalogs. At the same time, inviting outside teams directly into your workspace exposes dozens of internal staging items they never needed to see. The structure below separates broad governance (**Domains**) from surgical access (**item-level sharing**).

```mermaid
flowchart TD
    TEN["Fabric Tenant"] --> DOM1["Domain: Finance"]
    TEN --> DOM2["Domain: Sales / Operations"]
    DOM1 --> WS1["Dev / UAT / Prod Workspaces"]
    WS1 -->|"Read-only item share"| EXT(["Consumer (NO workspace edit rights)"])
    WS1 --> PUR["Microsoft Purview<br/>(Sensitivity labels + lineage + catalog)"]
```

**Why this matters in production:** Think of **Domains** like business departments on a floor map—they help organize workspaces and delegate certain settings without giving department leads tenant-wide Admin power. The subtle catch is **downstream protection**: once a user exports a sensitive report to Excel or PDF, workspace permissions stop protecting it—which is why **Purview sensitivity labels** matter, since they travel with the file even after it leaves Fabric.

---

## 4. Quick Notes from Core T3 (Identity & Fallback Rules)

- **Workspace Managed Identity (WMI):** Passwordless workspace-level identity for connecting pipelines and shortcuts to ADLS/Key Vault with zero stored secrets.
- **DAX RLS vs T-SQL RLS:** Semantic Model RLS applies only inside Power BI; T-SQL RLS applies on the SQL Endpoint — align them to avoid side-door leaks or Direct Lake fallback.
- **Endorsements:** Tag clean Gold datasets as **Promoted** (team-ready) or **Certified** (admin-vetted) so analysts stop trusting random duplicates.

- **Dynamic RLS & OneLake Catalog (DP-600):** Filter rows dynamically with `USERPRINCIPALNAME()` in DAX; discover and govern endorsed items centrally in the **OneLake Catalog** (formerly **Data Hub**).
- **Managed Private Endpoints & Workspace Identity (DP-700):** Use **Workspace Identity** for passwordless auth and **Managed Private Endpoints** to reach private Azure SQL/ADLS without exposing traffic to the public internet.
