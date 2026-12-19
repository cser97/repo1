# 02 — Delta Lake Internals & Maintenance

Visual-first guide to how Delta Lake guarantees ACID reliability on ADLS Gen2: `_delta_log`, MVCC, deletion vectors, Liquid Clustering, `OPTIMIZE`/`VACUUM`, and UniForm. Master Delta & PySpark syntax lives inline in the collapsible drill-down at the bottom of this file.

---

## 1. Transaction Log (`_delta_log`), Checkpoints & MVCC

Plain Parquet folders on ADLS Gen2 have no built-in way to prevent half-written files or readers seeing broken data mid-job. Delta Lake solves this by treating Parquet files as **immutable** and keeping an ordered receipt book inside `_delta_log/` that tracks every committed change. The diagram below shows how writers append safely while concurrent readers grab a consistent snapshot.

```mermaid
flowchart TD
    W(["INSERT / UPDATE / MERGE"]) --> PQ[/"New Immutable Parquet Files"/]
    W --> JSON[("_delta_log/00000N.json<br/>(Add / Remove actions)")]
    JSON -->|"Every 10 commits"| CHK["Checkpoint Parquet File<br/>(Compact state snapshot)"]
    R(["Concurrent Reader"]) -->|"Reads latest committed version"| MVCC["MVCC Snapshot Isolation<br/>(Zero reader/writer blocking)"]
    MVCC --> PQ
```

**Why this matters in production:** Think of `_delta_log/` as a bank ledger — money moves by adding new lines, never by erasing old ones, which is why **Time Travel** (`VERSION AS OF`) works almost for free. The catch is that **readers and writers don't block each other**, *but* two **concurrent writers** updating the same partition or rows can still collide with a `ConcurrentAppendException` unless you design non-overlapping writes (or isolate partitions cleanly).

---

## 2. Copy-on-Write vs Deletion Vectors (`UPDATE` / `DELETE` / `MERGE`)

Because Parquet files are immutable, changing even **5 rows** inside a 1-million-row file used to force Spark to copy and rewrite the entire file from scratch. **Deletion Vectors** avoid that heavy write amplification by marking dead rows in a tiny sidecar file instead. The flow below compares the legacy rewrite path with the modern bitmap approach.

```mermaid
flowchart TD
    U(["UPDATE / DELETE 5 rows<br/>in a 1M-row Parquet file"])
    U -->|"Legacy Copy-on-Write"| COW["Rewrites entire Parquet file<br/>(Slow, heavy write amplification)"]
    U -->|"Deletion Vectors (Modern)"| DV["Writes tiny bitmap file marking<br/>5 deleted row offsets (Fast!)"]
    DV -->|"Next OPTIMIZE"| COMP["Physically compacts & drops<br/>deleted rows cleanly"]
```

**Catch:** Think of a **Deletion Vector** like sticking red Post-it notes on 5 outdated pages of a book instead of reprinting all 500 pages right now. It makes `MERGE`, `UPDATE`, and `DELETE` massively faster — *but* you are trading write speed for slightly heavier reads until the next `OPTIMIZE` physically rewrites the file, and **older non-Delta/legacy readers** that don't understand Deletion Vectors can fail or silently read deleted rows unless you disable them or stay on modern runtimes.

---

## 3. Liquid Clustering vs Partitioning + Z-ORDER

Query speed on big tables depends on **data skipping** — reading only the files that could possibly match your `WHERE` filter. Historically, teams locked themselves into rigid folder partitioning that broke the moment query patterns changed or data grew skewed. The diagram below contrasts the modern **Liquid Clustering** default with legacy partitioning.

```mermaid
flowchart TD
    L(["Need faster file skipping?"])
    L -->|"Modern default"| LC["Liquid Clustering<br/>(CLUSTER BY col1, col2)"]
    LC --> LCA["Flexible: change keys anytime<br/>No small-file over-partitioning"]
    L -->|"Legacy static tables"| PZ["Partitioning + Z-ORDER<br/>(Hard to change; rewrite needed)"]
    PZ --> PZA["Trap: high-cardinality partition<br/>creates millions of tiny files"]
```

**Why this matters in production:** Partitioning by a high-cardinality column like `CustomerID` is like filing every single receipt in its own separate folder — you spend more time opening folders than reading receipts. **Liquid Clustering** skips rigid folders entirely and lets you swap clustering keys later without rewriting history, though remember the catch: **clustering is not instant on write** — new data is laid out cleanly when `OPTIMIZE` (or Predictive Optimization) runs, and **automatic Liquid Clustering** only kicks in on Unity Catalog **Managed** tables.

---

## 4. `OPTIMIZE` & `VACUUM` Maintenance Lifecycle

Frequent streaming writes and `MERGE` jobs leave your table looking like confetti: thousands of tiny Parquet files that slow down reads, plus older replaced files piling up on your ADLS storage bill. Delta splits cleanup into two separate steps — compacting small files and safely deleting dead ones. The flow below shows the order and the dangerous shortcut to avoid.

```mermaid
flowchart TD
    SMALL[/"Many small Parquet files<br/>(from streaming / merges)"/] --> OPT[["OPTIMIZE<br/>(Bin-packs into ~1 GB files)"]]
    OPT --> OLD[/"Stale unreferenced files<br/>(Still needed for Time Travel)"/]
    OLD --> VAC[["VACUUM<br/>(Default 7-day retention)"]]
    VAC -->|"Safe > 7 days"| DEL["Physically deleted from ADLS<br/>(Saves storage cost)"]
    VAC -->|"Forced 0 hours trap"| CORRUPT["Breaks active readers &<br/>loses Time Travel history!"]
```

**Catch:** **`OPTIMIZE` does not save storage money** — it actually *adds* new compacted files while keeping the old small ones around so active queries and Time Travel stay safe. Only **`VACUUM`** frees up disk space, and the golden rule is **never override the 7-day default to `RETAIN 0 HOURS`** on an active table: any long-running job or concurrent reader referencing an older snapshot will immediately crash with `FileNotFoundException`.

---

## 5. UniForm (Read One Table as Delta, Iceberg, or Hudi)

If your company runs Databricks for ETL while another team uses Snowflake, BigQuery, or Trino for analytics, you normally end up duplicating every Gold table into two formats just so both engines can read it. **UniForm** avoids that data copy by writing lightweight Iceberg metadata alongside `_delta_log/` over the exact same Parquet files. The diagram below shows how one physical table serves two ecosystems.

```mermaid
flowchart TD
    DW[["Databricks / Spark Write"]] --> PQ[("Single Set of Parquet Files<br/>in ADLS Gen2")]
    PQ --> DL["_delta_log/ (Delta metadata)"]
    PQ --> IC["metadata.json (Iceberg metadata)"]
    DL --> R1(["Databricks / Fabric / Synapse"])
    IC --> R2(["Snowflake / BigQuery / Trino"])
```

**Why this matters in production:** Think of the Parquet files as one book and `_delta_log/` vs `metadata.json` as two different tables of contents printed in the front. The trade-off to know: **UniForm is one-way and slightly lagged** — Databricks is still the single writer, the Iceberg metadata refreshes asynchronously right after each Delta commit, and **external Iceberg clients get read-only access** (so don't point two engines to write the same table simultaneously).

- **`SHALLOW CLONE` vs `DEEP CLONE`:** **Shallow Clone** copies only metadata (instant, zero extra storage, ideal for Dev/Test snapshots — breaks if source is `VACUUM`ed); **Deep Clone** copies metadata + full Parquet files (safe for independent DR/migration backups).

---

<details>
<summary><b>Syntax Appendix: Master Databricks Production Code Reference (from repo2)</b></summary>

# Azure Databricks (ADB) Production Code Syntax & Revision Guide
================================================================================

A comprehensive, single-source code syntax cheat sheet for data engineers writing 
production-grade PySpark, Spark SQL, and Delta Lake in Azure Databricks.

---

### Section Index & Table of Contents

#### 1. Unity Catalog & Ingestion Syntaxes
* **[1.A. Unity Catalog 3-Level Namespace DDL](#1a-unity-catalog-3-level-namespace-ddl)**
* **[1.B. UC Volumes for Unstructured File Staging](#1b-unity-catalog-volumes-for-unstructured-file-staging)**
* **[1.C. StructType with Corrupt Record Quarantine](#1c-explicit-structtype-schema-with-corrupt-record-quarantine)**
* **[1.D. Auto Loader Streaming with Rescued Data](#1d-auto-loader-cloudfiles-streaming-ingestion-with-rescued-data)**

#### 2. Complex Data Transformations & SCD Upsert Syntaxes
* **[2.A. Explode Arrays & Struct Flattening](#2a-explode-arrays--struct-flattening)**
* **[2.B. JSON String Parsing (from_json & get_json_object)](#2b-json-string-parsing-from_json--get_json_object)**
* **[2.C. Windowed Deduplication (ROW_NUMBER over Partition)](#2c-windowed-deduplication-row_number-over-partition)**
* **[2.D. Atomic SCD Type 1 MERGE INTO](#2d-atomic-scd-type-1-merge-into)**
* **[2.E. SCD Type 2 Historical MERGE](#2e-slowly-changing-dimension-type-2-scd-type-2-historical-merge)**
* **[2.F. Delta Change Data Feed (CDF) Query & Streaming](#2f-delta-change-data-feed-cdf-query--streaming)**

#### 3. Physical Layout, Performance Tuning & Optimization Syntaxes
* **[3.A. Liquid Clustering (CLUSTER BY) DDL](#3a-liquid-clustering-cluster-by-ddl--in-place-alteration)**
* **[3.B. Compaction (OPTIMIZE) and Purging (VACUUM)](#3b-compaction-optimize-and-purging-vacuum)**
* **[3.C. Time Travel & Disaster Recovery Rollback](#3c-time-travel--disaster-recovery-rollback)**
* **[3.D. Broadcast Hash Join vs Shuffle Join Tuning](#3d-broadcast-hash-join-vs-shuffle-join-tuning)**
* **[3.E. AQE Production Parameters & Switches](#3e-adaptive-query-execution-aqe-production-parameters)**

#### 4. Lakeflow Pipelines (SDP/DLT), dbutils & CI/CD Syntaxes
* **[4.A. dbutils Widgets (ADF Parameter Passing) & Secrets](#4a-dbutils-widgets-adf-parameter-passing--secrets)**
* **[4.B. Lakeflow DLT Tables with Expectations](#4b-lakeflow--dlt-declarative-tables-with-data-quality-expectations)**
* **[4.C. Pure PySpark Data Quality Quarantine Pattern](#4c-pure-pyspark-data-quality-quarantine-pattern)**
* **[4.D. Declarative Asset Bundles (DABs)](#4d-databricks-asset-bundles-dabs-databricksyml-definition)**

#### 5. GenAI, RAG, Foundation Models & Model Serving Syntaxes
* **[5.A. Foundation Models via OpenAI SDK](#5a-databricks-foundation-model-serving-via-openai-sdk-client)**
* **[5.B. Vector Indexing with FAISS Normalization](#5b-in-memory-vector-indexing-with-faiss-cosine-normalization)**
* **[5.C. Hugging Face PyTorch Manual Inference](#5c-hugging-face-pytorch-manual-inference--softmax-probabilities)**
* **[5.D. PEFT / LoRA Fine-Tuning with Trainer](#5d-parameter-efficient-fine-tuning-lora--peft-with-trainer)**
* **[5.E. Multi-Agent & Tool Registry Pattern](#5e-multi-agent-orchestration--tool-registry-pattern)**
* **[5.F. Custom MLflow PyFunc & Serving Config](#5f-custom-mlflow-pyfunc-packaging--serving-endpoint-config)**

---

## 1. Unity Catalog & Ingestion Syntaxes

### 1.A. Unity Catalog 3-Level Namespace DDL

Unity Catalog organizes all data assets under `catalog.schema.table` so permissions, lineage, and isolation work consistently across workspaces. Creating a managed Delta table without a `LOCATION` clause lets Databricks handle storage layout and optimizations automatically, while `NOT NULL` enforces basic key integrity on writes.

```sql
CREATE CATALOG IF NOT EXISTS enterprise_dw;
USE CATALOG enterprise_dw;

CREATE SCHEMA IF NOT EXISTS raw_bronze;
USE SCHEMA raw_bronze;

CREATE TABLE IF NOT EXISTS enterprise_dw.raw_bronze.orders (
    order_id STRING NOT NULL,
    customer_id STRING NOT NULL,
    order_date DATE,
    amount DOUBLE,
    status STRING,
    _ingested_at TIMESTAMP,
    _source_file STRING
)
USING DELTA
COMMENT 'Bronze raw orders managed table in Unity Catalog';
```

### 1.B. Unity Catalog Volumes for Unstructured File Staging

Non-tabular files like CSVs, PDFs, and JSON drops still need governance instead of sitting in unprotected DBFS folders. Unity Catalog Volumes provide a governed staging area accessible via standard POSIX paths (`/Volumes/...`) in both Python and SQL `LIST` commands.

```sql
-- Create managed volume for raw landing files
CREATE VOLUME IF NOT EXISTS enterprise_dw.raw_bronze.raw_landing_files
COMMENT 'Landing zone for inbound external batch files';

-- Query volume files directly in SQL:
-- LIST '/Volumes/enterprise_dw/raw_bronze/raw_landing_files/';
```

### 1.C. Explicit StructType Schema with Corrupt Record Quarantine

Using `inferSchema` on production CSVs triggers an extra full scan and can silently pick wrong data types when files drift. Supplying an explicit `StructType` with `PERMISSIVE` mode and `_corrupt_record` keeps the job running while routing malformed rows into a separate quarantine DataFrame for inspection.

```python
from pyspark.sql.types import StructType, StructField, StringType, DoubleType
from pyspark.sql import functions as F

orders_schema = StructType([
    StructField("order_id", StringType(), False),
    StructField("customer_id", StringType(), True),
    StructField("amount", DoubleType(), True),
    StructField("_corrupt_record", StringType(), True)
])

df_orders = (
    spark.read
    .format("csv")
    .option("header", "true")
    .schema(orders_schema)
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt_record")
    .load("/Volumes/enterprise_dw/raw_bronze/raw_landing_files/orders/")
)

# Split into clean and quarantine
clean_df = df_orders.filter(F.col("_corrupt_record").isNull()).drop("_corrupt_record")
quarantine_df = df_orders.filter(F.col("_corrupt_record").isNotNull())
```

### 1.D. Auto Loader (cloudFiles) Streaming Ingestion with Rescued Data

Polling a landing folder with batch `spark.read` forces you to track already-ingested files manually and rescans directories on every run. Auto Loader (`cloudFiles`) tracks processed files in `checkpointLocation`, evolves new columns via `addNewColumns`, captures unexpected fields in `_rescued_data`, and drains pending files cheaply with `trigger(availableNow=True)`.

```python
checkpoint_path = "/Volumes/enterprise_dw/raw_bronze/raw_landing_files/_checkpoints/orders"

streaming_autoloader_df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", checkpoint_path + "/schema")
    .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
    .option("cloudFiles.rescuedDataColumn", "_rescued_data")
    .option("cloudFiles.maxFilesPerTrigger", 1000)
    .load("/Volumes/enterprise_dw/raw_bronze/raw_landing_files/inbound_orders/")
)

query = (
    streaming_autoloader_df.writeStream
    .format("delta")
    .option("checkpointLocation", checkpoint_path + "/write")
    .outputMode("append")
    .trigger(availableNow=True)
    .toTable("enterprise_dw.raw_bronze.orders")
)
```

---

## 2. Complex Data Transformations & SCD Upsert Syntaxes

### 2.A. Explode Arrays & Struct Flattening

Nested JSON and event tables often combine arrays of items with nested structs that SQL analysts cannot query easily. `explode()` turns each array element into its own row (note: it drops empty/null arrays—use `explode_outer()` to keep parent rows), while dot notation extracts struct fields without changing row count.

```python
from pyspark.sql import functions as F

# Explode array of items into separate rows
df_exploded = df.withColumn("item", F.explode("items"))

# Dot notation for nested struct fields
df_flattened = df_exploded.select(
    F.col("order_id"),
    F.col("item.item_id").alias("item_id"),
    F.col("item.qty").alias("item_qty"),
    F.col("customer.address.city").alias("customer_city")
)
```

### 2.B. JSON String Parsing (from_json & get_json_object)

Streaming sources like Kafka and Event Hubs typically deliver raw JSON as plain text strings. Use `get_json_object()` only for a quick one-off field lookup; for multiple fields, `from_json()` with an explicit `StructType` parses the JSON string once in a vectorized pass and avoids repeated CPU overhead.

```python
from pyspark.sql import functions as F
from pyspark.sql.types import StructType, StructField, StringType

# Fast path query for single JSON element without full schema
df_quick = df.withColumn("device_os", F.get_json_object(F.col("raw_json_str"), "$.device.os"))

# Full schema typed parsing
device_schema = StructType([
    StructField("os", StringType(), True),
    StructField("version", StringType(), True)
])
df_parsed = df.withColumn("device", F.from_json(F.col("raw_json_str"), device_schema))
```

### 2.C. Windowed Deduplication (ROW_NUMBER over Partition)

Upstream retries and CDC feeds frequently deliver duplicate records for the same primary key. Partitioning by `order_id`, sorting by `updated_timestamp` descending, and keeping `row_number() == 1` deterministically retains only the latest version of each record before loading Silver or Gold tables.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

dedup_window = Window.partitionBy("order_id").orderBy(F.col("updated_timestamp").desc())

deduped_df = (
    df_raw
    .withColumn("rn", F.row_number().over(dedup_window))
    .filter(F.col("rn") == 1)
    .drop("rn")
)
```

### 2.D. Atomic SCD Type 1 MERGE INTO

SCD Type 1 overwrites changed attributes in place without keeping historical versions. Adding the change condition inside `WHEN MATCHED AND (...)` avoids rewriting rows whose values did not actually change, reducing Delta file churn and speeding up the merge.

```sql
MERGE INTO enterprise_dw.silver_curated.dim_customer AS target
USING silver_customer_stg AS source
ON target.customer_id = source.customer_id
WHEN MATCHED AND (
    target.customer_name <> source.customer_name OR
    target.email <> source.email
) THEN UPDATE SET
    target.customer_name = source.customer_name,
    target.email = source.email,
    target._last_updated_at = current_timestamp()
WHEN NOT MATCHED THEN INSERT (
    customer_id, customer_name, email, _last_updated_at
) VALUES (
    source.customer_id, source.customer_name, source.email, current_timestamp()
);
```

### 2.E. Slowly Changing Dimension Type 2 (SCD Type 2) Historical MERGE

SCD Type 2 preserves full attribute history by expiring the old row (`is_current = false`) and inserting a new active row whenever a tracked column changes. The `UNION ALL` trick emits a duplicate staged row with a `NULL` `merge_key` so the single `MERGE` statement can both expire the matched row and insert the new version atomically.

```sql
WITH staged_updates AS (
    SELECT source.customer_id AS merge_key, source.*
    FROM silver_customer_stg source
    
    UNION ALL
    
    -- Rows that exist and changed: force an insert by generating a NULL merge_key
    SELECT NULL AS merge_key, source.*
    FROM silver_customer_stg source
    JOIN enterprise_dw.silver_curated.dim_customer_scd2 target
      ON target.customer_id = source.customer_id
     AND target.is_current = true
    WHERE target.email <> source.email OR target.tier <> source.tier
)
MERGE INTO enterprise_dw.silver_curated.dim_customer_scd2 AS target
USING staged_updates AS source
ON target.customer_id = source.merge_key AND target.is_current = true
WHEN MATCHED AND (target.email <> source.email OR target.tier <> source.tier) THEN
    UPDATE SET 
        target.is_current = false,
        target.end_date = current_date()
WHEN NOT MATCHED THEN
    INSERT (customer_id, email, tier, start_date, end_date, is_current)
    VALUES (source.customer_id, source.email, source.tier, current_date(), NULL, true);
```

### 2.F. Delta Change Data Feed (CDF) Query & Streaming

Without Change Data Feed, downstream pipelines must diff entire table snapshots to spot updates and deletes. Enabling `delta.enableChangeDataFeed` records row-level `insert`, `update_preimage`, `update_postimage`, and `delete` events that you can query incrementally via `table_changes(table, start_version, end_version)`.

```sql
-- 1. Enable CDF on table
ALTER TABLE enterprise_dw.silver_curated.dim_customer 
SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

-- 2. Query changes across commit versions
SELECT * FROM table_changes('enterprise_dw.silver_curated.dim_customer', 1, 5);
```

---

## 3. Physical Layout, Performance Tuning & Optimization Syntaxes

### 3.A. Liquid Clustering (CLUSTER BY) DDL & In-Place Alteration

Traditional Hive `partitionBy` fails on high-cardinality columns and forces a full rewrite when query patterns change. Liquid Clustering (`CLUSTER BY`) co-locates data adaptively across 1–4 columns of any cardinality, and `ALTER TABLE ... CLUSTER BY` changes keys immediately as a metadata operation for future writes.

```sql
-- Create table clustered dynamically (replaces partitionBy and Z-ORDER)
CREATE TABLE IF NOT EXISTS enterprise_dw.gold_analytics.fact_orders (
    order_id STRING,
    customer_id STRING,
    store_id STRING,
    order_date DATE,
    revenue DOUBLE
)
USING DELTA
CLUSTER BY (order_date, store_id);

-- Change clustering columns dynamically without rewriting existing data
ALTER TABLE enterprise_dw.gold_analytics.fact_orders
CLUSTER BY (customer_id, order_date);
```

### 3.B. Compaction (OPTIMIZE) and Purging (VACUUM)

Frequent micro-batch appends accumulate thousands of tiny Parquet files that slow down scans, while deleted files stay on disk for Time Travel. `OPTIMIZE` bin-packs small files into ~1 GB chunks for faster reads, and `VACUUM` permanently removes unreferenced files older than the retention window (default 168 hours)—setting retention shorter breaks Time Travel prior to that cutoff.

```sql
-- Bin-pack small files into 1GB files
OPTIMIZE enterprise_dw.gold_analytics.fact_orders;

-- Purge stale uncommitted and deleted files older than retention period (default 168 hours = 7 days)
VACUUM enterprise_dw.gold_analytics.fact_orders RETAIN 168 HOURS;
```

### 3.C. Time Travel & Disaster Recovery Rollback

Bad deployments or accidental deletes happen even with careful ETL. Because Delta Lake keeps historical snapshots in `_delta_log/`, you can inspect prior state using `VERSION AS OF` or `TIMESTAMP AS OF`, and `RESTORE TABLE` instantly rolls the table back by writing a new commit without losing the audit trail.

```sql
-- Query past state by version or timestamp
SELECT * FROM enterprise_dw.gold_analytics.fact_orders VERSION AS OF 3;
SELECT * FROM enterprise_dw.gold_analytics.fact_orders TIMESTAMP AS OF '2026-11-20 00:00:00';

-- Disaster recovery: Roll table back to prior known-good commit
RESTORE TABLE enterprise_dw.gold_analytics.fact_orders TO VERSION AS OF 2;
```

### 3.D. Broadcast Hash Join vs Shuffle Join Tuning

Default Sort-Merge Joins shuffle both tables across the cluster network, which dominates runtime when joining a huge fact table with a small dimension table. Wrapping the small table in `F.broadcast()` (or raising `autoBroadcastJoinThreshold`) ships a read-only copy to every executor so the join runs locally with zero shuffle—just avoid broadcasting tables large enough to OOM the driver.

```python
from pyspark.sql import functions as F

# Adjust automatic broadcast threshold (default 10MB; set to 50MB)
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", str(50 * 1024 * 1024))

# Explicit broadcast hint
joined_df = fact_df.join(
    F.broadcast(dim_store_df),
    on="store_id",
    how="inner"
)
```

### 3.E. Adaptive Query Execution (AQE) Production Parameters

Static Spark query plans guess wrong when filters shrink tables unevenly or produce skewed join keys. Enabling AQE lets Spark re-optimize at runtime between stages: coalescing tiny post-shuffle partitions, splitting skewed partitions to eliminate straggler tasks, and reading shuffle blocks locally when possible.

```python
# Adaptive Query Execution (AQE) optimization flags
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true") # Merges small partitions post-shuffle
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")          # Splits skewed partition keys
spark.conf.set("spark.sql.adaptive.localShuffleReader.enabled", "true")# Fast local shuffle reads
```

---

## 4. Lakeflow Pipelines (SDP/DLT), dbutils & CI/CD Syntaxes

### 4.A. dbutils Widgets (ADF Parameter Passing) & Secrets

Building separate notebooks for every table creates maintenance sprawl in enterprise pipelines. This pattern accepts a single serialized JSON widget (`adlsParameters`) from Azure Data Factory, dynamically reads and merges the target Delta table, pulls credentials safely from Key Vault via `dbutils.secrets.get()`, and returns a JSON status payload with `dbutils.notebook.exit()`.

```python
import json
from pyspark.sql import functions as F
from delta.tables import DeltaTable

# 1. Simple Widgets for ADF parameter injection
dbutils.widgets.text("pipeline_run_id", "default_001", "Pipeline Run ID")
dbutils.widgets.dropdown("env", "dev", ["dev", "staging", "prod"], "Environment")
run_id = dbutils.widgets.get("pipeline_run_id")
env = dbutils.widgets.get("env")

# 2. Enterprise Metadata-Driven Ingestion Pattern (Serialized JSON Widget)
# ADF passes dynamic table/entity configuration via single 'adlsParameters' widget:
dbutils.widgets.text("adlsParameters", json.dumps({
    "source_path": "abfss://raw@adlsgen2.dfs.core.windows.net/orders/",
    "source_format": "parquet",
    "target_table": "catalog_prod.silver.orders",
    "flow_type": "incremental",
    "upsert_key": "order_id"
}), "ADF Parameter Payload")

raw_params = dbutils.widgets.get("adlsParameters")
config = json.loads(raw_params) if raw_params else {}

# 3. Dynamic Ingestion, Temp View Staging & Lineage
df_source = spark.read.format(config.get("source_format", "parquet")).load(config["source_path"])
df_source.createOrReplaceTempView("vwData")
df_transformed = spark.table("vwData").withColumn("_ingested_at", F.current_timestamp())

# 4. Idempotent Delta Upsert / Merge
target_tbl = config["target_table"]
key = config["upsert_key"]
if DeltaTable.isDeltaTable(spark, target_tbl):
    delta_target = DeltaTable.forName(spark, target_tbl)
    (delta_target.alias("tgt").merge(
        df_transformed.alias("src"),
        f"tgt.{key} = src.{key}"
    ).whenMatchedUpdateAll().whenNotMatchedInsertAll().execute())
else:
    df_transformed.write.format("delta").mode("overwrite").saveAsTable(target_tbl)

# 5. Handshake Exit Telemetry back to ADF
dbutils.notebook.exit(json.dumps({
    "status": "SUCCESS",
    "rows_processed": df_transformed.count(),
    "target": target_tbl
}))

# Key Vault secret access
secret_val = dbutils.secrets.get(scope="keyvault-scope", key="storage-account-key")
```

### 4.B. Lakeflow / DLT Declarative Tables with Data Quality Expectations

In Lakeflow (DLT), you declare *what* each table should contain instead of manually wiring job order and checkpoints. `@dlt.expect` logs data quality warnings while keeping rows, whereas `@dlt.expect_or_drop` silently discards violating rows so only clean data reaches downstream Silver and Gold tables.

```python
import dlt
from pyspark.sql import functions as F

# Bronze streaming table via Auto Loader
@dlt.table(
    name="bronze_orders",
    comment="Raw ingested orders stream from cloud landing zone"
)
def bronze_orders():
    return (
        spark.readStream
        .format("cloudFiles")
        .option("cloudFiles.format", "json")
        .load("/Volumes/enterprise_dw/raw_bronze/raw_landing_files/orders/")
    )

# Silver table with data quality constraints
@dlt.table(
    name="silver_orders",
    comment="Cleaned orders with valid amount and non-null customer"
)
@dlt.expect_or_drop("valid_order_id", "order_id IS NOT NULL")
@dlt.expect_or_drop("positive_amount", "amount > 0")
@dlt.expect("recent_date", "order_date >= '2020-01-01'") # Logs warning metric without dropping
def silver_orders():
    return (
        dlt.read_stream("bronze_orders")
        .select("order_id", "customer_id", "amount", "order_date", "_ingested_at")
    )
```

### 4.C. Pure PySpark Data Quality Quarantine Pattern

Outside of DLT, you still need a reusable way to isolate bad records without halting the entire batch pipeline. This helper splits a DataFrame into valid and invalid rows using a single SQL predicate and tags quarantined rows with a reason and timestamp for downstream alerting and replay.

```python
from pyspark.sql import functions as F

def split_and_quarantine(df, validation_rule: str, quarantine_reason: str):
    valid_df = df.filter(validation_rule)
    quarantine_df = (
        df.filter(f"NOT ({validation_rule})")
        .withColumn("_quarantine_reason", F.lit(quarantine_reason))
        .withColumn("_quarantined_at", F.current_timestamp())
    )
    return valid_df, quarantine_df
```

### 4.D. Databricks Asset Bundles (DABs) databricks.yml Definition

Clicking through the Databricks UI to configure jobs and permissions makes multi-environment deployments brittle and hard to review. DABs define jobs, tasks, target workspaces, and `run_as` service principals in version-controlled YAML so CI/CD can validate and deploy identically across `dev` and `prod`.

```yaml
bundle:
  name: enterprise-dw-pipeline

targets:
  dev:
    mode: development
    default: true
    workspace:
      host: https://adb-dev.azuredatabricks.net

  prod:
    mode: production
    workspace:
      host: https://adb-prod.azuredatabricks.net
    run_as:
      service_principal_name: 00000000-0000-0000-0000-000000000000

resources:
  jobs:
    nightly_etl_job:
      name: "Nightly-Silver-Gold-Pipeline"
      tasks:
        - task_key: "run_etl"
          notebook_task:
            notebook_path: ./notebooks/01_etl_runner.py
          job_cluster_key: "standard_etl_cluster"
```

---

## 5. GenAI, RAG, Foundation Models & Model Serving Syntaxes

### 5.A. Databricks Foundation Model Serving via OpenAI SDK Client

Databricks Foundation Model Serving endpoints speak the OpenAI REST API, so you can reuse the standard `openai` Python SDK with zero vendor lock-in. Point `base_url` at `/serving-endpoints` and pass a runtime token (or secret) to call both chat models and `databricks-bge-large-en` embeddings inside your private workspace boundary.

```python
from openai import OpenAI
import os

# Dynamic resolution of Databricks authentication token and serving URL
try:
    token = dbutils.notebook.entry_point.getDbutils().notebook().getContext().apiToken().get()
    host = dbutils.notebook.entry_point.getDbutils().notebook().getContext().apiUrl().get()
except Exception:
    token = os.environ.get("DATABRICKS_TOKEN", "")
    host = os.environ.get("DATABRICKS_HOST", "https://<databricks-instance>.azuredatabricks.net")

client = OpenAI(api_key=token, base_url=f"{host.rstrip('/')}/serving-endpoints")

# 1. Text Generation with Foundation Model (Claude / Llama / DBRX)
chat_response = client.chat.completions.create(
    model="databricks-claude-opus-4-6",
    messages=[
        {"role": "system", "content": "You are a Databricks enterprise data architect."},
        {"role": "user", "content": "Explain Liquid Clustering benefits."}
    ],
    max_tokens=1000,
    temperature=0.1
)
response_text = chat_response.choices[0].message.content

# 2. Embedding Generation with Databricks BGE Foundation Model
embedding_response = client.embeddings.create(
    model="databricks-bge-large-en",
    input=["Delta Lake provides ACID transactions.", "Spark unifies batch and streaming."]
)
embeddings = [item.embedding for item in embedding_response.data]  # 1024-dim vectors
```

### 5.B. In-Memory Vector Indexing with FAISS Cosine Normalization

When prototyping RAG or searching small document sets, spinning up a managed vector DB adds unnecessary overhead. Normalizing embedding vectors to unit length (`faiss.normalize_L2`) turns FAISS's fast inner-product index (`IndexFlatIP`) into exact cosine similarity scores between `0.0` and `1.0`—remember to normalize the query vector too before calling `index.search()`.

```python
import numpy as np
import faiss

# Convert embeddings list to float32 matrix
embeddings_matrix = np.array(embeddings, dtype="float32")
dimension = embeddings_matrix.shape[1]  # 1024 for BGE-large

# Cosine trick: L2 normalization converts Inner Product to Cosine Similarity
faiss.normalize_L2(embeddings_matrix)
index = faiss.IndexFlatIP(dimension)
index.add(embeddings_matrix)

# Vector Query Search
query = "How does Delta Lake guarantee atomicity?"
query_emb = np.array([item.embedding for item in client.embeddings.create(
    model="databricks-bge-large-en", input=[query]
).data], dtype="float32")
faiss.normalize_L2(query_emb)

top_k = 3
scores, indices = index.search(query_emb, top_k)
# indices[0] contains chunk IDs, scores[0] contains exact cosine similarity [0.0 - 1.0]
```

### 5.C. Hugging Face PyTorch Manual Inference & Softmax Probabilities

When you need full control over batching, truncation, or raw class scores, calling the Hugging Face tokenizer and PyTorch model directly beats the high-level `pipeline()` wrapper. Wrapping the forward pass in `torch.no_grad()` disables gradient tracking to save memory, and `torch.softmax()` turns raw logits into calibrated probabilities that sum to `1.0`.

```python
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

model_name = "distilbert-base-uncased-finetuned-sst-2-english"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name)

# Manual tokenization and forward pass (inspecting internal tensor math)
text = "Databricks Liquid Clustering resolved our query latency bottlenecks."
inputs = tokenizer(text, return_tensors="pt", truncation=True, max_length=512)

with torch.no_grad():
    outputs = model(**inputs)
    logits = outputs.logits  # Raw unnormalized scores
    probabilities = torch.softmax(logits, dim=-1)

predicted_class = torch.argmax(probabilities, dim=-1).item()
label = model.config.id2label[predicted_class]
confidence = probabilities[0][predicted_class].item()
```

### 5.D. Parameter-Efficient Fine-Tuning (LoRA / PEFT) with Trainer

Full fine-tuning updates every weight in a transformer, demanding huge GPU memory and large checkpoints. LoRA freezes the base model and trains tiny rank-`r` adapter matrices on attention projections (`q_lin`, `v_lin`)—here ~0.22% of parameters—cutting VRAM usage dramatically while keeping a higher learning rate (`2e-4`) effective.

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification, TrainingArguments, Trainer
from peft import LoraConfig, get_peft_model, TaskType

base_model_name = "distilbert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(base_model_name)
base_model = AutoModelForSequenceClassification.from_pretrained(base_model_name, num_labels=3)

# Configure LoRA adapter (trains 0.22% of parameters: ~150K vs ~67M)
lora_config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    r=8,                                # Rank of low-rank matrices
    lora_alpha=32,                      # Scaling factor (alpha/r = 4x multiplier)
    lora_dropout=0.1,
    target_modules=["q_lin", "v_lin"]   # Adapt Query and Value attention projections
)
peft_model = get_peft_model(base_model, lora_config)

training_args = TrainingArguments(
    output_dir="/tmp/lora-finetuned",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    learning_rate=2e-4,                 # Higher LR typical for LoRA
    eval_strategy="epoch",
    report_to="none"                    # Set to "mlflow" in production
)
trainer = Trainer(model=peft_model, args=training_args, train_dataset=train_ds, eval_dataset=eval_ds)
trainer.train()
```

### 5.E. Multi-Agent Orchestration & Tool Registry Pattern

Hardcoding `if/else` keyword checks to dispatch user questions breaks down as soon as you add more tools. Storing tool functions and descriptions in a central dictionary lets a zero-temperature router LLM pick the right tool dynamically and return structured JSON so the orchestrator can execute it deterministically.

```python
import json

# Define specialized tools dictionary
TOOLS = {
    "rag_search": {"fn": tool_rag_search, "desc": "Search document database using RAG"},
    "sql_query": {"fn": tool_sql_query, "desc": "Run SQL queries on Spark catalog tables"},
    "summarize": {"fn": tool_summarize, "desc": "Summarize long technical documents"}
}

def router_agent(question: str) -> dict:
    # Uses LLM structured reasoning to dynamically route to the best tool
    tool_descs = "\n".join([f"- {k}: {v['desc']}" for k, v in TOOLS.items()])
    prompt = (
        f"Select the best tool for this question: '{question}'\n"
        f"Available tools:\n{tool_descs}\n"
        f"Respond ONLY with valid JSON: {{\"tool\": \"tool_name\", \"reason\": \"explanation\"}}"
    )
    res = client.chat.completions.create(
        model="databricks-claude-opus-4-6",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.0
    )
    return json.loads(res.choices[0].message.content)
```

### 5.F. Custom MLflow PyFunc Packaging & Serving Endpoint Config

A RAG pipeline combines artifacts (chunks, FAISS index) and custom orchestration code that standard model flavors cannot package alone. Subclassing `mlflow.pyfunc.PythonModel` loads heavy artifacts once in `load_context()` at container startup, while the endpoint config adds `scale_to_zero_enabled` for cost savings and `auto_capture_config` to log payloads to Delta automatically.

```python
import mlflow
import mlflow.pyfunc
import pickle
import numpy as np
import faiss

# Custom PyFunc Class definition for serving complete RAG pipeline
class RAGPipelineModel(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        with open(context.artifacts["chunks"], "rb") as f:
            self.chunks = pickle.load(f)
        self.index = faiss.read_index(context.artifacts["faiss_index"])
        
    def predict(self, context, model_input):
        questions = model_input["question"].tolist()
        answers = []
        for q in questions:
            # Query FAISS index + call foundation model
            answers.append(self._rag_infer(q))
        return {"response": answers}

# Databricks Model Serving Endpoint creation configuration
serving_config = {
    "name": "rag-document-qa-endpoint",
    "config": {
        "served_entities": [{
            "entity_name": "enterprise_catalog.ai_schema.rag_model",
            "entity_version": "1",
            "workload_size": "Small",
            "scale_to_zero_enabled": True,       # Scale-to-zero cost optimization
            "environment_vars": {
                "DATABRICKS_TOKEN": "{{secrets/scope/token}}",
                "DATABRICKS_HOST": "{{secrets/scope/host}}"
            }
        }],
        "auto_capture_config": {
            "catalog_name": "enterprise_catalog",
            "schema_name": "ai_schema",
            "table_name_prefix": "rag_inference_payloads"  # Auto-logs to Delta
        }
    }
}
```

</details>

