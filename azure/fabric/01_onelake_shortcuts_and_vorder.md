# 01 — OneLake, Shortcuts & V-Order Storage

Visual-first guide to Microsoft Fabric's unified storage layer: OneLake Delta-Parquet format, `Files/` vs `Tables/`, zero-copy Shortcuts, and V-Order compression. Code syntax lives in [`repo2/fabric/`](https://github.com/cser97/repo2/tree/main/fabric).

---

## 1. OneLake Unified Storage ("OneDrive for Data")

```mermaid
flowchart TD
    OL[("OneLake<br/>(1 tenant-wide logical ADLS Gen2)")]
    OL --> LH["Lakehouse<br/>(Delta + unstructured files)"]
    OL --> WH["Warehouse<br/>(Managed Delta tables)"]
    OL --> EH["Eventhouse<br/>(OneLake availability)"]
    OL --> SM["Semantic Model<br/>(Direct Lake reads directly!)"]
```

Every Fabric workspace writes to a single tenant-wide **OneLake** built on open **Delta-Parquet** files—eliminating siloed copies between Spark, SQL, and Power BI. Because every engine reads the exact same underlying Delta files, you move compute *to* the data instead of building duplicate ETL copies between tools.

---

## 2. Lakehouse Anatomy (`Files/` vs `Tables/`)

```mermaid
flowchart TD
    LH["Fabric Lakehouse"] --> F["Files/ (Unmanaged Zone)<br/>Raw CSV / JSON / Excel / PDFs"]
    LH --> T["Tables/ (Managed Delta Zone)<br/>Auto-discovered by SQL Endpoint"]
    F -->|"Notebook / Load to Table"| T
    T -->|"Auto-synced metadata"| SQL["SQL Analytics Endpoint<br/>(Read-only T-SQL)"]
```

Drop raw incoming payloads, JSONs, or PDFs into **`Files/`** (unmanaged Bronze landing zone), then transform and register curated Delta tables inside **`Tables/`**. Only Delta tables living under `Tables/` appear automatically in the Lakehouse's **SQL Analytics Endpoint** and can be mounted directly by Power BI Direct Lake models.

---

## 3. Zero-Copy Shortcuts (Cross-Cloud & Internal)

```mermaid
flowchart TD
    S1[/"ADLS Gen2 (Azure)"/] -->|"Shortcut pointer"| LH[("Fabric Lakehouse<br/>(No data copied!)")]
    S2[/"Amazon S3 / GCS"| LH
    S3[/"Dataverse / Snowflake"| LH
    S4[/"Another OneLake Lakehouse"| LH
    LH -->|"Reads live source files"| BI(["Spark / SQL / Direct Lake"])
```

**Shortcuts** create symbolic pointers inside OneLake that make external folders or Delta tables in ADLS Gen2, AWS S3, GCS, Dataverse, or another Fabric workspace look local—with zero duplication or copy pipelines. Watch out for cloud egress charges and latency when reading cross-cloud S3/GCS shortcuts repeatedly for heavy BI workloads.

---

## 4. V-Order Optimization (Fast Direct Lake Reads)

```mermaid
flowchart TD
    W[["Spark / Warehouse Write"]] --> OPT{{"V-Order Enabled?<br/>(Default in Fabric)"}}
    OPT -->|"Yes (sorted + RLE compressed)"| VQ[("Optimized Delta Parquet<br/>(Faster Power BI memory load)")]
    OPT -->|"No (plain Parquet)"| PQ[("Standard Parquet<br/>(Smaller write CPU; slower BI reads)")]
    VQ --> DL(["Power BI Direct Lake (VertiPaq-ready)"])
```

**V-Order** applies read-optimized sorting, dictionary encoding, and compression to Delta Parquet files so Power BI Direct Lake loads columns straight into memory dramatically faster—while remaining 100% open-format Parquet readable by Databricks or Trino. Keep V-Order **ON** for Gold `Publish` tables read by Power BI, and optionally turn it OFF for heavy write-only Bronze/Silver staging tables to save Spark CPU.
