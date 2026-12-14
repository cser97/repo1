# 01 — Unity Catalog & Data Governance

Visual-first guide to Databricks Unity Catalog: 3-level namespace, managed vs external tables, storage credentials, fine-grained access control, and Delta Sharing. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. 3-Level Namespace & Metastore Isolation

Without a shared governance layer, every Databricks workspace ends up with its own copy of table definitions, siloed permissions, and messy ACL scripts you have to keep in sync by hand. A single **Unity Catalog metastore** puts all your workspaces in the same Azure region under one `catalog.schema.object` address space. The diagram below shows how workspaces connect to it and how data, files, and AI assets live under one roof.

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

**Why this matters in production:** Think of the metastore as one building directory shared by multiple offices (`Dev`, `Prod`) — you bind catalogs to the right workspaces instead of rebuilding locks on every floor. The real win is that **Volumes** (PDFs, CSVs, images), **tables**, **UDFs**, and **ML models** all use the exact same permission rules and audit log, though remember the hard boundary: a metastore is tied to **one Azure region**, so multi-region setups need one metastore per region plus replication or Delta Sharing.

---

## 2. Managed vs External Tables

Every table in Unity Catalog looks identical when you run `SELECT *`, so it is easy to forget who actually owns the underlying Parquet files in ADLS Gen2. That ownership choice decides what happens when someone runs `DROP TABLE` and whether Databricks can optimize the files automatically. The flow below splits the two options at creation time.

```mermaid
flowchart TD
    T(["Create Table in Unity Catalog"])
    T -->|"Managed (default)"| M[("UC owns metadata + ADLS files")]
    M -->|"DROP TABLE"| MD["Metadata + Files BOTH deleted"]
    T -->|"External (LOCATION 'abfss://...')"| E[("UC owns metadata only;<br/>ADLS files live outside")]
    E -->|"DROP TABLE"| ED["Metadata removed;<br/>ADLS files KEPT intact"]
```

**Catch:** Default to **Managed** tables for new lakehouse assets because Unity Catalog automatically runs **Predictive Optimization** (`OPTIMIZE`, `VACUUM`, clustering) on them — and if someone accidentally drops a Managed table, UC holds the files briefly for recovery (`UNDROP TABLE`) before purging. Use **External** tables only when legacy pipelines or non-Databricks engines must read or own the raw ADLS folders directly, since dropping the metadata leaves orphaned files sitting in storage forever.

---

## 3. Storage Credentials & External Locations

Hardcoding storage account keys or mounting ADLS containers inside notebooks is a security headache: anyone on the cluster can read every file in the bucket, bypassing table permissions entirely. Unity Catalog replaces raw mounts with a chain of short-lived Entra ID identity checks between your query and ADLS Gen2. The diagram below traces how a query earns temporary access to storage.

```mermaid
flowchart TD
    U(["User / Job runs query"]) --> UC{{"Unity Catalog Permission Check"}}
    UC --> EL["External Location<br/>(abfss://container@account/)"]
    EL --> SC["Storage Credential<br/>(Access Connector Managed Identity)"]
    SC -->|"Short-lived Entra token"| ADLS[("ADLS Gen2 Container")]
```

**Why this matters in production:** Think of the **Storage Credential** as the building keycard (backed by an Azure **Access Connector** Managed Identity) and the **External Location** as the specific hallway door that keycard unlocks. The catch teams miss: if you grant broad `READ FILES` on a top-level External Location to end users, they can sidestep your table-level row filters and read the raw Parquet files directly — keep raw file grants restricted to ingestion service principals and give analysts table access only.

---

## 4. Access Control Hierarchy, Row Filters & Column Masks

When you serve the same Gold table to finance, regional managers, and AI agents, the classic workaround is cloning five filtered views — which immediately drift out of sync. Unity Catalog lets you layer permissions from catalog down to table and attach dynamic SQL rules right on the table itself. Follow the flow below to see every gate a query has to pass before rows come back.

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

**Catch:** Unity Catalog privileges do **not** cascade invisibly — granting `SELECT` on a table throws a permissions error unless the Entra group also has `USE CATALOG` and `USE SCHEMA` above it. The trade-off with **row filters** and **column masks** is that they execute on *every* read, so keep the SQL functions lightweight (avoid expensive correlated subqueries) and always grant access to **Entra ID groups**, never individual user emails.

---

## 5. Lineage & Delta Sharing (Zero-Copy External Sharing)

Before you rename a column or share a Gold table with an external partner, you usually face two painful problems: not knowing which dashboards will break, and having to export brittle SFTP CSV dumps. Unity Catalog captures column-level lineage automatically and uses **Delta Sharing** to hand external tools live read access without copying files. The flow below shows how metadata tracking and zero-copy sharing work together.

```mermaid
flowchart TD
    SRC[("Bronze Table")] -->|"Auto-captured"| LIN["Column-Level Lineage Graph<br/>(Impact & GDPR audit)"]
    LIN --> GOLD[("Gold Delta Table")]
    GOLD -->|"Delta Sharing Protocol<br/>(Open REST + Pre-signed URLs)"| REC1(["External Partner (Power BI / Spark)"])
    GOLD -->|"Databricks-to-Databricks"| REC2(["Another Org / Cloud Region"])
```

**Why this matters in production:** Think of **Delta Sharing** as handing someone a read-only pass that expires quickly instead of emailing them a zip file of your database — you pay for **one** copy of storage, and revocation is instant. The catch is **egress cost and latency**: when an external partner in another cloud or region reads large Parquet files via pre-signed URLs, your cloud provider still bills for cross-region/internet data transfer, and row-level lineage can miss hops if you drop out of Spark SQL into plain Python or external tools.
