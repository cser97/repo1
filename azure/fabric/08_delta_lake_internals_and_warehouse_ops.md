# 08 — Delta Lake Internals & Warehouse Operations

Visual-first guide to how Delta Lake guarantees ACID reliability (`_delta_log`, checkpoints, deletion vectors, CDF/CDC, Time Travel) and how Fabric Warehouse handles Polaris T-SQL, SCDs, and bulk loads.

---

## 1. Delta Transaction Log (`_delta_log/`) & Deletion Vectors

```mermaid
flowchart TD
    W["Spark / Warehouse Write"] --> JSON["_delta_log/000012.json<br/>(Atomic commit record)"]
    JSON --> CHK["Every 10 commits:<br/>Parquet Checkpoint (fast state read)"]
    W --> DV["Deletion Vectors<br/>(Marks deleted rows without rewriting whole file!)"]
    JSON --> READ["Readers scan latest log + valid Parquet"]
```

Think of `_delta_log/` as a bank ledger — every table change is an atomic JSON entry pointing to which Parquet files are currently live.
Every 10 commits, Delta writes a compact Parquet checkpoint so readers never replay thousands of tiny JSON logs.
**Deletion Vectors** act like sticky notes flagging deleted rows, making `DELETE` and `UPDATE` much faster without rewriting gigabyte files.

---

## 2. Schema Enforcement vs Schema Evolution

```mermaid
flowchart TD
    IN["Incoming DataFrame / Batch"] --> CHK{{"Matches target table schema?"}}
    CHK -->|"Yes"| OK["Append / Merge Succeeds"]
    CHK -->|"No + default (Enforcement)"| FAIL["Write Blocked!<br/>(Stops silent bad data)"]
    CHK -->|"No + mergeSchema = true"| EV["Auto-adds new columns safely"]
```

Schema **Enforcement** is the bouncer at the door — it rejects mismatched columns before corrupted data pollutes Silver or Gold.
Schema **Evolution** (`mergeSchema` per write or `autoMerge` globally) lets trusted upstream tables add new columns smoothly.
Keep evolution deliberate on Gold tables so an unexpected API field never breaks downstream Power BI reports.

---

## 3. Change Data Feed (CDF) & Log-Based CDC

```mermaid
flowchart TD
    SRC["Source OLTP Database<br/>(Debezium reads WAL / Tx log)"] --> CDF["Bronze/Silver Table with CDF<br/>(_change_data/: insert, update, delete)"]
    CDF --> MRG["Atomic Delta MERGE into Gold<br/>(Processes ONLY changed rows!)"]
    MRG --> HIST["DESCRIBE HISTORY<br/>(Audit log of commits, not row diffs)"]
```

**CDC** captures row changes directly from the source database log instead of re-scanning the entire table every night.
**CDF** tracks row-level `insert`, `update_preimage`, `update_postimage`, and `delete` events inside Delta so downstream jobs stay incremental.
Don't confuse CDF with `DESCRIBE HISTORY` — history only shows *who committed what*, not *which rows changed*.

---

## 4. Time Travel & Instant Rollback (`RESTORE`)

```mermaid
flowchart TD
    BAD["Bad ETL Write (v15)"] --> Q["Query Earlier Snapshot<br/>VERSION AS OF 14 / TIMESTAMP AS OF ..."]
    Q --> RES["RESTORE TABLE TO VERSION AS OF 14<br/>(Instant metadata rollback!)"]
```

Because Delta keeps old Parquet files until `VACUUM` removes them, you can query yesterday's table state in one line.
`RESTORE TABLE` fixes a botched load almost instantly by writing a new log commit pointing back to the clean version.
It works only inside your retention window — after `VACUUM`, older snapshots are gone for good.

---

## 5. Fabric Warehouse: Polaris, `COPY INTO`, SCD2 & CTAS

```mermaid
flowchart TD
    STG[/"ADLS / OneLake Parquet or CSV"/] --> CPY["COPY INTO (Bulk T-SQL Load)"]
    CPY --> POL["Polaris Distributed Engine<br/>(Full ACID, NOT ENFORCED keys, 3-part names)"]
    POL --> SCD["SCD Type 2 MERGE / CTAS<br/>(Pre-aggregated workaround for mat. views)"]
    POL --> QI["queryinsights & DMVs<br/>(Diagnose slow SQL & locks)"]
```

Fabric Warehouse runs on the distributed **Polaris** engine and supports fast bulk loads with `COPY INTO` from staging.
Primary/foreign keys are `NOT ENFORCED` (optimizer hints only), so deduplicate explicitly inside your ETL before merging.
Use `queryinsights` views for SQL diagnostics, and use **CTAS** (`CREATE TABLE AS SELECT`) as the fast refresh pattern where native materialized views aren't supported.

---

<details>
<summary><b>Syntax Appendix A: Table DDL, COPY INTO, Auto Loader & Streaming (from repo2)</b></summary>

# Fabric Guide: 01 Fabric Ddl And Ingestion
================================================================================

### 1.1 Create Delta Table with Liquid Clustering & Table Properties
Use this DDL when creating a new Bronze/Silver/Gold Delta table that needs fast filtering without rigid folder partitioning or manual skew management. `CLUSTER BY` dynamically groups data on up to 4 columns as data arrives, while `TBLPROPERTIES` enables row-level Change Data Feed (`CDF`) plus automatic write optimization and small-file compaction. The underscore-prefixed audit columns capture lineage and pipeline run context for debugging and backfills.

```sql
# %sql
# In Microsoft Fabric Lakehouse Spark SQL:
"""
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
"""
print("Delta table DDL with Liquid Clustering defined.")
```

---

### 1.2 Out-of-line Unenforced Primary & Foreign Key Metadata Hints
Microsoft Fabric allows declaring `NOT ENFORCED` constraints. While Spark does not validate them on write, the
**Polaris / Power BI Direct Lake Query Optimizer** uses them to eliminate redundant joins and speed up
aggregations.

```sql
# %sql
"""
-- Out-of-line Unenforced Primary Key
ALTER TABLE dbo.sales_transactions 
ADD CONSTRAINT PK_SalesTransactions PRIMARY KEY (transaction_id) NOT ENFORCED;

-- Out-of-line Unenforced Foreign Key
ALTER TABLE dbo.sales_transactions 
ADD CONSTRAINT FK_Sales_Customer FOREIGN KEY (customer_id) REFERENCES dbo.dim_customer(customer_id) NOT ENFORCED;
"""
print("Unenforced constraints applied for Direct Lake query optimization.")
```

---

### 1.3 Create Warehouse Table with IDENTITY Column and Primary Key (T-SQL)
Use this pattern in Fabric Data Warehouse when building dimension tables that need stable, engine-managed surrogate keys decoupled from source system IDs. `IDENTITY(1,1)` auto-generates unique sequential integers on insert, and the `NOT ENFORCED` primary key gives the query optimizer cardinality metadata without slowing down loads with write-time uniqueness checks.

```python
# Synapse Data Warehouse T-SQL:
"""
CREATE TABLE dbo.dim_customer (
    customer_sk INT IDENTITY(1,1) NOT NULL,
    customer_id VARCHAR(50) NOT NULL,
    customer_name VARCHAR(100),
    email VARCHAR(100),
    is_current BIT
);

ALTER TABLE dbo.dim_customer 
ADD CONSTRAINT PK_DimCustomer PRIMARY KEY (customer_sk) NOT ENFORCED;
"""
print("Warehouse table with IDENTITY surrogate key created.")
```

---

---
## 2. File Ingestion Syntaxes (`COPY INTO` & Auto Loader)

### 2.1 Idempotent Bulk File Ingestion (`COPY INTO`)
Use `COPY INTO` for scheduled bulk loads from OneLake/ADLS where rerunning the job must not insert duplicate rows. Delta tracks every previously ingested file path inside `_delta_log`, so retries only load new arrivals. Setting `mergeSchema` lets the table absorb newly added columns automatically, and `ignoreChanges` skips warnings if source files are overwritten or removed.

```sql
# %sql
"""
COPY INTO dbo.sales_transactions
FROM 'abfss://ws-contoso@onelake.dfs.fabric.microsoft.com/lakehouse.Lakehouse/Files/raw/sales/'
FILEFORMAT = 'PARQUET'
COPY_OPTIONS (
    'mergeSchema' = 'true',
    'ignoreChanges' = 'true'
);
"""
print("COPY INTO command ready.")
```

---

### 2.2 Auto Loader Stream-Batch Ingestion (`cloudFiles`)
Use Auto Loader when landing folders grow large and full directory listings become slow or expensive on scheduled runs. `cloudFiles` tracks discovered files and inferred schema inside `checkpointLocation` and `schemaLocation`, while sending malformed fields to `_rescued_data` instead of failing the batch. Using `trigger(availableNow=True)` drains all pending files incrementally and then shuts down the job like a batch pipeline.

```python
# PySpark Auto Loader Ingestion:
# from pyspark.sql.functions import col, current_timestamp, input_file_name

def run_autoloader_stream(spark, source_path, checkpoint_path, target_table):
    raw_stream = (
        spark.readStream
        .format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.schemaLocation", f"{checkpoint_path}/schema")
        .option("cloudFiles.rescuedDataColumn", "_rescued_data") # Captures corrupted records
        .load(source_path)
        .withColumn("_source_file", input_file_name())
        .withColumn("_load_timestamp", current_timestamp())
    )
    
    query = (
        raw_stream.writeStream
        .format("delta")
        .outputMode("append")
        .option("checkpointLocation", f"{checkpoint_path}/write")
        .trigger(availableNow=True) # Process all pending files as a batch and stop
        .toTable(target_table)
    )
    return query

print("Auto Loader stream-batch pattern defined.")
```

---

### 2.3 Malformed Parsing Reader Modes (`PERMISSIVE` with `_corrupt_record`)
Use `PERMISSIVE` mode when ingesting messy CSV or JSON files so a single malformed row does not crash the entire pipeline. Spark routes any unparseable raw line into the `_corrupt_record` string column while still loading valid rows normally. Inspect and quarantine non-null `_corrupt_record` rows before writing downstream, or that extra column will break strict schema expectations.

```python
def read_with_quarantine_mode(spark, path):
    df_legacy = (
        spark.read.format("csv")
        .option("header", "true")
        .option("mode", "PERMISSIVE")
        .option("columnNameOfCorruptRecord", "_corrupt_record")
        .load(path)
    )
    return df_legacy

print("PERMISSIVE corrupt record reader mode configured.")
```

---

### 2.4 Event Time Windowing & Watermarking (Structured Streaming)
Use event-time watermarking when streaming sensor or app events arrive late or out of order due to network lag. `withWatermark("timestamp", "2 minutes")` tells Spark to hold each 5-minute aggregation window open for 2 extra minutes past the latest seen event time before finalizing the output. Events arriving later than the watermark are dropped, which keeps streaming memory bounded instead of growing forever.

```python
# from pyspark.sql.functions import avg, window

def aggregate_streaming_windows(df_stream):
    df_windowed = (
        df_stream
        .withWatermark("timestamp", "2 minutes")
        .groupBy(
            window("timestamp", "5 minutes"),
            "store_id"
        )
        .agg(avg("temperature").alias("avg_temp"))
    )
    return df_windowed

print("Event-time watermarking logic defined.")
```

---

---
## 3. Database & Real-Time Ingestion (JDBC & EventHubs)

### 3.1 Parallel Relational Database Ingestion via JDBC
Use parallel JDBC reads when pulling large SQL tables so Spark does not funnel the entire extract through a single executor connection. Supplying `partitionColumn`, `lowerBound`, `upperBound`, and `numPartitions` splits the numeric key range into 16 concurrent queries across workers. Pick a uniformly distributed, indexed integer column — skewed IDs still leave one worker stuck with most of the data, and too many partitions can overload the source database.

```python
def read_jdbc_parallel(spark, db_password):
    df_jdbc = (
        spark.read.format("jdbc")
        .option("url", "jdbc:sqlserver://sql-prod.database.windows.net:1433;databaseName=SalesDB")
        .option("dbtable", "sales.Orders")
        .option("user", "sqladmin")
        .option("password", db_password)
        # Parallel Read Partitioning
        .option("partitionColumn", "OrderID")
        .option("lowerBound", 1)
        .option("upperBound", 10000000)
        .option("numPartitions", 16)
        .load()
    )
    return df_jdbc

print("Parallel JDBC ingestion logic defined.")
```

---

</details>


---

<details>
<summary><b>Syntax Appendix B: Transformations, SCD1/SCD2, MERGE, CDC & CDF (from repo2)</b></summary>

# 🔷 Microsoft Fabric Guide 2: Advanced Transformations, SCD & CDC Reconciliation
================================================================================

# 🔷 Microsoft Fabric Guide 2: Advanced Transformations, SCD & CDC Reconciliation

A production reference covering Common Table Expressions (CTEs), windowed deduplication, pure SQL
quarantining, atomic SCD Type 1 upserts, SCD Type 2 two-step tracking, CDC stream reconciliation, and Delta
Change Data Feed (CDF).

---
## 1. Advanced SQL Transformations & Windowing

### 1.1 CTE Aggregations & Metrics Calculation
Use a Common Table Expression (CTE) to break multi-step aggregations and filters into readable, named building blocks instead of nested subqueries. Here, `MonthlyMetrics` rolls up revenue per store and month first, and the outer query filters for stores crossing the `100000` threshold. CTEs are logical expressions optimized together by Spark, so they improve readability without persisting an intermediate table.

```sql
# %sql
"""
WITH MonthlyMetrics AS (
    SELECT 
        store_id,
        DATE_TRUNC('month', transaction_date) AS sales_month,
        SUM(amount) AS monthly_revenue
    FROM dbo.sales_transactions
    GROUP BY store_id, DATE_TRUNC('month', transaction_date)
)
SELECT * FROM MonthlyMetrics WHERE monthly_revenue > 100000;
"""
print("CTE aggregation query defined.")
```

---

### 1.2 Windowed Deduplication (Selecting Latest Record per Entity)
Use windowed deduplication when ingestion retries, overlapping schedules, or CDC feeds leave duplicate rows for the same business key. `ROW_NUMBER()` partitions by `transaction_id` and orders by `_load_timestamp DESC` so the newest record gets `rn = 1`, which the outer query keeps. If two rows can share the exact same timestamp, add a secondary deterministic sort column so the winning row is never arbitrary.

```sql
# %sql
"""
SELECT * FROM (
    SELECT *, 
        ROW_NUMBER() OVER (PARTITION BY transaction_id ORDER BY _load_timestamp DESC) AS rn
    FROM dbo.sales_transactions
) WHERE rn = 1;
"""
print("Windowed deduplication query defined.")
```

---

### 1.3 Data Quality Dead-Letter Quarantining (Pure SQL Split)
Use a dead-letter quarantine table to capture failing records for inspection without halting the rest of the pipeline. The `CASE` expression stamps each bad row with an explicit `_quarantine_reason` and timestamp while filtering only rows that violate business rules (`NULL` keys or non-positive amounts). Pair this with a complementary clean-table filter so valid and invalid rows never silently mix.

```sql
# %sql
"""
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
"""
print("Quarantine dead-letter query defined.")
```

---

---
## 2. Atomic Upserts (`MERGE INTO`) & CDC Reconciliation

### 2.1 Atomic SCD Type 1 Upsert Syntax
Use an SCD Type 1 `MERGE INTO` when you only care about the latest state of each record and do not need historical versions. Delta executes the match, update, and insert as a single ACID transaction so readers never see a half-updated table. Make sure the source batch is deduplicated on `key1` first, because Delta fails the `MERGE` if multiple source rows match the same target row.

```sql
# %sql
"""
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
"""
print("SCD Type 1 MERGE syntax ready.")
```

---

### 2.2 Slowly Changing Dimension Type 2 (SCD Type 2) 2-Step Syntax
SCD Type 2 preserves history by expiring old records and inserting new active records.

**Why a 2-step process (UPDATE/MERGE + INSERT)?**
A single MERGE cannot update a matching row to expire it *and* insert a new row for the same source key in one
pass without artificial `UNION ALL` duplication. The production standard is a clean two-step operation:
1. Expire existing matching active records where values changed (`is_current = 0`, `end_date = CURRENT_DATE - 1`).
2. Insert the new active versions (`is_current = 1`, `start_date = CURRENT_DATE`, `end_date = NULL`).

```sql
# %sql
"""
-- Step 1: Expire changed records in target table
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

-- Step 2: Insert new active versions of updated or new records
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
"""
print("SCD Type 2 two-step pattern defined.")
```

---

### 2.3 CDC Stream MERGE Reconciliation (Handling DELETE, UPDATE, INSERT)
Use this pattern to apply row-level change logs (`insert`, `update_postimage`, `delete`) from a source database into a synchronized Delta replica. `WHEN MATCHED` deletes or updates existing rows based on `cdc_op`, while `WHEN NOT MATCHED` inserts new records and ignores orphan deletes. Always deduplicate the staging batch to the latest event per key before merging so a single key with multiple operations does not fail the job.

```sql
# %sql
"""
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
"""
print("CDC Stream MERGE statement ready.")
```

---

### 2.4 Query Native Delta Change Data Feed (CDF)
Use `table_changes()` when downstream Silver/Gold jobs need only the rows added, modified, or deleted since their last run instead of rescanning the full table. Passing a starting commit version (`1`) returns each changed row alongside metadata columns like `_change_type` (insert, delete, pre-image, post-image). CDF only records history from the moment `'delta.enableChangeDataFeed' = 'true'` is enabled on the table, not retroactively.

```sql
# %sql
"""
SELECT * FROM table_changes('dbo.target_table', 1);
"""
print("Delta Change Data Feed query syntax ready.")
```

---

### 2.5 Dynamic Schema Evolution Across Evolving DataFrames
Use `unionByName` when stacking monthly or source-specific DataFrames whose schemas have drifted over time. Unlike positional `union()`, it aligns columns by name and `allowMissingColumns=True` fills any absent columns with `NULL` instead of failing or swapping values between columns. Always inspect the combined schema afterward to catch unintended typos that create duplicate near-identical columns.

```python
def union_evolving_dataframes(df_jan, df_feb):
    # allowMissingColumns fills unmatched columns with NULLs
    combined_df = df_jan.unionByName(df_feb, allowMissingColumns=True)
    return combined_df

print("Schema alignment via unionByName configured.")
```

---

</details>

