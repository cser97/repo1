# 02 — Lakehouse vs Warehouse vs Eventhouse

Visual-first guide to picking the right Fabric data store and compute engine for your team's skills, write patterns, and latency requirements. Code syntax lives in [`repo2/fabric/`](https://github.com/cser97/repo2/tree/main/fabric).

---

## 1. Engine Selection Decision Tree

```mermaid
flowchart TD
    Q(["What is your primary workload & skill?"])
    Q -->|"PySpark / Scala / Raw files"| LH[("Lakehouse<br/>(Spark write + Read-only SQL Endpoint)")]
    Q -->|"Full T-SQL DDL/DML + multi-table tx"| WH[("Warehouse<br/>(Full ACID T-SQL on OneLake)")]
    Q -->|"Streaming logs / IoT / sub-second"| EH[("Eventhouse (KQL)<br/>(Real-Time Intelligence)")]
    Q -->|"Operational app OLTP (rows/JSON)"| SDB[("Fabric SQL Database<br/>(Auto-mirrors to OneLake)")]
```

Pick **Lakehouse** when engineers transform raw files and Delta tables using Spark notebooks, **Warehouse** when SQL teams need full `INSERT`/`UPDATE`/`DELETE` with multi-table transactions, and **Eventhouse** (KQL) for high-velocity streaming telemetry. For operational app backends that also need analytics, **Fabric SQL Database** handles OLTP writes and automatically mirrors data into OneLake Delta tables.

---

## 2. Read-Only SQL Analytics Endpoint vs Warehouse

```mermaid
flowchart TD
    LH["Lakehouse (Tables/)"] -->|"Auto-created"| EP["SQL Analytics Endpoint<br/>(SELECT + Views + SPs? NO DDL/DML writes!)"]
    WH["Warehouse"] -->|"Full T-SQL"| FULL["CREATE / INSERT / UPDATE / DELETE<br/>+ Multi-table Transactions"]
    EP -->|"Cross-database 3-part query"| JOIN[["SELECT * FROM LH.dbo.Dim JOIN WH.dbo.Fact"]]
    FULL --> JOIN
```

A common DP-600 exam trap is trying to run `INSERT`, `UPDATE`, or `CREATE TABLE` against a Lakehouse's **SQL Analytics Endpoint**—it is strictly **read-only** for data (you can only create SQL views, inline functions, and security rules). Both Lakehouse endpoints and Warehouses inside the same workspace can join each other seamlessly with 3-part names (`db.schema.table`) without copying data.

---

## 3. Mixing Lakehouse & Warehouse in One Medallion Stack

```mermaid
flowchart TD
    RAW[/"ADLS / APIs / Files"/] --> BRZ[("Lakehouse: Bronze<br/>(Spark / Auto-ingest)")]
    BRZ --> SLV[("Lakehouse: Silver<br/>(PySpark cleansing + Delta)")]
    SLV -->|"SQL devs build Gold"| GLD[("Warehouse: Gold<br/>(T-SQL Star Schema Marts)")]
    GLD --> BI(["Power BI Direct Lake<br/>(Zero-copy semantic model)"])
```

You don't have to pick only one engine for the entire company: many enterprise teams land and cleanse raw files in a **Spark Lakehouse** (Bronze/Silver), then expose clean Silver tables via shortcuts or 3-part names so SQL engineers can build governed **Warehouse** Gold marts (or keep everything in Lakehouse `Publish` Delta tables for Direct Lake).
