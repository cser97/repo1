# 06 — Capacity Units (CUs), CI/CD & DP-600 Optimization

Visual-first guide to Fabric F-SKU capacity smoothing, bursting/throttling diagnostics, Git & Deployment Pipelines CI/CD, and Star Schema modeling best practices for DP-600.

---

## 1. Capacity Units (CUs): Interactive vs Background Smoothing

In Fabric, Spark notebooks, Dataflows, SQL queries, and Power BI reports all pull compute from one shared **F-SKU capacity pool**. Without a shock absorber, a single big nightly Spark job would hit 100% and freeze every live executive dashboard. The flow below shows how Fabric smooths spikes over time—and when it finally starts pushing back.

```mermaid
flowchart TD
    CAP[("Fabric Capacity (F2 ... F2048 CUs)")]
    CAP --> INT["Interactive Ops (Reports, DAX, SQL)<br/>Smoothed over ~5 minutes"]
    CAP --> BG["Background Ops (Spark, Refreshes, DF2)<br/>Smoothed over 24 hours"]
    INT --> CHK{{"Total Usage > 100% CU?"}}
    BG --> CHK
    CHK -->|"Short spike"| BRST["Bursting (Allowed temporarily!)"]
    CHK -->|"Sustained debt"| THR["Throttling (Interactive delays -> reject)"]
```

**Why this matters in production:** Think of **bursting + smoothing** like a credit card for compute—it lets you borrow extra CUs during a short rush and pay it back smoothly over 5 minutes (interactive) or 24 hours (background). The nasty catch is **throttling lag**: a runaway job from *yesterday* can keep eating today's CU debt until interactive reports suddenly feel slow or start rejecting queries, so check the **Fabric Capacity Metrics App** to catch the exact offending item early.

---

## 2. CI/CD: Git Integration & Deployment Pipelines

Editing notebooks, pipelines, and semantic models directly inside a live Production workspace works until one bad save breaks Monday morning's board deck with no undo button. You need version history, peer review, and a clean way to promote changes without accidentally pointing Prod reports at Dev tables. The pipeline below shows the standard three-stage promotion flow.

```mermaid
flowchart TD
    DEV["Dev Workspace<br/>(Connected to Azure DevOps Git)"] -->|"PR + review"| TEST["Test / UAT Workspace<br/>(Deployment Rules swap LH/WH IDs!)"]
    TEST -->|"Validate + Approve"| PROD["Prod Workspace<br/>(Isolated F-SKU capacity)"]
```

**Why this matters in production:** Storing Power BI artifacts in **PBIR/TMDL** text formats finally makes Git pull-request diffs readable instead of opaque binary blobs. The classic gotcha is **hardcoded workspace/Lakehouse IDs**—without **Deployment Rules** (or `fabric-cicd` parameter files) swapping those IDs during promotion, your newly deployed Prod notebook will silently write straight into the Dev Lakehouse.

---

## 3. Star Schema & DP-600 Exam Quick Checklist

Dumping everything into one giant flat table feels convenient when you're building a quick prototype, but it quickly turns DAX measures into slow, fragile spaghetti and bloats memory. Both VertiPaq (Import) and Direct Lake are engineered to slice and dice one specific shape of data fast: a clean **Star Schema**, shown below.

```mermaid
flowchart TD
    F[("Fact Table (Tall & Narrow)<br/>Numeric keys + additive measures only")]
    D1[("DimDate")] -->|"1-to-Many"| F
    D2[("DimCustomer")] -->|"1-to-Many"| F
    D3[("DimProduct")] -->|"1-to-Many"| F
    F --> TIP{{"Avoid: Bi-directional filters | Text keys<br/>Wide flat tables | Calculated cols on Facts"}}
```

**Why this matters in production:** Every extra text column or DAX calculated column on a 100-million-row Fact table multiplies memory cost and stalls Direct Lake framing/column loads—push those calculations upstream into Spark or SQL so they're computed *once*, not on every query. And treat **bi-directional cross-filtering** as a last resort: it can silently introduce ambiguous filter paths that produce wrong totals without throwing an error.

---

## 4. Quick Notes from Core T1, T14 & T16 (F64, Throttling & SQL DB)

- **F64 Gateway & Cost:** Below **F64**, viewers still need Power BI Pro licenses; at **F64+**, free viewers can consume reports — use **Reserved Instances** and pause idle dev capacities to cut cost.
- **3-Tier Throttling:** Sustained CU debt moves from **Interactive Delay** (10 min+) → **Interactive Rejection** → **Background Rejection** — inspect offenders in the Capacity Metrics App.

- **Monitoring Hub vs Capacity Metrics App (DP-700):** Use **Monitoring Hub** to inspect live/failed pipeline and notebook runs; use the **Capacity Metrics App** to trace CU consumption, smoothing, and throttling.
- **CI/CD & Fabric SQL DB:** Use SDK-style `.sqlproj` + DacFx for database schema promotion, and note that Fabric SQL Database vector search/RAG/DAB concepts live in [`azure_sql/`](../azure_sql/README.md).

---

<details>
<summary><b>Syntax Appendix: Full Fabric Production Code Syntax Reference (from repo2)</b></summary>

# Microsoft Fabric Production Code Syntax & Revision Guide
================================================================================

A comprehensive, single-source code syntax cheat sheet for data engineers writing 
production-grade PySpark, Spark SQL, and T-SQL in Microsoft Fabric & Delta Lake.

---

### Section Index & Table of Contents

#### 1. Table DDL, Liquid Clustering & Constraints Syntax
* **[1.A. Create Delta Table with Liquid Clustering & Table Properties](#a-create-delta-table-with-
  liquid-clustering--table-properties)**
* **[1.B. Out-of-line Unenforced Primary Key metadata hint](#b-out-of-line-unenforced-primary-key-metadata-hint)**
* **[1.C. Out-of-line Unenforced Foreign Key metadata hint](#c-out-of-line-unenforced-foreign-key-metadata-hint)**
* **[1.D. Create Warehouse Table with IDENTITY Column and Primary Key](#d-create-warehouse-table-
  with-identity-column-and-primary-key)**

#### 2. File Ingestion Syntaxes (COPY INTO & Auto Loader)
* **[2.A. Idempotent Bulk File Ingestion (COPY INTO)](#a-idempotent-bulk-file-ingestion-copy-into)**
* **[2.B. Auto Loader Stream-Batch Ingestion (cloudFiles)](#b-auto-loader-stream-batch-ingestion-cloudfiles)**
* **[2.C. Malformed Parsing Reader Modes (PERMISSIVE with _corrupt_record)](#c-malformed-parsing-
  reader-modes-permissive-with-_corrupt_record)**
* **[2.D. Unstructured Binary File Ingestion (PDFs / Images)](#d-unstructured-binary-file-ingestion-pdfs--images)**
* **[2.E. Event Time Windowing & Watermarking (Structured Streaming)](#e-event-time-windowing--
  watermarking-structured-streaming)**

#### 3. Database & Real-Time Ingestion Syntaxes (JDBC & EventHubs)
* **[3.A. Parallel Relational DB Ingestion via JDBC](#a-parallel-relational-db-ingestion-via-jdbc)**
* **[3.B. Real-Time Streaming Ingestion (Kafka / EventHubs)](#b-real-time-streaming-ingestion-kafka--eventhubs)**

#### 4. Advanced SQL Transformations, CTEs, Windowing & Quarantining
* **[4.A. Common Table Expression (CTE) Syntax](#a-common-table-expression-cte-syntax)**
* **[4.B. Windowed Deduplication (Selecting latest row per business key)](#b-windowed-deduplication-
  selecting-latest-row-per-business-key)**
* **[4.C. Data Quality Dead-Letter Quarantining (Split Stream in Pure SQL)](#c-data-quality-dead-
  letter-quarantining-split-stream-in-pure-sql)**

#### 5. Atomic Upserts (MERGE INTO) & CDC Reconciliation Syntaxes
* **[5.A. Atomic SCD Type 1 Upsert Syntax](#a-atomic-scd-type-1-upsert-syntax)**
* **[5.B. Slowly Changing Dimension Type 2 (SCD Type 2) 2-Step Syntax](#b-slowly-changing-dimension-
  type-2-scd-type-2-2-step-syntax)**
* **[5.C. CDC Stream MERGE (Handling DML Operations)](#c-cdc-stream-merge-reconciliation-handling-
  delete-update-insert)**
* **[5.D. Query Native Delta Change Data Feed (CDF)](#d-query-native-delta-change-data-feed-cdf)**

#### 6. Query Plan Inspection (EXPLAIN) & Metadata Commands Syntax
* **[6.A. Inspect PySpark Query Execution Plan (DAG)](#a-inspect-pyspark-query-execution-plan-dag)**
* **[6.B. SQL Query Execution Plan Syntax](#b-sql-query-execution-plan-syntax)**
* **[6.C. Metadata Inspection Commands](#c-metadata-inspection-commands)**

#### 7. Time Travel, Versioning & Table Disaster Recovery Syntax
* **[7.A. Inspect Table History & Commit Versions](#a-inspect-table-history--commit-versions)**
* **[7.B. Query Historical Version (Time Travel by Version Number)](#b-query-historical-version-
  time-travel-by-version-number)**
* **[7.C. Query Historical Version (Time Travel by Timestamp)](#c-query-historical-version-time-travel-by-timestamp)**
* **[7.D. Table Disaster Recovery (Instant Rollback)](#d-table-disaster-recovery-instant-rollback-
  to-previous-commit-version)**

#### 8. Table Maintenance, Performance Tuning & Vacuuming Syntax
* **[8.A. Direct Lake Power BI V-Order Activation](#a-direct-lake-power-bi-v-order-activation)**
* **[8.B. File Compaction & Liquid Clustering Re-indexing](#b-file-compaction--liquid-clustering-re-indexing)**
* **[8.C. Legacy Z-Order Compaction Syntax](#c-legacy-z-order-compaction-syntax)**
* **[8.D. Vacuum Storage Cleanup (Deleting Old Files)](#d-vacuum-storage-cleanup-deleting-
  unreferenced-files-older-than-7-days)**
* **[8.E. Emergency Zero-Retention Vacuum Override Syntax](#e-emergency-zero-retention-vacuum-override-syntax)**

#### 9. Fabric Utilities (mssparkutils), Child Notebook Orchestration & Secrets
* **[9.A. Environment & Workspace Metadata Retrieval](#a-environment--workspace-metadata-retrieval)**
* **[9.B. Secret Retrieval from Azure Key Vault](#b-secret-retrieval-from-azure-key-vault)**
* **[9.C. Programmatic Child Notebook Orchestration](#c-programmatic-child-notebook-orchestration)**
* **[9.D. File System Operations](#d-file-system-operations)**
* **[9.E. Session-Level Spark Hardware Sizing (%%configure magic)](#e-session-level-spark-hardware-
  sizing-configure-magic)**
* **[9.F. Passing Workspace / Session Variables into Spark SQL Cells](#f-passing-workspace--session-
  variables-into-spark-sql-cells)**

#### 10. Data Masking & UDF Syntax (Security vs. Transformation)
* **[10.A. Engine-Level Dynamic Data Masking (DDM) Syntax in SQL](#a-engine-level-dynamic-data-
  masking-ddm-syntax-in-sql)**
* **[10.B. PySpark User Defined Function (UDF) Transformation Syntax](#b-pyspark-user-defined-
  function-udf-transformation-syntax)**
* **[10.C. Dynamic Schema Alignment Across Evolving Source DataFrames](#c-dynamic-schema-alignment-
  across-evolving-source-dataframes)**
* **[10.D. SQL Endpoint / Synapse Warehouse Row-Level Security (RLS) (T-SQL)](#d-sql-endpoint--
  synapse-warehouse-row-level-security-rls-t-sql)**

#### 11. Production Notebook Lifecycle & Orchestration Syntaxes
* **[11.A. Parameter Extraction & Logger Setup](#a-parameter-extraction--logger-setup)**
* **[11.B. Defensive Pre-Execution Guard](#b-defensive-pre-execution-guard)**
* **[11.C. Data Factory Exit Payload](#c-data-factory-exit-payload)**

#### 12. High Concurrency Spark Session Optimization (Preventing Collisions)
* **[12.A. Thread-Safe Dynamic Session View Names (Pattern A)](#a-thread-safe-dynamic-session-view-names-pattern-a)**
* **[12.B. Isolated Physical Staging Tables (Pattern B)](#b-isolated-physical-staging-tables-pattern-b)**

---

## 1. Table DDL, Liquid Clustering & Constraints Syntax


### A. Create Delta Table with Liquid Clustering & Table Properties

Use this DDL when creating a new Bronze/Silver/Gold Delta table that needs fast filtering without rigid folder partitioning or manual skew management. `CLUSTER BY` dynamically groups data on up to 4 columns as data arrives, while `TBLPROPERTIES` enables Change Data Feed (`CDF`) plus automatic write optimization and small-file compaction. The underscore-prefixed audit columns capture lineage and run context for debugging and backfills.

```sql
CREATE TABLE IF NOT EXISTS dbo.sales_transactions (
    transaction_id STRING NOT NULL,
    store_id STRING NOT NULL,
    customer_id STRING,
    amount DOUBLE,
    transaction_date DATE,
    transaction_timestamp TIMESTAMP,
    
    -- Operational Metadata Columns
    _source_file STRING,
    _load_timestamp TIMESTAMP,
    _last_updated_timestamp TIMESTAMP,
    _pipeline_run_id STRING
)
USING DELTA
CLUSTER BY (store_id, transaction_date)
TBLPROPERTIES (
    'delta.enableChangeDataFeed' = 'true',        -- Enables row-level CDC tracking
    'delta.autoOptimize.optimizeWrite' = 'true',  -- Prevents small file writes
    'delta.autoOptimize.autoCompact' = 'true'     -- Auto-compacts small files
);
```


### B. Out-of-line Unenforced Primary Key metadata hint

Use an unenforced primary key constraint when you want Power BI Direct Lake and the Polaris SQL optimizer to know a column is unique without slowing down Spark writes. Spark does not validate uniqueness on insert, so your ETL pipeline is still responsible for preventing duplicate keys. The payoff is faster aggregations and fewer redundant joins at query time.

```sql
-- For Polaris/Power BI Query Optimizer
ALTER TABLE dbo.sales_transactions 
ADD CONSTRAINT PK_SalesTransactions PRIMARY KEY (transaction_id) NOT ENFORCED;
```


### C. Out-of-line Unenforced Foreign Key metadata hint

Use an unenforced foreign key constraint to declare star-schema relationships between fact and dimension tables for the query optimizer. Because it is `NOT ENFORCED`, Delta skips expensive write-time referential integrity checks and relies on your pipeline to keep keys valid. The optimizer uses this metadata to eliminate unnecessary joins and generate tighter execution plans for Direct Lake queries.

```sql
ALTER TABLE dbo.sales_transactions 
ADD CONSTRAINT FK_Sales_Customer FOREIGN KEY (customer_id) REFERENCES dbo.dim_customer(customer_id) NOT ENFORCED;
```


### D. Create Warehouse Table with IDENTITY Column and Primary Key

Use this pattern in Fabric Data Warehouse when building dimension tables that need stable, engine-managed surrogate keys decoupled from source system IDs. `IDENTITY(1,1)` auto-generates sequential integers on insert, and the `NOT ENFORCED` primary key supplies optimizer metadata without enforcing uniqueness checks during bulk loads.

```sql
CREATE TABLE dbo.dim_customer (
    customer_sk INT IDENTITY(1,1) NOT NULL,
    customer_id VARCHAR(50) NOT NULL,
    customer_name VARCHAR(100),
    email VARCHAR(100),
    is_current BIT
);

-- Apply Primary Key constraint on the surrogate key
ALTER TABLE dbo.dim_customer 
ADD CONSTRAINT PK_DimCustomer PRIMARY KEY (customer_sk) NOT ENFORCED;
```

---

## 2. File Ingestion Syntaxes (`COPY INTO` & Auto Loader)


### A. Idempotent Bulk File Ingestion (COPY INTO)

Use `COPY INTO` for scheduled bulk loads from OneLake/ADLS where rerunning the job must not duplicate rows. Delta tracks previously loaded file paths inside `_delta_log`, so retries ingest only new files. Setting `mergeSchema` lets the table absorb new columns automatically, while `ignoreChanges` prevents failures if source files are overwritten or removed.

```sql
COPY INTO dbo.sales_transactions
FROM 'abfss://ws-contoso@onelake.dfs.fabric.microsoft.com/lakehouse.Lakehouse/Files/raw/sales/'
FILEFORMAT = 'PARQUET'
COPY_OPTIONS (
    'mergeSchema' = 'true',
    'ignoreChanges' = 'true'
);
```


### B. Auto Loader Stream-Batch Ingestion (cloudFiles)

Use Auto Loader when landing folders grow large and full directory listings become slow or expensive on scheduled runs. `cloudFiles` tracks discovered files and inferred schema inside `checkpointLocation` and `schemaLocation`, while capturing malformed fields in `_rescued_data` instead of crashing the batch. Using `trigger(availableNow=True)` drains all pending files incrementally and then shuts down like a batch job.

```python
from pyspark.sql.functions import col, current_timestamp, input_file_name

raw_stream = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "Files/checkpoints/sales_schema")
    .option("cloudFiles.rescuedDataColumn", "_rescued_data") -- Captures corrupted records
    .load("Files/raw/sales/")
    .withColumn("_source_file", input_file_name())
    .withColumn("_load_timestamp", current_timestamp())
)

query = (
    raw_stream.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "Files/checkpoints/sales_write")
    .trigger(availableNow=True) -- Process pending files and shut down cluster
    .toTable("dbo.sales_transactions")
)
query.awaitTermination()
```


### C. Malformed Parsing Reader Modes (PERMISSIVE with _corrupt_record)

Use `PERMISSIVE` mode when ingesting messy CSV or JSON files so a single malformed row does not crash the entire pipeline. Spark routes any unparseable raw line into the `_corrupt_record` column while still loading valid rows normally. Inspect and quarantine non-null `_corrupt_record` rows before writing downstream, or that extra column will break strict target schemas.

```python
df_legacy = (
    spark.read.format("csv")
    .option("header", "true")
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt_record")
    .load("Files/raw/legacy_csv/")
)
```


### D. Unstructured Binary File Ingestion (PDFs / Images)

Use the `binaryFile` reader when loading raw PDFs, images, or other unstructured assets into OneLake for downstream OCR, parsing, or RAG pipelines. `pathGlobFilter` restricts ingestion to `*.pdf` files while `recursiveFileLookup` traverses nested subdirectories automatically. Each row includes file metadata (`path`, `modificationTime`, `length`) plus the raw byte `content`, so filter or process large files in batches to avoid memory pressure.

```python
df_binary = (
    spark.read.format("binaryFile")
    .option("pathGlobFilter", "*.pdf")
    .option("recursiveFileLookup", "true")
    .load("Files/raw/documents/")
)
```


### E. Event Time Windowing & Watermarking (Structured Streaming)

Use event-time watermarking when streaming sensor or app events arrive late or out of order due to network lag. `withWatermark("timestamp", "2 minutes")` keeps each 5-minute aggregation window open for 2 extra minutes past the latest seen event time before finalizing output. Events arriving later than the watermark are dropped, which keeps streaming state memory bounded.

```python
# Handles network lag by delaying window closure by a 2-minute watermark
from pyspark.sql.functions import avg, window

df_windowed = (
    df_stream
    .withWatermark("timestamp", "2 minutes")
    .groupBy(
        window("timestamp", "5 minutes"),
        "store_id"
    )
    .agg(avg("temperature").alias("avg_temp"))
)
```

---

## 3. Database & Real-Time Ingestion Syntaxes (JDBC & EventHubs)


### A. Parallel Relational DB Ingestion via JDBC

Use parallel JDBC reads when pulling large SQL tables so Spark does not funnel the entire extract through a single executor connection. `partitionColumn`, `lowerBound`, `upperBound`, and `numPartitions` split the numeric key range into 16 concurrent queries across workers. Pick a uniformly distributed, indexed integer column — skewed IDs leave one worker stuck with most of the data, and too many partitions can overload the source DB.

```python
# SQL Server / Oracle / Postgres parallel ingestion
db_password = mssparkutils.credentials.getSecret("MyVault", "DBPassword")

df_jdbc = (
    spark.read.format("jdbc")
    .option("url", "jdbc:sqlserver://sql-prod.database.windows.net:1433;databaseName=SalesDB")
    .option("dbtable", "sales.Orders")
    .option("user", "sqladmin")
    .option("password", db_password)
    # Parallel Read Partitioning Settings
    .option("partitionColumn", "OrderID")
    .option("lowerBound", 1)
    .option("upperBound", 10000000)
    .option("numPartitions", 16)
    .load()
)
```


### B. Real-Time Streaming Ingestion (Kafka / EventHubs)

Use the Event Hubs streaming source when ingesting continuous low-latency telemetry or app events into Fabric instead of polling files. It fetches the connection string securely from Key Vault, encrypts it for the Spark JVM connector, and reads incoming events as a streaming DataFrame. Casting `body` from binary to `string` and stamping `_load_timestamp` prepares the raw payload for downstream JSON parsing and Bronze storage.

```python
eh_connection_string = mssparkutils.credentials.getSecret("MyVault", "EventHubConnectionString")
eh_config = {'eventhubs.connectionString': spark._jvm.org.apache.spark.eventhubs.EventHubsUtils.encrypt(eh_connection_string)}

df_stream = (
    spark.readStream.format("eventhubs").options(**eh_config).load()
    .select(F.col("body").cast("string").alias("payload"), F.current_timestamp().alias("_load_timestamp"))
)
```

---

## 4. Advanced SQL Transformations, CTEs, Windowing & Quarantining


### A. Common Table Expression (CTE) Syntax

Use a CTE to break multi-step aggregations and filters into readable, named building blocks instead of nested subqueries. Here, `MonthlyMetrics` rolls up revenue per store and month first, and the outer query filters for stores exceeding `100000`. CTEs are logical expressions optimized together by Spark, so they improve clarity without materializing an intermediate table.

```sql
WITH MonthlyMetrics AS (
    SELECT 
        store_id,
        DATE_TRUNC('month', transaction_date) AS sales_month,
        SUM(amount) AS monthly_revenue
    FROM dbo.sales_transactions
    GROUP BY store_id, DATE_TRUNC('month', transaction_date)
)
SELECT * FROM MonthlyMetrics WHERE monthly_revenue > 100000;
```


### B. Windowed Deduplication (Selecting latest row per business key)

Use windowed deduplication when ingestion retries, overlapping schedules, or CDC feeds leave duplicate rows for the same business key. `ROW_NUMBER()` partitions by `transaction_id` and orders by `_load_timestamp DESC` so the newest record gets `rn = 1`, which the outer query keeps. Add a deterministic secondary sort column if two rows can share the exact same timestamp.

```sql
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY transaction_id ORDER BY _load_timestamp DESC) AS rn
    FROM dbo.sales_transactions
) WHERE rn = 1;
```


### C. Data Quality Dead-Letter Quarantining (Split Stream in Pure SQL)

Use a dead-letter quarantine table to capture failing records for inspection without halting the pipeline. The `CASE` expression tags each invalid row with an explicit `_quarantine_reason` and timestamp while filtering only rows that fail quality rules (`NULL` keys or non-positive amounts). Pair this with a complementary clean-table filter so valid and invalid rows never mix.

```sql
INSERT INTO quarantine.invalid_sales
SELECT 
    transaction_id, store_id, amount,
    CASE 
        WHEN transaction_id IS NULL THEN 'NULL_TRANSACTION_ID'
        WHEN amount <= 0 THEN 'INVALID_AMOUNT'
        ELSE 'UNKNOWN_FAILURE'
    END AS _quarantine_reason,
    CURRENT_TIMESTAMP() AS _quarantine_timestamp
FROM dbo.sales_transactions
WHERE transaction_id IS NULL OR amount <= 0;
```

---

## 5. Atomic Upserts (`MERGE INTO`) & CDC Reconciliation Syntaxes


### A. Atomic SCD Type 1 Upsert Syntax

Use an SCD Type 1 `MERGE INTO` when you only care about the latest state of each record and do not need historical versions. Delta executes the match, update, and insert as a single ACID commit so readers never see a partially updated table. Deduplicate the source batch on `key1` first, or Delta will fail the `MERGE` when multiple source rows match one target row.

```sql
MERGE INTO dbo.target_table AS target
USING dbo.source_table AS source
ON target.key1 = source.key1
WHEN MATCHED THEN
    UPDATE SET 
        target.col1 = source.col1,
        target.col2 = source.col2,
        target.modified_time = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN
    INSERT (key1, col1, col2, created_time, modified_time)
    VALUES (source.key1, source.col1, source.col2, CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP());
```


### B. Slowly Changing Dimension Type 2 (SCD Type 2) 2-Step Syntax

SCD Type 2 tracks historical changes by keeping old records (marked as expired) and adding new ones (marked as current).

#### Why use two queries (UPDATE/MERGE + INSERT)?
1. A single query cannot UPDATE a matching row AND INSERT a new version of it at the same time
   (since each source row matches only once).
2. To use a single MERGE, the source data must be doubled (using UNION ALL) so it can match twice:
   once to expire, and once to insert a new row.
3. Using two separate steps (UPDATE/MERGE to expire, then INSERT to add) is the standard, cleaner,
   and more readable production pattern.

#### Example Table States: Alice moves from Paris to London

**Source Data (New Update):**
| CustomerID | CustomerName | City |
| :--- | :--- | :--- |
| C1 | Alice | London |

**Target Table BEFORE (Old state is active):**
| CustomerID | CustomerName | City | start_date | end_date | is_current |
| :--- | :--- | :--- | :--- | :--- | :--- |
| C1 | Alice | Paris | 2026-01-01 | NULL | 1 |

**Target Table AFTER (Old row is expired, new row is inserted):**
| CustomerID | CustomerName | City | start_date | end_date | is_current |
| :--- | :--- | :--- | :--- | :--- | :--- |
| C1 | Alice | Paris | 2026-01-01 | 2026-08-24 | 0 |
| C1 | Alice | London | 2026-08-25 | NULL | 1 |

```sql
-- Option 1: Standard UPDATE + INSERT Syntax (T-SQL / Synapse Warehouse)
-- Step 1: Expire matching active records in target where values have changed
UPDATE target
SET 
    target.is_current = 0, 
    target.end_date = CAST(GETDATE() - 1 AS DATE)
FROM dbo.dim_customer AS target
INNER JOIN staging.stg_customer AS source 
    ON target.CustomerID = source.CustomerID
WHERE target.is_current = 1 
  AND (target.CustomerName <> source.CustomerName OR target.City <> source.City);

-- Step 2: Insert new/changed active records of the customers
INSERT INTO dbo.dim_customer (CustomerID, CustomerName, City, start_date, end_date, is_current)
SELECT source.CustomerID, source.CustomerName, source.City, CAST(GETDATE() AS DATE), NULL, 1
FROM staging.stg_customer AS source
WHERE NOT EXISTS (
    SELECT 1 FROM dbo.dim_customer d 
    WHERE d.CustomerID = source.CustomerID AND d.is_current = 1
);
```

```sql
-- Option 2: MERGE + INSERT Syntax (Spark SQL / Delta Lake)
-- Step 1: Expire changed records using a simple MERGE statement (No UNION ALL)
MERGE INTO dbo.dim_customer AS target
USING staging.stg_customer AS source
ON target.CustomerID = source.CustomerID
WHEN MATCHED 
  AND target.is_current = 1 
  AND (target.CustomerName <> source.CustomerName OR target.City <> source.City)
THEN
    UPDATE SET 
        target.is_current = 0, 
        target.end_date = CAST(GETDATE() - 1 AS DATE);

-- Step 2: Insert new active versions of the records
INSERT INTO dbo.dim_customer (CustomerID, CustomerName, City, start_date, end_date, is_current)
SELECT 
    source.CustomerID, 
    source.CustomerName, 
    source.City, 
    CAST(GETDATE() AS DATE), 
    NULL, 
    1
FROM staging.stg_customer AS source
WHERE NOT EXISTS (
    SELECT 1 FROM dbo.dim_customer d 
    WHERE d.CustomerID = source.CustomerID AND d.is_current = 1
);
```


### C. CDC Stream MERGE Reconciliation (Handling DELETE, UPDATE, INSERT)

Use this pattern to replay database change logs (`insert`, `update_postimage`, `delete`) into a synchronized Delta replica. `WHEN MATCHED` deletes or updates existing rows based on `cdc_op`, while `WHEN NOT MATCHED` inserts new records and skips orphan deletes. Always deduplicate the batch to the latest event per key before merging so multiple changes for one key do not fail the job.

```sql
MERGE INTO dbo.target_table AS target
USING dbo.source_table AS source
ON target.key1 = source.key1
WHEN MATCHED AND source.cdc_op IN ('delete', 'DELETE', 'd', '1') THEN
    DELETE
WHEN MATCHED AND source.cdc_op IN ('update_postimage', 'UPDATE', 'u', '4', 'insert', 'INSERT', 'c', '2') THEN
    UPDATE SET target.col1 = source.col1, target.modified_time = CURRENT_TIMESTAMP()
WHEN NOT MATCHED AND source.cdc_op NOT IN ('delete', 'DELETE', 'd', '1') THEN
    INSERT (key1, col1, col2, created_time, modified_time)
    VALUES (source.key1, source.col1, source.col2, CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP());
```


### D. Query Native Delta Change Data Feed (CDF)

Use `table_changes()` when downstream jobs need only rows added, modified, or deleted since their last run instead of rescanning the whole table. Passing a starting commit version (`1`) returns changed rows with metadata columns such as `_change_type` (insert, delete, pre-image, post-image). CDF only records changes made after `'delta.enableChangeDataFeed' = 'true'` is enabled on the table.

```sql
SELECT * FROM table_changes('dbo.target_table', 1);
```

---

## 6. Query Plan Inspection (`EXPLAIN`) & Metadata Commands Syntax


### A. Inspect PySpark Query Execution Plan (DAG)

Use `.explain(True)` before deploying heavy queries to verify Spark is filtering early, pruning partitions, and choosing smart join strategies. It prints the Parsed, Analyzed, Optimized, and Physical plans without triggering execution or reading all rows. Look for `PushedFilters`, `PartitionFilters`, and unexpected `Exchange` shuffles or `SortMergeJoin` steps.

```python
query_df = spark.sql("SELECT col1, SUM(col2) FROM dbo.source_table GROUP BY col1")

# Show physical and logical plan (verifies predicate pushdown & join strategy)
query_df.explain(True)
```


### B. SQL Query Execution Plan Syntax

Use `EXPLAIN EXTENDED` directly in Spark SQL cells when tuning pure SQL transformations without wrapping them in PySpark. It outputs the parsed, analyzed, optimized, and physical execution plans so you can confirm date filters push down to Parquet and grouping runs efficiently. This is a fast sanity check before running expensive scans over large tables.

```sql
EXPLAIN EXTENDED 
SELECT col1, SUM(col2) 
FROM dbo.source_table 
WHERE created_time >= '2026-01-01' 
GROUP BY col1;
```


### C. Metadata Inspection Commands

Use these commands to debug schema mismatches, verify Delta table properties, or check file fragmentation before tuning performance. `DESCRIBE TABLE` and `SHOW COLUMNS` inspect schema, `DESCRIBE EXTENDED` shows storage path and properties, and `DESCRIBE DETAIL` returns a single-row health summary including file count and `sizeInBytes`. Run `DESCRIBE DETAIL` first when a table feels slow — excessive small files usually explain the latency.

```sql
DESCRIBE TABLE dbo.source_table;          -- Column names, data types, nullability
DESCRIBE EXTENDED dbo.source_table;       -- Schema + storage location, provider, properties
DESCRIBE DETAIL dbo.source_table;         -- Single row file count, size in bytes, partition columns
SHOW TABLES IN my_lakehouse;              -- List all active tables in lakehouse
SHOW COLUMNS IN dbo.source_table;         -- Column names list
SHOW PARTITIONS dbo.table_partitioned;    -- Show existing partition keys
```

---

## 7. Time Travel, Versioning & Table Disaster Recovery Syntax


### A. Inspect Table History & Commit Versions

Use `DESCRIBE HISTORY` to see every write committed to a Delta table, who ran it, and which version corresponds to a good or bad load. It reads `_delta_log` and returns timestamps, operation types, and metrics like `numOutputRows`. This is your first stop for incident audits and for finding the exact version number needed for Time Travel or `RESTORE`.

```sql
DESCRIBE HISTORY dbo.sales_transactions;
```


### B. Query Historical Version (Time Travel by Version Number)

Use `VERSION AS OF` when you need to inspect or compare a table at an exact Delta commit number (such as before a bad `MERGE` or overwrite). It reads older Parquet snapshots referenced by the transaction log without copying backup tables. Queries only work while those underlying files have not been removed by `VACUUM`.

```sql
SELECT * FROM dbo.sales_transactions VERSION AS OF 3;
```


### C. Query Historical Version (Time Travel by Timestamp)

Use `TIMESTAMP AS OF` when you know the approximate point in time before an issue happened (or when reproducing a report as of a billing cutoff) rather than the commit number. Delta resolves the latest commit at or before that timestamp and reads the corresponding snapshot. Like version-based Time Travel, it fails if `VACUUM` has already purged those historical files.

```sql
SELECT * FROM dbo.sales_transactions TIMESTAMP AS OF '2026-08-18 00:00:00';
```


### D. Table Disaster Recovery (Instant Rollback to Previous Commit Version)

Use `RESTORE TABLE` to recover immediately from an accidental delete, bad `MERGE`, or corrupted overwrite without restoring cloud backups. It writes a new Delta commit pointing back to the chosen snapshot's file list, so rollback finishes in seconds as a metadata-only operation. Rollback fails if `VACUUM` has already deleted the Parquet files referenced by that older version.

```sql
RESTORE TABLE dbo.sales_transactions TO VERSION AS OF 2;
```

---

## 8. Table Maintenance, Performance Tuning & Vacuuming Syntax


### A. Direct Lake Power BI V-Order Activation

Enable V-Order when writing Delta tables that feed Power BI Direct Lake models or heavy analytical reads. It reorganizes Parquet files with optimized sorting, dictionary encoding, and bit-packing so Direct Lake can page columns into memory faster. Turning it on for the session applies V-Order to subsequent writes and `OPTIMIZE` runs.

```sql
SET spark.sql.parquet.vorder.enabled = true;
```


### B. File Compaction & Liquid Clustering Re-indexing

Run `OPTIMIZE` periodically on tables receiving frequent small inserts, streaming appends, or merges to combat the small-file problem. It coalesces fragmented Parquet files into larger, read-friendly files and incrementally re-indexes Liquid Clustering keys. Pair it with V-Order enabled to maximize downstream Spark SQL and Power BI Direct Lake performance.

```sql
OPTIMIZE dbo.sales_transactions;
```


### C. Legacy Z-Order Compaction Syntax

Use `OPTIMIZE ... ZORDER BY` only on older Delta tables that do not use Liquid Clustering. It co-locates related values of the listed high-selectivity filter columns (`store_id`, `transaction_date`) inside the same Parquet files so Spark can skip irrelevant files during queries. For new tables, prefer `CLUSTER BY` (Liquid Clustering) because it avoids rewriting entire partitions on every re-index.

```sql
OPTIMIZE dbo.sales_transactions ZORDER BY (store_id, transaction_date);
```


### D. Vacuum Storage Cleanup (Deleting unreferenced files older than 7 days)

Use `VACUUM` regularly to delete obsolete Parquet files left behind after updates, deletes, and `OPTIMIZE`, keeping OneLake storage costs down. The default `RETAIN 168 HOURS` (7 days) protects active readers and preserves a week of Time Travel history. Enabling `parallelDelete` distributes file deletions across executors to speed up cleanup on large tables.

```sql
SET spark.databricks.delta.vacuum.parallelDelete.enabled = true;
VACUUM dbo.sales_transactions RETAIN 168 HOURS;
```


### E. Emergency Zero-Retention Vacuum Override Syntax

Use zero-retention `VACUUM` only in emergencies (such as mandatory PII purges or runaway temp storage) when you are certain no readers or writers are touching the table. Disabling `retentionDurationCheck` bypasses Delta's 7-day safety guard and immediately deletes every unreferenced Parquet file. This permanently breaks Time Travel and rollback for prior versions and can cause active queries to fail mid-read.

```sql
SET spark.databricks.delta.retentionDurationCheck.enabled = false;
VACUUM dbo.sales_transactions RETAIN 0 HOURS;
```

---

## 9. Fabric Utilities (`mssparkutils`), Child Notebook Orchestration & Secrets


### A. Environment & Workspace Metadata Retrieval

Use `mssparkutils.metadata` to avoid hardcoding workspace or lakehouse GUIDs so the same notebook promotes cleanly across Dev, Test, and Prod. Calling `getWorkspaceId()` and `getLakehouseId()` returns the IDs of the currently attached Fabric context at runtime, which you can plug directly into dynamic `abfss://` paths.

```python
from notebookutils import mssparkutils

WORKSPACE_ID = mssparkutils.metadata.getWorkspaceId()
LAKEHOUSE_ID = mssparkutils.metadata.getLakehouseId()
```


### B. Secret Retrieval from Azure Key Vault

Use `mssparkutils.credentials.getSecret` to fetch database passwords, API keys, and tokens at runtime instead of hardcoding credentials in notebooks or Git repos. Fabric authenticates against Key Vault using the workspace or user identity and returns the secret directly in memory. Never print the returned value to notebook output, and keep only the vault URL and secret name in config.

```python
db_secret = mssparkutils.credentials.getSecret("https://myvault.vault.azure.net/", "DBPassword")
```


### C. Programmatic Child Notebook Orchestration

Use `mssparkutils.notebook.run` to split complex ETL workflows into reusable, modular child notebooks instead of one monolithic script. It invokes the target notebook with a timeout (`3600` seconds here) and injects a parameter dictionary into the child's parameter cell. When the child completes, the parent captures whatever string or JSON payload was passed to `mssparkutils.notebook.exit()`.

```python
# Syntax: mssparkutils.notebook.run("Notebook_Name", timeout_seconds, {parameters_dict})
child_exit_result = mssparkutils.notebook.run(
    "Child_Bronze_Ingestion", 
    3600, 
    {"SOURCE_SYSTEM": "SAP", "BATCH_ID": "BATCH_101"}
)
print(f"Child Notebook Returned Payload: {child_exit_result}")
```


### D. File System Operations

Use `mssparkutils.fs.ls` to inspect landing folders before processing, and `mssparkutils.fs.fastcp` to archive or move large directories inside OneLake quickly. Unlike standard copies that stream bytes through the Spark driver, `fastcp` executes server-side via OneLake storage APIs for high throughput. This prevents driver bottlenecks and out-of-memory errors on multi-gigabyte raw drops.

```python
files = mssparkutils.fs.ls("Files/raw/")
mssparkutils.fs.fastcp("Files/raw/", "Files/archive/", recurse=True) # High-speed OneLake fast copy
```


### E. Session-Level Spark Hardware Sizing (%%configure magic)

Use `%%configure` when a notebook needs custom driver/executor cores, memory, instance counts, or immutable JVM settings before work starts. It must be placed in the **very first cell** before the Spark session initializes, because Spark ignores or fails on hardware changes via `spark.conf.set()` mid-session. You can also bundle default table properties like V-Order right into the `conf` block.

```python
# Must be declared in the first cell of a notebook before starting the session.
# Modifies immutable JVM-level configurations (cores, memory, instances, custom JARs).
# Note: programmatically changing these settings mid-session via spark.conf.set() will fail.

# %%configure
# {
#   "driverCores": 4,
#   "driverMemory": "28g",
#   "executorCores": 4,
#   "executorMemory": "28g",
#   "conf": {
#     "spark.executor.instances": "8",
#     "spark.sql.parquet.vorder.enabled": "true"
#   }
# }
```


### F. Passing Workspace / Session Variables into Spark SQL Cells

Use Spark session config variables (`vars.*`) when you want dynamic Python values like `BATCH_ID` or run dates injected into `%sql` cells without string-formatting whole queries. Set the variable in PySpark with `spark.conf.set()`, then reference it inside SQL using `${vars.my_batch_id}`. Remember that Spark SQL interpolates the value literally, so quote string literals inside the SQL query when needed.

```sql
-- Set session variable in PySpark: spark.conf.set("vars.my_batch_id", BATCH_ID)
-- Access variable dynamically in SQL cell:
SELECT * FROM dbo.sales_transactions WHERE _batch_id = ${vars.my_batch_id};
```

---

## 10. Data Masking & UDF Syntax (Security vs. Transformation)


### A. Engine-Level Dynamic Data Masking (DDM) Syntax in SQL

Use Dynamic Data Masking to hide sensitive PII/PCI columns (emails, SSNs, card numbers) from non-privileged SQL users without maintaining separate masked table copies. Built-in functions (`email()`, `partial()`, `default()`) obfuscate values at query time while leaving stored data intact. Remember that DDM is a display-layer safeguard — users with `UNMASK` permission or direct OneLake file access can still read raw values.

```sql
-- Masks columns at query execution time
CREATE TABLE dbo.dim_customer_secure (
    customer_id INT,
    customer_name STRING,
    email STRING MASKED WITH (FUNCTION = 'email()'),
    ssn STRING MASKED WITH (FUNCTION = 'partial(2, "XXX-XX-", 4)'),
    credit_card STRING MASKED WITH (FUNCTION = 'default()')
);

-- Alter existing column to apply Dynamic Data Masking
ALTER TABLE dbo.dim_customer_secure 
ALTER COLUMN email ADD MASKED WITH (FUNCTION = 'email()');
```


### B. PySpark User Defined Function (UDF) Transformation Syntax

Use a Python `@udf` only when built-in Spark SQL functions cannot express the custom transformation logic you need (such as bespoke masking or parsing). It wraps a Python function so Spark can apply it row by row across a DataFrame column, returning `None` safely on missing inputs. Because standard Python UDFs serialize data row-by-row between the JVM and Python workers, prefer native Spark SQL expressions whenever possible for much better performance.

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

@udf(returnType=StringType())
def mask_customer_id(val):
    return f"CUST-***{val[-4:]}" if val else None

# Apply custom transformation to a column
df_masked = df.withColumn("masked_id", mask_customer_id(F.col("customer_id")))
```


### C. Dynamic Schema Alignment Across Evolving Source DataFrames

Use `unionByName` when stacking DataFrames from different time periods or sources whose columns have drifted. Unlike positional `union()`, it matches columns by name and `allowMissingColumns=True` fills any absent columns with `NULL` instead of failing or swapping values silently. Inspect the resulting schema afterward to catch typos that create duplicate near-identical columns.

```python
# Merges DataFrames with different columns, filling missing values with NULLs
combined_df = df_jan.unionByName(df_feb, allowMissingColumns=True)
```


### D. SQL Endpoint / Synapse Warehouse Row-Level Security (RLS) (T-SQL)

Use Row-Level Security when multiple regions, teams, or tenants share one warehouse table and each user must only see authorized rows. An inline table-valued predicate function checks `USER_NAME()` against `dbo.UserSecurity` with `SCHEMABINDING`, and `CREATE SECURITY POLICY` binds that filter transparently to `dbo.SalesData`. Because enforcement runs inside the SQL engine, reports and ad-hoc queries cannot accidentally bypass it.

```sql
-- 1. Create a security lookup table in the warehouse
CREATE TABLE dbo.UserSecurity (
    UserEmail VARCHAR(100) NOT NULL,
    AllowedRegion VARCHAR(50) NOT NULL
);

-- 2. Create the security filter function (Inline Table-Valued Function)
-- Must use WITH SCHEMABINDING to prevent modifying referenced tables
CREATE FUNCTION Security.fn_securitypredicate(@Region AS VARCHAR(50))
    RETURNS TABLE
    WITH SCHEMABINDING
AS
    RETURN SELECT 1 AS fn_securitypredicate_result
           FROM dbo.UserSecurity
           WHERE UserEmail = USER_NAME() AND AllowedRegion = @Region;

-- 3. Apply the security policy to bind function to target table
CREATE SECURITY POLICY Security.SalesFilterPolicy
    ADD FILTERS PREDICATE Security.fn_securitypredicate(Region)
    ON dbo.SalesData
    WITH (STATE = ON);
```

---

## 11. Production Notebook Lifecycle & Orchestration Syntaxes


### A. Parameter Extraction & Logger Setup

Use this boilerplate at the top of production notebooks so every run logs consistently and accepts runtime parameters from pipelines or CLI triggers. `sys.argv` reads passed arguments with safe fallback defaults for interactive/manual runs, while `logging` emits timestamped structured messages instead of bare `print()` statements. Generating a default `BATCH_ID` from the current timestamp keeps manual test runs uniquely traceable.

```python
import sys, json, logging
from datetime import datetime

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("ProductionPipeline")

PIPELINE_RUN_ID = sys.argv[1] if len(sys.argv) > 1 else "MANUAL_RUN"
BATCH_ID = sys.argv[2] if len(sys.argv) > 2 else f"BATCH_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
```


### B. Defensive Pre-Execution Guard

Use a pre-execution guard to exit early when an upstream landing folder is empty instead of burning Spark compute or failing downstream writes. Checking `any(f.size > 0 for f in files)` catches both missing files and zero-byte placeholders. Calling `mssparkutils.notebook.exit()` with a JSON `SKIPPED` payload lets Fabric Pipelines or ADF branch gracefully without triggering failure alerts.

```python
RAW_PATH = "Files/raw/sales/"
files = mssparkutils.fs.ls(RAW_PATH)
if not any(f.size > 0 for f in files):
    mssparkutils.notebook.exit(json.dumps({"status": "SKIPPED", "message": "No input files."}))
```


### C. Data Factory Exit Payload

Use `mssparkutils.notebook.exit()` at the end of orchestrated notebooks to pass structured status metadata back to the calling Fabric Pipeline or Azure Data Factory activity. Wrapping `status`, `pipeline_run_id`, `batch_id`, and `completion_time` in JSON lets downstream activities parse the output directly for logging, notifications, or conditional execution. Keep the payload small and string-serialized, since `notebook.exit()` only accepts a string.

```python
mssparkutils.notebook.exit(json.dumps({
    "status": "SUCCESS", 
    "pipeline_run_id": PIPELINE_RUN_ID, 
    "batch_id": BATCH_ID, 
    "completion_time": str(datetime.now())
}))
```

---

## 12. High Concurrency Spark Session Optimization (Preventing Collisions)

When running multiple concurrent notebooks on a shared Spark session (High Concurrency Mode),
session-scoped temporary views share the same JVM
namespace and will overwrite each other. Use the following thread-safe syntax patterns:


### A. Thread-Safe Dynamic Session View Names (Pattern A)

Use Pattern A when intermediate data only needs to live in memory for the current notebook run inside a shared High Concurrency session. Appending an 8-character UUID suffix guarantees concurrent notebooks never overwrite each other's temporary view in the shared Spark JVM namespace.

```python
import uuid

# 1. Generate a thread-safe, short unique identifier
unique_id = str(uuid.uuid4())[:8]
temp_view_name = f"temp_sales_data_{unique_id}"

# 2. Register the temporary view with the unique name
df.createOrReplaceTempView(temp_view_name)

# 3. Query the dynamic view safely
df_transformed = spark.sql(f"SELECT * FROM {temp_view_name} WHERE total_amount > 100")
```


### B. Isolated Physical Staging Tables (Pattern B)

Use Pattern B when concurrent High Concurrency runs need to materialize intermediate Delta tables to OneLake rather than keeping data in memory. Scoping the table name with the active notebook's name isolates writes across parallel jobs, though you should periodically clean up obsolete staging tables if notebook names change per run.

```python
# 1. Programmatically capture your unique notebook run name
notebook_name = mssparkutils.notebook.entryPoint().getName().replace(" ", "_").lower()
target_lakehouse = "lh_sales_bronze"
staging_table = f"stg_sales_{notebook_name}"

# 2. Write DataFrame as an isolated, physical Delta Table in OneLake
df.write \
  .format("delta") \
  .mode("overwrite") \
  .saveAsTable(f"{target_lakehouse}.{staging_table}")
```

</details>

