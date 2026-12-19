# 03 — Compute Clusters, Warehouses & Cost Sizing

Visual-first guide to picking the right Databricks compute type, balancing cost vs latency, and preventing runaway DBU bills. Core PySpark & ADB notes live inline in the collapsible drill-down at the bottom of this file.

---

## 1. Choosing the Right Compute Type

Most surprise Databricks bills don't come from bad Spark code — they come from running a workload on the wrong type of compute (like leaving an expensive interactive cluster running overnight for a 5-minute cron job). Different workloads need different startup speeds, concurrency models, and pricing tiers. The decision tree below maps each workload to its best-fit compute type.

```mermaid
flowchart TD
    W(["What are you running?"])
    W -->|"Interactive dev / debugging"| AP["All-Purpose Cluster<br/>(Highest DBU rate; auto-terminate!)"]
    W -->|"Scheduled ETL / prod pipelines"| JB["Job Cluster<br/>(Ephemeral; ~50%+ cheaper than All-Purpose)"]
    W -->|"BI / Power BI / SQL analytics"| SQLW["SQL Warehouse (Serverless / Pro)<br/>(Concurrency + fast cold start)"]
    W -->|"Zero cluster tuning / fast burst"| SL["Serverless Jobs & Notebooks<br/>(Instant start, pay per run)"]
```

**Why this matters in production:** Moving a scheduled ETL pipeline from an **All-Purpose** cluster to a **Job Cluster** is the single easiest cost win on Databricks — often cutting DBUs in half overnight with zero code changes. The catch with **Serverless** is trade-offs on control: you skip the 3–5 minute VM cold start, but you give up custom init scripts, arbitrary VM family picking, and classic VNet peering tweaks (unless configured via Serverless networking policies).

---

## 2. Cluster Architecture & Single-Node vs Multi-Node

A common beginner mistake is spinning up a giant 10-worker cluster and then running Python code that only executes on **one** machine — paying for 10 VMs while 9 sit completely idle. Understanding which job runs on the **Driver** versus the **Workers** keeps you from oversizing the wrong box. The diagram below shows the split and the #1 command that blows up the Driver.

```mermaid
flowchart TD
    DRV["Driver Node<br/>(SparkSession, DAG planner, collect() target)"]
    DRV -->|"Distributes tasks"| W1["Worker 1<br/>(Executors + RAM/Disk cache)"]
    DRV -->|"Distributes tasks"| W2["Worker 2<br/>(Executors + RAM/Disk cache)"]
    DRV -->|"Distributes tasks"| W3["Worker N<br/>(Scales horizontally)"]
    TRAP{{"Anti-Pattern: df.toPandas() / collect()"}} --> DRV
```

**Catch:** Think of the **Driver** as the foreman reading blueprints and the **Workers** as the crew moving bricks — if you run `df.toPandas()` or `.collect()`, you just told the entire crew to dump every brick onto the foreman's desk, crashing the job with `OutOfMemory`. Conversely, if you're only running pandas, API calls, or scikit-learn, pick a **Single-Node** cluster so you don't pay for idle workers sitting around waiting for Spark tasks that never come.

---

## 3. Photon, Spot Instances & Instance Pools

Once you've picked the right cluster type, three hardware levers control your classic-compute bill and wait time: faster C++ execution (**Photon**), cheap spare VMs (**Spot**), and pre-warmed nodes (**Instance Pools**). Each lever fixes a different bottleneck — and each comes with a cost trap if used blindly. The diagram below summarizes when to pull each one.

```mermaid
flowchart TD
    C{{"Cost & Speed Levers"}}
    C -->|"CPU-bound joins / aggs"| PH["Photon Engine (C++ SIMD)<br/>(Higher DBU/hr, often lower TOTAL cost)"]
    C -->|"Fault-tolerant batch workers"| SP["Spot / Preemptible VMs<br/>(Driver on On-Demand; Workers on Spot!)"]
    C -->|"Cut 3-5 min startup lag"| PL["Instance Pools<br/>(Pre-warmed idle VMs — pay VM cost)"]
```

**Why this matters in production:** Don't judge **Photon** by its hourly DBU rate — judge it by **total cost per job**; heavy SQL/Delta joins often finish 2–4× faster and cost *less*, while Python UDF-heavy notebooks fall back to classic Spark and just pay extra for nothing. Same nuance for **Instance Pools**: you skip the Databricks DBU charge while VMs sit idle, **not** the Azure VM bill, so pools only pay off when back-to-back jobs keep them warm.

---

## 4. Guardrails: Autoscaling, Policies & Cost Monitoring

Relying on developers to remember to turn off clusters or pick modest VM sizes fails the moment a workspace scales past five people. Platform teams lock cost limits *before* jobs launch using **Cluster Policies**, then track every dollar afterward through **System Tables**. The flow below shows the end-to-end FinOps loop.

```mermaid
flowchart TD
    ADM(["Platform Admin"]) --> POL["Cluster Policies<br/>(Enforce max workers, auto-terminate, Photon)"]
    POL --> JOB[["Team Clusters / Jobs"]]
    JOB --> TAG["Custom Cost Tags<br/>(env, team, project, pipeline)"]
    TAG --> SYS[("Unity Catalog System Tables<br/>system.billing.usage")]
    SYS --> DASH(["FinOps Chargeback Dashboard<br/>(Catch idle / oversized clusters)"])
```

**Catch:** **Autoscaling** can quietly mask bad code and burn budget if `max_workers` is set too high — a single unoptimized cross-join will happily scale to 30 nodes before you notice. Also remember **`system.billing.usage` is only part of the bill**: it tracks Databricks **DBUs**, *not* the underlying Azure VM, networking, or ADLS storage charges, so true chargeback joins system tables with your Azure Cost Management export.

---

<details>
<summary><b>Syntax Appendix: Core PySpark & Azure Databricks Notes (from repo2)</b></summary>

# Azure Databricks & Apache Spark — PySpark Production Syntax Lab
================================================================================

A comprehensive, production-grade PySpark reference guide translating enterprise Scala and 
Databricks ETL operations into pure, idiomatic PySpark. Covers ADLS Gen2 OAuth configuration, 
dbutils, Managed vs. External tables, schema enforcement, complex types, Catalyst performance 
tuning, Delta write patterns, corrupt record quarantine, Structured Streaming, and the 
metadata-driven ADF ingestion framework.

---

### Section Index & Table of Contents

#### 1. Core Environment & Utilities (Sections 1–3)
* **[1. SparkSession & ADLS Gen2 OAuth Ingestion](#1-sparksession--adls-gen2-oauth-ingestion)**
* **[2. Databricks Utilities (dbutils) Reference](#2-databricks-utilities-dbutils-reference)**
* **[3. Managed vs. External Delta Tables](#3-managed-vs-external-delta-tables)**

#### 2. Ingestion & Transformations (Sections 4–6)
* **[4. Reading Multi-Format Data (CSV, JSON, Delta)](#4-reading-multi-format-data-csv-json-delta)**
* **[5. Schema Definition & Column Transformations](#5-schema-definition--column-transformations)**
* **[6. Handling Complex Data Types (Arrays, Structs, Maps)](#6-handling-complex-data-types-arrays-structs-maps)**

#### 3. Engine Performance & Delta Operations (Sections 7–9)
* **[7. Performance Tuning, Broadcast Joins & Windowing](#7-performance-tuning-broadcast-joins--windowing)**
* **[8. Delta Lake Write Patterns & Upserts (SCD-1)](#8-delta-lake-write-patterns--upserts-scd-1)**
* **[9. Handling Corrupt Records & Quarantine Routing](#9-handling-corrupt-records--quarantine-routing)**

#### 4. Streaming, Metadata Framework & Diagnostics (Sections 10–12)
* **[10. Structured Streaming & Ingestion Engines](#10-structured-streaming--ingestion-engines)**
* **[11. Enterprise Metadata-Driven Ingestion Framework](#11-enterprise-metadata-driven-ingestion-framework)**
* **[12. Catalyst Execution Diagnostics & Cleanup](#12-catalyst-execution-diagnostics--cleanup)**

---

## 1. Core Environment & Utilities (Sections 1–3)

### 1. SparkSession & ADLS Gen2 OAuth Ingestion

#### Storage Authentication Mechanics
Connecting Azure Databricks to ADLS Gen2 via OAuth 2.0 Service Principal tokens eliminates fragile, long-lived storage account keys. The snippet pulls credentials from an Azure Key Vault–backed secret scope and injects them into the Hadoop ABFS driver via `spark.conf.set` so subsequent `abfss://` reads authenticate transparently.

#### Production PySpark Syntax
```python
import os
from pyspark.sql import SparkSession

# Cluster SparkSession reference
spark = SparkSession.builder.getOrCreate()

# Retrieve credentials securely from Azure Key Vault backed secret scope
tenant_id       = dbutils.secrets.get(scope="akv-prod-secrets", key="azure-tenant-id")
client_id       = dbutils.secrets.get(scope="akv-prod-secrets", key="spn-client-id")
client_secret   = dbutils.secrets.get(scope="akv-prod-secrets", key="spn-client-secret")
storage_account = "datalakeprod"

# Configure Hadoop ABFS driver for direct OAuth 2.0 Service Principal authentication
spark.conf.set(f"fs.azure.account.auth.type.{storage_account}.dfs.core.windows.net", "OAuth")
spark.conf.set(f"fs.azure.account.oauth.provider.type.{storage_account}.dfs.core.windows.net",
               "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider")
spark.conf.set(f"fs.azure.account.oauth2.client.id.{storage_account}.dfs.core.windows.net", client_id)
spark.conf.set(f"fs.azure.account.oauth2.client.secret.{storage_account}.dfs.core.windows.net", client_secret)
spark.conf.set(f"fs.azure.account.oauth2.client.endpoint.{storage_account}.dfs.core.windows.net",
               f"https://login.microsoftonline.com/{tenant_id}/oauth2/token")

# Read directly from secure abfss:// endpoint
adls_path = f"abfss://raw@{storage_account}.dfs.core.windows.net/transactions/2026/05/"
df_raw = spark.read.parquet(adls_path)
```

---

### 2. Databricks Utilities (dbutils) Reference

#### Production File System, Parameter & Secret APIs
`dbutils` is the Databricks utility bridge for interacting with distributed storage, notebook parameters, and Key Vault secrets from Python. Use `dbutils.fs` instead of local `os` calls for cloud storage paths, extract ADF-injected parameters via `dbutils.widgets.get()`, and read credentials with `dbutils.secrets.get()` so values stay automatically redacted in logs.
```python
# 1. File System Operations (dbutils.fs)
dbutils.fs.mkdirs("/tmp/pipeline_staging/")
dbutils.fs.put("/tmp/pipeline_staging/meta.json", '{"status": "READY"}', overwrite=True)
preview = dbutils.fs.head("/tmp/pipeline_staging/meta.json", 100)
dbutils.fs.cp("/tmp/pipeline_staging/meta.json", "/tmp/pipeline_staging/meta_backup.json")
file_list = dbutils.fs.ls("/tmp/pipeline_staging/")
dbutils.fs.rm("/tmp/pipeline_staging/", recurse=True)

# 2. Widgets for Parameter Passing (ADF Integration)
dbutils.widgets.text("execution_date", "2026-05-15", "Run Date (YYYY-MM-DD)")
dbutils.widgets.dropdown("environment", "prod", ["dev", "staging", "prod"], "Deployment Tier")

exec_date = dbutils.widgets.get("execution_date")
env_tier = dbutils.widgets.get("environment")

# 3. Secure Secret Retrieval
db_password = dbutils.secrets.get(scope="akv-prod-secrets", key="sql-db-password")

# 4. Cleanup widgets
dbutils.widgets.removeAll()
```

---

### 3. Managed vs. External Delta Tables

#### Storage Architecture & Ownership
* **Managed Table:** Databricks manages metadata and physical cloud files. Dropping the table drops both.
* **External Table:** Points to an explicit storage path (`LOCATION 'abfss://...'`). Dropping the table 
  removes metadata registration only; underlying Parquet files remain intact.

#### Production PySpark & SQL Syntax
```python
# Create sample DataFrame
df_data = spark.createDataFrame([(1, "Alpha", 100.0), (2, "Beta", 250.0)], ["id", "label", "val"])

# 1. Managed Table: Auto-managed in catalog/schema warehouse location
(df_data.write
    .format("delta")
    .mode("overwrite")
    .saveAsTable("catalog_prod.silver.managed_sample"))

# 2. External Table: Persisted to explicit cloud object storage path
(df_data.write
    .format("delta")
    .mode("overwrite")
    .option("path", "abfss://silver@datalake.dfs.core.windows.net/tables/external_sample")
    .saveAsTable("catalog_prod.silver.external_sample"))

# 3. Inspect table ownership and properties
spark.sql("DESCRIBE EXTENDED catalog_prod.silver.managed_sample").show(truncate=False)
spark.sql("DESCRIBE DETAIL catalog_prod.silver.external_sample").show(truncate=False)
```

---

## 2. Ingestion & Transformations (Sections 4–6)

### 4. Reading Multi-Format Data (CSV, JSON, Delta)

#### Batch Ingestion Across Formats
Reading raw landing files cleanly depends on picking the right format options upfront. Always pass an explicit `StructType` schema for production CSVs to avoid an extra `inferSchema` scan, set `multiLine=true` only for pretty-printed JSON (which is not splittable across executors), and prefer `spark.table()` when reading Unity Catalog Delta tables.
```python
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType, DateType

# 1. Ingest CSV with explicit schema (prevents costly inferSchema scans)
csv_schema = StructType([
    StructField("order_id", IntegerType(), False),
    StructField("customer", StringType(), True),
    StructField("amount", DoubleType(), True),
    StructField("order_date", DateType(), True)
])

df_csv = (spark.read
    .format("csv")
    .schema(csv_schema)
    .option("header", "true")
    .option("sep", ",")
    .option("dateFormat", "yyyy-MM-dd")
    .load("abfss://landing@datalake.dfs.core.windows.net/orders/*.csv"))

# 2. Ingest MultiLine JSON documents
df_json = (spark.read
    .option("multiLine", "true")
    .json("abfss://landing@datalake.dfs.core.windows.net/payloads/*.json"))

# 3. Ingest ACID Delta Lake table by path or catalog reference
df_delta_path = spark.read.format("delta").load("abfss://silver@datalake.dfs.core.windows.net/orders")
df_delta_table = spark.table("catalog_prod.silver.orders")
```

---

### 5. Schema Definition & Column Transformations

#### High-Yield PySpark Column Transformations
Silver-layer cleansing standardizes types, handles nulls, derives business tiers, and removes duplicate keys in a single chained DataFrame pipeline. Chaining native `pyspark.sql.functions` keeps execution inside the Catalyst/Photon engine instead of incurring slow Python UDF serialization overhead.
```python
from pyspark.sql.functions import col, lit, when, to_date, upper, coalesce

# Sample raw customers DataFrame
df_customers = spark.table("catalog_prod.bronze.raw_customers")

# Cleanse, cast, and derive columns
df_clean = (df_customers
    .withColumn("customer_id", col("id").cast("integer"))
    .withColumn("clean_name", upper(coalesce(col("name"), lit("UNKNOWN"))))
    .withColumn("order_date", to_date(col("raw_date_str"), "MM/dd/yyyy"))
    .withColumn("customer_tier",
        when(col("total_spend") >= 10000.0, lit("PLATINUM"))
        .when(col("total_spend") >= 2500.0, lit("GOLD"))
        .otherwise(lit("STANDARD")))
    .filter(col("customer_id").isNotNull())
    .dropDuplicates(["customer_id"]))
```

---

### 6. Handling Complex Data Types (Arrays, Structs, Maps)

#### Manipulating Semi-Structured Payloads
Modern ingestion pipelines routinely land arrays, nested structs, JSON strings, and dynamic maps that must be flattened for SQL BI tools. `explode_outer()` preserves parent rows with null/empty arrays, dot notation pulls struct fields without multiplying rows, `from_json()` parses JSON strings in one vectorized pass, and `collect_set()` rolls rows back up into unique arrays.
```python
from pyspark.sql.functions import col, explode_outer, posexplode, from_json, collect_set, map_keys
from pyspark.sql.types import StructType, StructField, StringType, DoubleType, MapType

# 1. Explode Arrays (preserve parent rows with explode_outer)
df_exploded = df_orders.select("order_id", "customer", explode_outer("items").alias("item"))

# 2. Flatten Nested Struct
df_flat_struct = df_users.select(
    col("user_id"),
    col("profile.first_name").alias("first_name"),
    col("profile.email").alias("email")
)

# 3. Parse JSON string payload into strongly typed Struct
payload_schema = StructType([
    StructField("status", StringType()),
    StructField("latency_ms", DoubleType())
])
df_parsed = df_stream.withColumn("parsed", from_json(col("raw_payload"), payload_schema))

# 4. MapType key extraction
df_mapped = df_telemetry.select(
    col("device_id"),
    col("metadata")["firmware_version"].alias("firmware")
)

# 5. Reverse Aggregation: Group rows back into unique arrays
df_aggregated = df_sales.groupBy("customer_id").agg(collect_set("category").alias("categories"))
```

---

## 3. Engine Performance & Delta Operations (Sections 7–9)

### 7. Performance Tuning, Broadcast Joins & Windowing

#### Query Optimization & Execution Sizing
Most slow Spark jobs trace back to unnecessary shuffles, duplicate keys, or poorly sized partitions. Use `broadcast()` to join small dimension tables without shuffling, apply `row_number()` over a window for deterministic deduplication, and use `repartition()` to rebalance skewed data vs. `coalesce()` to shrink output file counts with no shuffle.
```python
from pyspark.sql.functions import col, broadcast, row_number, sum as spark_sum
from pyspark.sql.window import Window

# 1. Explicit Broadcast Join: Eliminates expensive network shuffle for small tables (<10-50 MB)
df_fact = spark.table("catalog_prod.silver.orders")
df_dim = spark.table("catalog_prod.silver.dim_regions")
df_joined = df_fact.join(broadcast(df_dim), on="region_id", how="inner")

# 2. Analytical Windowing: Deduplication and Running Totals
window_spec = Window.partitionBy("customer_id").orderBy(col("order_date").desc())
df_ranked = df_joined.withColumn("row_num", row_number().over(window_spec))
df_latest_orders = df_ranked.filter(col("row_num") == 1).drop("row_num")

# 3. Partition Control: Coalesce vs Repartition
# Repartition: Full network shuffle; balances data uniformly or adjusts partition counts up/down
df_repartitioned = df_latest_orders.repartition(64, "customer_id")

# Coalesce: Merges local partitions without network shuffle; strictly reduces partition counts
df_compact = df_latest_orders.coalesce(4)
```

---

### 8. Delta Lake Write Patterns & Upserts (SCD-1)

#### Schema Evolution & Atomic MERGE
Delta Lake enforces schemas by default and aborts writes when unexpected columns arrive. Setting `mergeSchema=true` safely adds new columns on append (old rows receive `NULL`), while `DeltaTable.merge()` performs an atomic SCD Type 1 upsert matching on primary key without duplicating rows on retry.
```python
from delta.tables import DeltaTable

# 1. Schema Evolution: Append data while automatically incorporating newly added columns
(df_new_records.write
    .format("delta")
    .mode("append")
    .option("mergeSchema", "true")
    .saveAsTable("catalog_prod.silver.orders"))

# 2. Atomic Slowly Changing Dimension Type 1 (SCD-1) MERGE / Upsert
target_delta = DeltaTable.forName(spark, "catalog_prod.silver.orders")
incoming_updates = spark.table("staging_order_updates")

(target_delta.alias("target")
    .merge(
        incoming_updates.alias("source"),
        "target.order_id = source.order_id"
    )
    .whenMatchedUpdate(set={
        "amount": "source.amount",
        "order_status": "source.order_status",
        "updated_timestamp": "current_timestamp()"
    })
    .whenNotMatchedInsertAll()
    .execute())
```

---

### 9. Handling Corrupt Records & Quarantine Routing

#### Defensive PERMISSIVE Ingestion Architecture
A single truncated JSON line should not kill an entire nightly ingestion batch. Setting `mode=PERMISSIVE` with `columnNameOfCorruptRecord="_corrupt_record"` keeps valid rows flowing while capturing raw malformed lines so you can route them cleanly to a quarantine Delta table for alerts and debugging.
```python
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType

# Schema includes designated quarantine column `_corrupt_record`
robust_schema = StructType([
    StructField("id", IntegerType(), True),
    StructField("name", StringType(), True),
    StructField("score", DoubleType(), True),
    StructField("_corrupt_record", StringType(), True)
])

df_payloads = (spark.read
    .format("json")
    .schema(robust_schema)
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt_record")
    .load("abfss://landing@datalake.dfs.core.windows.net/events/*.json"))

# Route clean records to Silver; quarantine malformed records for alerts
df_clean = df_payloads.filter(col("_corrupt_record").isNull()).drop("_corrupt_record")
df_quarantine = df_payloads.filter(col("_corrupt_record").isNotNull())

(df_quarantine.write
    .format("delta")
    .mode("append")
    .saveAsTable("catalog_prod.quarantine.malformed_events"))
```

---

## 4. Streaming, Metadata Framework & Diagnostics (Sections 10–12)

### 10. Structured Streaming & Ingestion Engines

#### Auto Loader & Event Hubs Incremental Streaming
Auto Loader (`cloudFiles`) turns cloud object storage drops into an incremental stream without manual filename tracking or full directory rescans. Pairing it with `trigger(availableNow=True)` drains all pending files in micro-batches and stops compute afterward, giving you exactly-once streaming guarantees at scheduled-batch cost.
```python
# 1. Auto Loader (cloudFiles): Incremental file discovery with checkpoint state
df_stream = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "parquet")
    .option("cloudFiles.schemaLocation", "/checkpoints/schema/orders")
    .load("abfss://landing@datalake.dfs.core.windows.net/orders/"))

# Write micro-batch to Delta with trigger AvailableNow (scheduled batch cadence)
query = (df_stream.writeStream
    .format("delta")
    .option("checkpointLocation", "/checkpoints/state/orders")
    .outputMode("append")
    .trigger(availableNow=True)
    .toTable("catalog_prod.bronze.orders"))

query.awaitTermination()
```

---

### 11. Enterprise Metadata-Driven Ingestion Framework

#### Single Parameterized Notebook Architecture (ADF JSON Widgets)
Rather than maintaining hundreds of near-identical ingestion notebooks, enterprise teams pass a single JSON config string from Azure Data Factory into one generic notebook widget. The notebook parses `flow_type` and `upsert_key` dynamically to decide between overwrite, table initialization, or atomic `MERGE`, then returns a JSON summary via `dbutils.notebook.exit()`.
```python
import json
from delta.tables import DeltaTable

# Step 1: Capture serialized JSON configuration payload from ADF notebook activity
dbutils.widgets.text("adlsParameters", json.dumps({
    "source_path": "abfss://staging@datalake.dfs.core.windows.net/orders",
    "source_format": "parquet",
    "target_table": "catalog_prod.silver.orders",
    "flow_type": "incremental",
    "upsert_key": "order_id"
}), "ADF Parameter Payload")

config = json.loads(dbutils.widgets.get("adlsParameters"))
source_path   = config["source_path"]
source_format = config["source_format"]
target_table  = config["target_table"]
flow_type     = config.get("flow_type", "append")
upsert_key    = config.get("upsert_key", None)

# Step 2: Read source and dynamically execute target write pattern
df_src = spark.read.format(source_format).load(source_path)

if flow_type == "overwrite":
    df_src.write.format("delta").mode("overwrite").saveAsTable(target_table)
    summary = {"status": "SUCCESS", "mode": "overwrite", "rows": df_src.count()}

elif flow_type == "incremental" and upsert_key:
    if not spark.catalog.tableExists(target_table):
        df_src.write.format("delta").saveAsTable(target_table)
        summary = {"status": "SUCCESS", "mode": "initialized", "rows": df_src.count()}
    else:
        target = DeltaTable.forName(spark, target_table)
        (target.alias("t")
            .merge(df_src.alias("s"), f"t.{upsert_key} = s.{upsert_key}")
            .whenMatchedUpdateAll()
            .whenNotMatchedInsertAll()
            .execute())
        summary = {"status": "SUCCESS", "mode": "upsert_merged", "rows": df_src.count()}

# Step 3: Return execution summary back to Azure Data Factory
dbutils.notebook.exit(json.dumps(summary))
```

---

### 12. Catalyst Execution Diagnostics & Cleanup

#### Analyzing DAG Execution Plans & Runtime Switches
Before scaling up cluster size for a slow query, inspect its physical plan with `explain("formatted")` to see where time is actually spent. Look for `PushedFilters` and `PartitionFilters` to confirm storage pruning worked, watch for `Exchange` nodes that indicate expensive shuffles, and reset session configs/widgets at the end of shared notebook runs.
```python
# Analyze execution plan, partition filters, and pushed predicates
df_query = (spark.table("catalog_prod.silver.orders")
    .filter("order_date >= '2026-01-01'")
    .groupBy("customer_id")
    .count())

df_query.explain("formatted")

# Diagnostic Checks in Output:
# 1. PushedFilters: Verifies predicates were pushed down to storage scans.
# 2. PartitionFilters: Verifies partition pruning skipped non-matching folders.
# 3. Exchange: Identifies costly network shuffle stages.

# Reset session configuration state
spark.conf.set("spark.sql.shuffle.partitions", "200")
dbutils.widgets.removeAll()
```

</details>

