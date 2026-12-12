# 05 — Security, Workspace Roles & Governance

Visual-first guide to locking down Microsoft Fabric cleanly using Workspace Roles, item-level sharing, granular RLS/OLS/CLS security, and Domains.

---

## 1. Workspace Roles (Principle of Least Privilege)

```mermaid
flowchart TD
    WS["Fabric Workspace"] --> ADM["Admin<br/>(Manage roles, delete workspace, Git link)"]
    WS --> MEM["Member<br/>(Add items, publish apps, share items)"]
    WS --> CON["Contributor<br/>(Create/edit items; CANNOT manage access)"]
    WS --> VWR["Viewer<br/>(Read-only reports & SQL endpoints)"]
    CON --> TRAP{{"Never give business users Contributor<br/>(They can edit or delete tables!)"}}
```

Assign **`Viewer`** (or publish a Power BI App) for business consumers who only read reports, and reserve **`Contributor`** for engineers building pipelines and notebooks. Only **`Member`** and **`Admin`** can share items or publish apps—limiting those roles prevents accidental oversharing of sensitive Gold datasets across the tenant.

---

## 2. Granular Data Security (RLS vs OLS vs CLS)

```mermaid
flowchart TD
    U(["User runs query / opens report"]) --> SEC{{"What needs to be hidden?"}}
    SEC -->|"Specific rows (e.g. Region = 'India')"| RLS["Row-Level Security (RLS)<br/>(Semantic Model / SQL Endpoint / OneLake)"]
    SEC -->|"Entire table or column"| OLS["Object-Level Security (OLS)<br/>(Blocks schema visibility completely)"]
    SEC -->|"Sensitive cell text (e.g. SSN)"| CLS["Dynamic Data Masking / CLS<br/>(Masks output in SQL Endpoint)"]
```

Use **RLS** to filter rows dynamically per user/region, **OLS** to hide entire confidential tables or salary columns from unauthorized roles, and **CLS / Dynamic Data Masking** on SQL endpoints to obscure PII values for support staff. Remember that **Direct Lake** reads OneLake directly—so align OneLake security roles with your semantic model rules to avoid unexpected access blocks or DirectQuery fallbacks.

---

## 3. Sharing Outside the Workspace & Governance Domains

```mermaid
flowchart TD
    TEN["Fabric Tenant"] --> DOM1["Domain: Finance"]
    TEN --> DOM2["Domain: Sales / Operations"]
    DOM1 --> WS1["Dev / UAT / Prod Workspaces"]
    WS1 -->|"Read-only item share"| EXT(["Consumer (NO workspace edit rights)"])
    WS1 --> PUR["Microsoft Purview<br/>(Sensitivity labels + lineage + catalog)"]
```

Group related workspaces into business **Domains** (Finance, Sales, HR) so domain admins delegate governance cleanly without granting tenant-wide Admin rights. When an external team needs one Gold table or report, **share that specific item** (or publish a Power BI App) rather than adding them as workspace members, and apply **Purview sensitivity labels** so exported files stay protected.
