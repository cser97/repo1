# 04 — Copy Activity Tuning, Staging & Fault Tolerance

Visual-first guide to maximizing ADF Copy Activity throughput with DIUs, partitioned parallel reads, ADLS staging, and row-level fault tolerance.

---

## 1. DIU Sizing & Parallel Copy Throughput

Cranking up **DIUs** on a slow Copy Activity often leaves throughput flat and burns money — because a single unpartitioned SQL query still feeds ADF one stream at a time. To actually use extra cloud compute, you have to split the read into parallel chunks *and* give ADF enough engines to carry them. The flow below shows how **partitioning** and **DIUs** work together.

```mermaid
flowchart TD
    IN[/"Large Source Table / Folder"/] --> P{{"Split Read into Partitions"}}
    P -->|"Numeric ID / Date range"| R1["Slice 1..N read in parallel"]
    R1 --> DIU["Data Integration Units (DIUs)<br/>(CPU + RAM + Network per copy)"]
    DIU -->|"Raise DIUs + degree of copy parallelism"| OUT[("ADLS Gen2 / SQL Sink")]
```

**Why this matters in production:** Think of **DIUs** as highway lanes and **partitions** as separate trucks — adding 16 lanes does nothing if only 1 truck leaves the warehouse. Leaving DIUs on **Auto** works well for everyday loads, but watch two traps: heavy parallel reads can hammer a live OLTP source database, and skew in your partition column (e.g., 90% of rows in one date bucket) leaves most slices idle while one finishes last.

---

## 2. ADLS Staging for Bulk SQL / Synapse Loads

Pushing millions of rows straight from an on-prem database, Oracle, or S3 into Synapse or SQL triggers a slow trickle of row-by-row inserts that floods the transaction log. Instead of fighting that bottleneck directly, ADF can take a quick detour through cloud object storage so the destination engine can use its fastest native bulk loader. The flow below contrasts the slow direct route against **ADLS Staging**.

```mermaid
flowchart TD
    SRC[/"On-Prem / Oracle / S3"/] -->|"Slow direct path"| DIRECT["Row-by-row INSERTs<br/>(Bottleneck + heavy tx log)"]
    SRC -->|"Staging enabled!"| STG[("Temp Staging Folder in ADLS Gen2")]
    STG -->|"COPY INTO / PolyBase"| SINK[("Synapse / Dedicated SQL Pool")]
```

**Analogy & trade-off:** Think of **ADLS Staging** like unloading pallets onto a loading dock before rolling them into the warehouse with a forklift (`COPY INTO` / PolyBase), instead of carrying one box at a time through the front door. The catch is that you pay twice for the brief extra hop (storage transactions + temporary space) — and if a job crashes mid-run, double-check that your staging folder has a **lifecycle cleanup rule** so orphaned temp files don't silently bloat your ADLS bill.

---

## 3. Binary Copy vs Schema Mapping & Fault Tolerance

Not every Copy Activity needs to open files, guess column types, and re-serialize bytes — paying ADF to parse a raw CSV you just want to archive into Bronze wastes time and DIUs. On the other hand, when you *do* parse into Parquet or SQL, a single corrupted date string in row #9,999,999 can crash an entire nightly load. The flow below shows when to skip parsing completely versus when to isolate bad rows safely.

```mermaid
flowchart TD
    CPY[["Copy Activity Mode"]]
    CPY -->|"Exact file move (zip/csv/parquet)"| BIN["Binary Copy<br/>(Fastest: skips parsing/schema)"]
    CPY -->|"Convert CSV -> Parquet / SQL"| PAR["Parsed Copy + Fault Tolerance"]
    PAR -->|"Bad row / type mismatch"| FT{"Skip incompatible rows?"}
    FT -->|"Yes"| LOG[("Log skipped rows to ADLS")]
    FT -->|"No"| FAIL(["Fail activity immediately"])
```

**Catch:** **Binary Copy** is fastest and cheapest because ADF moves raw bytes untouched — but it cannot convert formats, compress/decompress, or drop bad rows. Conversely, turning on **`Skip incompatible rows`** prevents late-night pages, *yet creates a silent data-loss risk* if nobody monitors the skipped-rows log folder: a subtle upstream schema change could quietly quarantine 40% of your table while the pipeline reports green.

---

<details>
<summary><strong>Reference: Copy Behaviors, Dynamic Mapping, Audit Columns & Data Flows</strong></summary>

#### Copy Behavior Modes (File-to-File)
- **`PreserveHierarchy`** (default): Mirrors source folder tree identically in sink.
- **`FlattenHierarchy`**: Drops all files into one flat folder (watch name collisions — auto-generates GUIDs if duplicated).
- **`MergeFiles`**: Combines multiple matching files into one single sink file.

#### Common Production Copy Recipes
- **Wildcard + Decompress**: Use wildcard file paths (`*.zip`) + `ZipDeflate` compression to unzip on the fly straight into ADLS without staging VMs.
- **Dynamic Column Mapping (`TabularTranslator`)**: Pass a JSON mapping object from Lookup/control table into Copy's `Mapping` tab for **schema drift** across hundreds of tables.
- **Audit / Additional Columns**: Inject `pipeline_run_id`, `ingest_ts` (`@utcnow()`), and `source_file` (`$$FILEPATH`) during Copy.
- **Cleanup**: Follow staging/archive moves with **`Delete Activity`** (and verify checksums or `Get Metadata` before deleting source).

#### Mapping Data Flows vs Databricks / Spark Notebooks
- **Mapping Data Flows** (and Power Query Wrangling): Low-code visual transforms running on managed Spark clusters — easy to click, but pricier cold-starts and painful Git JSON diffs. Enterprise teams usually reserve **ADF for orchestration/Copy** and run heavy transforms in **Databricks or Fabric Notebooks**.

</details>
