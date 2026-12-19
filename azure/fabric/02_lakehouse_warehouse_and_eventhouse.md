# 02 — Lakehouse vs Warehouse vs Eventhouse

Visual-first guide to picking the right Fabric data store and compute engine for your team's skills, write patterns, and latency requirements. Syntax lives inline inside collapsible drill-down sections across this folder (`04`, `06`–`09`).

---

## 1. Engine Selection Decision Tree

Fabric gives you four different storage engines that all sit on top of OneLake, which makes it easy to pick the wrong one for your team's day-to-day workflow. Choosing based on hype instead of how your team actually writes data leads to constant workarounds later. Use the decision tree below to match the engine to your workload and skills.

```mermaid
flowchart TD
    Q(["What is your primary workload & skill?"])
    Q -->|"PySpark / Scala / Raw files"| LH[("Lakehouse<br/>(Spark write + Read-only SQL Endpoint)")]
    Q -->|"Full T-SQL DDL/DML + multi-table tx"| WH[("Warehouse<br/>(Full ACID T-SQL on OneLake)")]
    Q -->|"Streaming logs / IoT / sub-second"| EH[("Eventhouse (KQL)<br/>(Real-Time Intelligence)")]
    Q -->|"Operational app OLTP (rows/JSON)"| SDB[("Fabric SQL Database<br/>(Auto-mirrors to OneLake)")]
```

**Why this matters in production:** Think of picking an engine like picking a vehicle—every one of them gets data onto the OneLake highway, but you wouldn't use a dump truck (Spark) to deliver a single row from an app form (SQL Database). The practical catch is team friction: putting a T-SQL-only BI team inside a Lakehouse forces them to learn PySpark just to fix a bad row, whereas putting unstructured PDFs in a Warehouse doesn't work at all.

---

## 2. Read-Only SQL Analytics Endpoint vs Warehouse

Both a Lakehouse and a Warehouse give you a SQL editor where you can write T-SQL queries, so at first glance they look interchangeable. That illusion breaks the moment you try to alter a table or run an `UPDATE` statement. The diagram below highlights the write boundary between the two and how they still work together.

```mermaid
flowchart TD
    LH["Lakehouse (Tables/)"] -->|"Auto-created"| EP["SQL Analytics Endpoint<br/>(SELECT + Views + SPs? NO DDL/DML writes!)"]
    WH["Warehouse"] -->|"Full T-SQL"| FULL["CREATE / INSERT / UPDATE / DELETE<br/>+ Multi-table Transactions"]
    EP -->|"Cross-database 3-part query"| JOIN[["SELECT * FROM LH.dbo.Dim JOIN WH.dbo.Fact"]]
    FULL --> JOIN
```

**Catch:** Trying to run `INSERT`, `UPDATE`, or `CREATE TABLE` on a Lakehouse's **SQL Analytics Endpoint** is one of the most common DP-600 exam traps—it's strictly read-only for data, letting you create metadata objects like views, functions, and security rules only. The upside is that **3-part cross-database queries** (`db.schema.table`) work natively inside the same workspace, so SQL teams can blend Lakehouse dimensions with Warehouse facts without copying a single byte.

---

## 3. Mixing Lakehouse & Warehouse in One Medallion Stack

Teams often feel forced into an all-or-nothing choice between "we're a Lakehouse shop" and "we're a Warehouse shop." In real companies, data engineers usually prefer Python for messy raw ingestion while analytics engineers prefer T-SQL for business marts. The medallion pattern below lets both groups use their strongest tool on the same OneLake foundation.

```mermaid
flowchart TD
    RAW[/"ADLS / APIs / Files"/] --> BRZ[("Lakehouse: Bronze<br/>(Spark / Auto-ingest)")]
    BRZ --> SLV[("Lakehouse: Silver<br/>(PySpark cleansing + Delta)")]
    SLV -->|"SQL devs build Gold"| GLD[("Warehouse: Gold<br/>(T-SQL Star Schema Marts)")]
    GLD --> BI(["Power BI Direct Lake<br/>(Zero-copy semantic model)"])
```

**Why this matters in production:** Mixing engines keeps both teams productive, but it introduces a **CI/CD and governance seam**—you now manage permissions, deployment rules, and monitoring across two artifact types instead of one. If your entire team already knows PySpark well, keeping Gold inside the Lakehouse as `Publish` Delta tables is simpler and avoids paying Warehouse compute overhead on top of Spark.
