# 01 — Unity Catalog & Data Governance

Visual-first guide to Databricks Unity Catalog: 3-level namespace, managed vs external tables, storage credentials, fine-grained access control, and Delta Sharing. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. 3-Level Namespace & Metastore Isolation

```mermaid
flowchart TD
    MS["Unity Catalog Metastore<br/>(1 per Azure region)"] --> W1["Dev Workspace"]
    MS --> W2["Prod Workspace"]
    MS --> CAT["Catalog (prod / dev / finance)"]
    CAT --> SCH["Schema (bronze / silver / gold)"]
    SCH --> TBL[("Tables & Views")]
    SCH --> VOL[("Volumes (unstructured files)")]
    SCH --> MOD[("Models & Functions")]
```

One Unity Catalog metastore governs multiple workspaces inside the same Azure region using a strict `catalog.schema.object` hierarchy, separating **Dev**, **UAT**, and **Prod** catalogs cleanly without duplicating ACL scripts. Tables, unstructured files (**Volumes**), UDFs, and ML models all share the same governance model, lineage graph, and audit log.

---

## 2. Managed vs External Tables

```mermaid
flowchart TD
    T(["Create Table in Unity Catalog"])
    T -->|"Managed (default)"| M[("UC owns metadata + ADLS files")]
    M -->|"DROP TABLE"| MD["Metadata + Files BOTH deleted"]
    T -->|"External (LOCATION 'abfss://...')"| E[("UC owns metadata only;<br/>ADLS files live outside")]
    E -->|"DROP TABLE"| ED["Metadata removed;<br/>ADLS files KEPT intact"]
```

Always confirm who owns the storage lifecycle before dropping a table: **Managed** tables let Unity Catalog manage layout, automatic predictive optimization, and deletion, making them ideal for new lakehouse assets. **External** tables are required when legacy ADLS files must survive a `DROP TABLE` or stay readable by non-Databricks engines directly.

---

## 3. Storage Credentials & External Locations

```mermaid
flowchart TD
    U(["User / Job runs query"]) --> UC{{"Unity Catalog Permission Check"}}
    UC --> EL["External Location<br/>(abfss://container@account/)"]
    EL --> SC["Storage Credential<br/>(Access Connector Managed Identity)"]
    SC -->|"Short-lived Entra token"| ADLS[("ADLS Gen2 Container")]
```

Databricks never mounts raw storage account keys inside notebooks; instead, an Azure **Access Connector** (Managed Identity) backs a **Storage Credential** bound to an **External Location** URL prefix. Every user or job query passes through Unity Catalog's permission check first, ensuring no one can bypass table governance to hit raw ADLS paths directly.

---

## 4. Access Control Hierarchy, Row Filters & Column Masks

```mermaid
flowchart TD
    GRP(["Entra ID Security Group"]) --> UCG["1. USE CATALOG"]
    UCG --> UCS["2. USE SCHEMA"]
    UCS --> TBLG["3. SELECT / MODIFY on Table"]
    TBLG --> RLS{{"Row Filter Function<br/>(e.g. region = current_user_region())"}}
    TBLG --> CLM{{"Column Mask Function<br/>(e.g. hide SSN / email PII)"}}
    RLS --> RES(["Filtered Result Returned"])
    CLM --> RES
```

Permissions in Unity Catalog are strictly hierarchical—granting `SELECT` on a table does nothing unless the group also holds `USE CATALOG` and `USE SCHEMA` above it. Attach reusable SQL **row filters** and **column masks** directly to tables so BI tools, notebooks, and AI agents enforce identical least-privilege rules with zero duplicate views.

---

## 5. Lineage & Delta Sharing (Zero-Copy External Sharing)

```mermaid
flowchart TD
    SRC[("Bronze Table")] -->|"Auto-captured"| LIN["Column-Level Lineage Graph<br/>(Impact & GDPR audit)"]
    LIN --> GOLD[("Gold Delta Table")]
    GOLD -->|"Delta Sharing Protocol<br/>(Open REST + Pre-signed URLs)"| REC1(["External Partner (Power BI / Spark)"])
    GOLD -->|"Databricks-to-Databricks"| REC2(["Another Org / Cloud Region"])
```

Unity Catalog automatically records table- and column-level **lineage** whenever notebooks, SQL queries, or DLT pipelines execute—letting you trace upstream root causes or downstream dashboards before changing schemas. **Delta Sharing** shares live Gold tables securely across organizations, clouds, or tools like Power BI and Excel using short-lived URLs with zero data copying.
