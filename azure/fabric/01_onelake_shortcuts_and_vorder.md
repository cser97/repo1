# 01 — OneLake, Shortcuts & V-Order Storage

Visual-first guide to Microsoft Fabric's unified storage layer: OneLake Delta-Parquet format, `Files/` vs `Tables/`, zero-copy Shortcuts, and V-Order compression. Syntax lives inline inside collapsible drill-down sections across this folder (`04`, `06`–`09`).

---

## 1. OneLake Unified Storage ("OneDrive for Data")

In traditional data platforms, every tool wants its own private copy of your data: Spark keeps files in a data lake, SQL loads them into a warehouse, and Power BI imports them again. Those duplicate copies drift out of sync, burn extra storage, and force you to maintain fragile glue pipelines. **OneLake** fixes this by acting as a single shared drive for the entire tenant, shown below.

```mermaid
flowchart TD
    OL[("OneLake<br/>(1 tenant-wide logical ADLS Gen2)")]
    OL --> LH["Lakehouse<br/>(Delta + unstructured files)"]
    OL --> WH["Warehouse<br/>(Managed Delta tables)"]
    OL --> EH["Eventhouse<br/>(OneLake availability)"]
    OL --> SM["Semantic Model<br/>(Direct Lake reads directly!)"]
```

**Why this matters in production:** Because every Fabric engine reads the exact same open **Delta-Parquet** files underneath, you move compute *to* the data instead of copying data *between* tools. The practical catch is governance: one shared tenant-wide lake means sloppy folder permissions or accidental table deletes immediately affect every downstream team, not just one silo.

---

## 2. Lakehouse Anatomy (`Files/` vs `Tables/`)

When you open a new Fabric Lakehouse, you get two top-level folders, and putting data in the wrong one is a classic beginner headache. Raw incoming exports like CSVs, JSONs, and PDFs aren't queryable as SQL tables on their own—they need a landing zone before they become structured tables. The flow below separates where raw data lands from where analytics tools expect to query it.

```mermaid
flowchart TD
    LH["Fabric Lakehouse"] --> F["Files/ (Unmanaged Zone)<br/>Raw CSV / JSON / Excel / PDFs"]
    LH --> T["Tables/ (Managed Delta Zone)<br/>Auto-discovered by SQL Endpoint"]
    F -->|"Notebook / Load to Table"| T
    T -->|"Auto-synced metadata"| SQL["SQL Analytics Endpoint<br/>(Read-only T-SQL)"]
```

**Catch:** Think of `Files/` as your messy receiving dock and `Tables/` as the neatly shelved warehouse aisles. If you drop a Parquet or CSV folder into `Files/`, it will **not** show up in the SQL Analytics Endpoint or Power BI Direct Lake until you register or write it as a managed Delta table under `Tables/`. *(Also, the SQL Endpoint metadata sync can lag briefly after a Spark write, so trigger a refresh or wait a moment if a brand-new table looks missing.)*

---

## 3. Zero-Copy Shortcuts (Cross-Cloud & Internal)

Real enterprises rarely keep all their data inside a single Fabric workspace—critical tables already live in ADLS Gen2, Amazon S3, GCS, Snowflake, or another team's Lakehouse. Running nightly copy pipelines just to bring those datasets into your workspace wastes storage, adds staleness, and doubles maintenance. **Shortcuts** solve this by acting like desktop shortcuts that point straight to the live source data, as shown below.

```mermaid
flowchart TD
    S1[/"ADLS Gen2 (Azure)"/] -->|"Shortcut pointer"| LH[("Fabric Lakehouse<br/>(No data copied!)")]
    S2[/"Amazon S3 / GCS"/] --> LH
    S3[/"Dataverse / Snowflake"/] --> LH
    S4[/"Another OneLake Lakehouse"/] --> LH
    LH -->|"Reads live source files"| BI(["Spark / SQL / Direct Lake"])
```

**Why this matters in production:** Zero-copy sounds free until a heavy Power BI dashboard queries a cross-cloud S3 or GCS shortcut thousands of times a day—you'll pay **cloud egress fees** and cross-region latency on every cache miss. Shortcuts also rely on the source's format: non-Delta raw files can't be exposed as managed SQL tables without copying/converting them, and if the source team renames a folder, your shortcut breaks immediately.

---

## 4. V-Order Optimization (Fast Direct Lake Reads)

Standard Parquet files are great for cheap batch writes, but they aren't laid out in the way Power BI's in-memory **VertiPaq** engine likes to read columns. Without extra write-time prep, BI queries spend more time decompressing and scanning files before a visual even renders. The flow below shows the trade-off Fabric gives you when writing Delta tables.

```mermaid
flowchart TD
    W[["Spark / Warehouse Write"]] --> OPT{{"V-Order Enabled?<br/>(Default in Fabric)"}}
    OPT -->|"Yes (sorted + RLE compressed)"| VQ[("Optimized Delta Parquet<br/>(Faster Power BI memory load)")]
    OPT -->|"No (plain Parquet)"| PQ[("Standard Parquet<br/>(Smaller write CPU; slower BI reads)")]
    VQ --> DL(["Power BI Direct Lake (VertiPaq-ready)"])
```

**Why this matters in production:** **V-Order** is a write-time tax that pays off on repeated reads—it stays 100% open Parquet (Databricks and Trino can still read it cleanly), so there's no vendor lock-in. The production trade-off is simple: keep V-Order **ON** for Gold tables read heavily by Power BI, and turn it **OFF** on write-heavy Bronze/Silver staging tables where Spark spends extra CPU sorting data that no dashboard ever sees.

---

## 5. Quick Notes from Core T2 & T5 (ABFSS, Mirroring & Quarantine)

- **ABFSS Path:** `abfss://<workspace_id>@onelake.dfs.fabric.microsoft.com/<item_id>/Tables/<table>` — always use GUIDs or relative paths in notebooks so CI/CD swaps work cleanly.
- **Database Mirroring:** Zero-code continuous replication (Azure SQL, Cosmos DB, Snowflake) straight into OneLake Delta without pipelines.
- **Managed vs External Tables & Quarantine:** Dropping a Managed table deletes data + metadata; route bad Bronze rows to a **Quarantine** table instead of failing the whole batch.
