# 07 — Apache Spark Compute & Performance Tuning

Visual-first guide to Fabric Spark execution, pools, shuffle tuning, small-file compaction, data layout (Liquid Clustering vs Z-Order vs Partitioning), and safe `VACUUM` cleanup.

---

## 1. Driver vs Executors & Catalyst Optimizer

```mermaid
flowchart TD
    CODE["PySpark / SQL Code"] --> CAT["Catalyst Optimizer<br/>(Analyze -> Optimize -> Plan -> Codegen)"]
    CAT --> DRV["Driver Node<br/>(Builds DAG & schedules tasks)"]
    DRV --> E1["Executor 1"]
    DRV --> E2["Executor 2"]
    DRV --> E3["Executor N"]
    E1 --> OL[("OneLake Delta Parquet")]
    E2 --> OL
    E3 --> OL
```

Think of the Driver as the site manager and Executors as the crew doing the actual lifting on OneLake blocks.
Catalyst automatically pushes filters down early and chooses fast joins before any worker moves data.
Never call `.collect()` on big tables — it pulls every worker's rows into Driver RAM and crashes with OOM.

---

## 2. Compute Pools: Starter vs Custom & High Concurrency

```mermaid
flowchart TD
    NB["Notebook / Pipeline"] --> POOL{{"Which Spark Pool?"}}
    POOL -->|"Fast startup (<10s), default libs"| ST["Starter Pool (Pre-warmed)"]
    POOL -->|"Custom VM size / private network"| CU["Custom Pool (Slower start, full control)"]
    ST --> HC["High Concurrency Mode<br/>(Multiple notebooks share 1 Spark session)"]
```

Starter pools feel instant because Fabric keeps warm nodes ready for you; Custom pools trade startup speed for control.
High Concurrency lets multiple notebooks share one Spark session so you stop paying cluster spin-up delays repeatedly.
Use `%%configure` only for hardware sizing (driver/executor cores) and `spark.conf` for runtime behavior flags.

---

## 3. Shuffle Control & Small-File Defense (`optimizeWrite` + `autoCompact`)

```mermaid
flowchart TD
    RAW["Micro-batch / Streaming Writes<br/>(Tiny <10 MB files = Driver bloat)"] --> OW["optimizeWrite (Pre-write)<br/>Bins data to 128–512 MB in RAM"]
    OW --> DISK[("OneLake Delta Table")]
    DISK --> AC["autoCompact (Post-write)<br/>Merges leftovers into ~1 GB files"]
    AC --> OPT["Manual OPTIMIZE + VACUUM<br/>(Cleans obsolete Parquet files)"]
```

Millions of tiny files act like loose receipts stuffed in a shoebox — the Driver runs out of memory just tracking them.
Enable `optimizeWrite` to prevent tiny files up front and `autoCompact` to sweep leftovers automatically after commits.
For DataFrame output sizing: prefer `coalesce(N)` to shrink partitions with zero shuffle, and `repartition(N)` only to increase or balance skew.

---

## 4. Data Layout: Partitioning vs Z-Order vs Liquid Clustering

```mermaid
flowchart TD
    Q(["How big is the table & how do you filter?"])
    Q -->|"Very large (>1 TB) + fixed low-cardinality col"| PART["Partitioning<br/>(Separate folders per value)"]
    Q -->|"Multi-column range filters (legacy)"| ZO["Z-Order<br/>(Co-locates values inside files)"]
    Q -->|"Modern default (changing query patterns)"| LC["Liquid Clustering<br/>(Flexible layout without rewriting folders!)"]
```

Partitioning splits folders by column value — great for huge date ranges, terrible for high-cardinality IDs (creates millions of tiny folders).
Z-Order packs related values close inside Parquet files so queries skip irrelevant blocks fast.
**Liquid Clustering** is the modern default because you can change clustering keys later without rebuilding the entire table.

---

## 5. `VACUUM` Safety & Retention Guardrails

```mermaid
flowchart TD
    OLD["Old Parquet Versions<br/>(Kept for Time Travel)"] --> CHK{{"Age > Retention Period?<br/>(Default: 7 days / 168 hrs)"}}
    CHK -->|"No (still needed)"| KEEP["Keep Files Safe<br/>(Protects active readers & rollback)"]
    CHK -->|"Yes (expired)"| DEL["VACUUM Removes Files<br/>(Saves storage, ends rollback)"]
```

`VACUUM` physically deletes old Parquet files that Delta already marked obsolete — saving OneLake storage.
Never drop the retention window below 7 days on active tables unless you are 100% sure no reader or pipeline is mid-query.
Once `VACUUM` deletes a file, Time Travel back to that version fails permanently.

---

<details>
<summary><b>Syntax Appendix: Execution Plans, Maintenance, Vacuum & Security (from repo2)</b></summary>

# 🔷 Microsoft Fabric Guide 3: Delta Lake Performance, Maintenance & Security
================================================================================

# 🔷 Microsoft Fabric Guide 3: Delta Lake Performance, Maintenance & Security

A production reference for query plan inspection, table metadata auditing, Time Travel, disaster recovery
rollbacks, Direct Lake V-Order compaction, Vacuuming, Dynamic Data Masking (DDM), and Row-Level Security
(RLS).

---
## 1. Execution Plans & Metadata Inspection

### 1.1 Inspect PySpark Query Execution Plan (DAG)
Use `.explain(True)` before deploying heavy queries to verify Spark is filtering early, pruning partitions, and choosing smart join strategies. It prints the Parsed, Analyzed, Optimized, and Physical plans without triggering data execution or spending cluster time reading all rows. Look specifically for `PushedFilters`, `PartitionFilters`, and unexpected `SortMergeJoin` or `Exchange` steps that signal shuffles.

```python
def inspect_execution_plan(spark, table_name):
    query_df = spark.sql(f"SELECT col1, SUM(col2) FROM {table_name} GROUP BY col1")
    # Generates Parsed, Analyzed, Optimized, and Physical Plan
    query_df.explain(True)

print("PySpark explain plan inspection utility defined.")
```

---

### 1.2 Table Metadata Inspection Commands
Use these metadata commands to quickly debug schema mismatches, verify Delta table properties, or check file fragmentation before tuning performance. `DESCRIBE TABLE` and `SHOW COLUMNS` inspect column definitions, `DESCRIBE EXTENDED` reveals storage location and properties, and `DESCRIBE DETAIL` returns a single-row health summary including file count and `sizeInBytes`. Run `DESCRIBE DETAIL` first when a table feels slow — thousands of tiny files usually explain the latency.

```sql
# %sql
"""
DESCRIBE TABLE dbo.sales_transactions;          -- Column names, types, nullability
DESCRIBE EXTENDED dbo.sales_transactions;       -- Storage location, provider, table properties
DESCRIBE DETAIL dbo.sales_transactions;         -- Single-row summary: file count, sizeInBytes, partition columns
SHOW TABLES IN my_lakehouse;                    -- List all active tables
SHOW COLUMNS IN dbo.sales_transactions;         -- List of column names
"""
print("Metadata inspection commands ready.")
```

---

---
## 2. Time Travel, Versioning & Table Disaster Recovery

### 2.1 Audit Commit History
Use `DESCRIBE HISTORY` to see every write committed to a Delta table, who ran it, and which version number corresponds to a good or bad load. It reads directly from `_delta_log` and returns operational metrics such as `numOutputRows` and `operation` (e.g., `WRITE`, `MERGE`, `OPTIMIZE`). This is your first stop for incident audits and for finding the exact version number needed for Time Travel or `RESTORE`.

```sql
# %sql
"""
DESCRIBE HISTORY dbo.sales_transactions;
"""
print("Delta table history inspection command ready.")
```

---

### 2.2 Time Travel Queries
Use Time Travel to query a table as it looked before a bad pipeline run, compare before/after changes, or reproduce an older report or ML dataset without keeping manual table copies. `VERSION AS OF` targets an exact commit number and `TIMESTAMP AS OF` resolves the latest commit at or before that timestamp. Queries only succeed while the historical Parquet files remain unpurged by `VACUUM` (default retention is 7 days).

```sql
# %sql
"""
-- Query by version number:
SELECT * FROM dbo.sales_transactions VERSION AS OF 3;

-- Query by historical timestamp:
SELECT * FROM dbo.sales_transactions TIMESTAMP AS OF '2026-08-18 00:00:00';
"""
print("Time travel query syntax ready.")
```

---

### 2.3 Instant Table Rollback (Disaster Recovery)
Use `RESTORE TABLE` to recover immediately from an accidental delete, bad `MERGE`, or corrupted overwrite without restoring backups from storage. It creates a new Delta commit that points the table back to the chosen historical snapshot's file list, so rollback finishes in seconds as a metadata operation. Rollback fails if `VACUUM` has already deleted the Parquet files required by that older version.

```sql
# %sql
"""
RESTORE TABLE dbo.sales_transactions TO VERSION AS OF 2;
"""
print("RESTORE TABLE disaster recovery syntax ready.")
```

---

---
## 3. Table Maintenance, Compaction & Vacuuming

### 3.1 Direct Lake Power BI V-Order Optimization
Use V-Order and `OPTIMIZE` together to keep Fabric Delta tables fast for Power BI Direct Lake queries and BI scans. V-Order reorganizes Parquet files with optimal sorting, dictionary encoding, and bit-packing so Direct Lake can read columns straight into memory. Running `OPTIMIZE` compacts fragmented small files into optimal sizes and updates Liquid Clustering layout (use `ZORDER BY` only on legacy tables without Liquid Clustering).

```sql
# %sql
"""
-- Enable V-Order for session writes
SET spark.sql.parquet.vorder.enabled = true;

-- Run file compaction and Liquid Clustering re-indexing
OPTIMIZE dbo.sales_transactions;

-- Legacy Z-Order compaction (if not using Liquid Clustering)
-- OPTIMIZE dbo.sales_transactions ZORDER BY (store_id, transaction_date);
"""
print("V-Order optimization and OPTIMIZE command ready.")
```

---

### 3.2 Vacuum Storage Cleanup & Retention Overrides
Use `VACUUM` regularly to delete obsolete Parquet files left behind after updates, deletes, and `OPTIMIZE`, keeping OneLake storage costs under control. The default `RETAIN 168 HOURS` (7 days) protects active readers and preserves a week of Time Travel history, while `parallelDelete` speeds up large cleanups. Avoid `RETAIN 0 HOURS` unless in an emergency with zero concurrent writers, because it permanently breaks Time Travel and can corrupt in-flight queries.

```sql
# %sql
"""
-- Standard production vacuum: 7-day retention (168 hours)
SET spark.databricks.delta.vacuum.parallelDelete.enabled = true;
VACUUM dbo.sales_transactions RETAIN 168 HOURS;

-- Emergency zero-retention override (Warning: disables time travel for purged files)
-- SET spark.databricks.delta.retentionDurationCheck.enabled = false;
-- VACUUM dbo.sales_transactions RETAIN 0 HOURS;
"""
print("Delta Lake VACUUM cleanup syntax ready.")
```

---

---
## 4. Security: Dynamic Data Masking & Row-Level Security

### 4.1 Engine-Level Dynamic Data Masking (DDM) in SQL
Use Dynamic Data Masking to obfuscate sensitive PII/PCI columns (emails, SSNs, card numbers) for unauthorized SQL users without duplicating tables. Built-in masking functions (`email()`, `partial()`, `default()`) transform values on the fly at query execution time while leaving the underlying stored data untouched. Remember that DDM is a presentation-layer safeguard — users with `UNMASK` permission or direct OneLake file access can still read raw values.

```sql
# %sql
"""
CREATE TABLE IF NOT EXISTS dbo.dim_customer_secure (
    customer_id INT,
    customer_name STRING,
    email STRING MASKED WITH (FUNCTION = 'email()'),
    ssn STRING MASKED WITH (FUNCTION = 'partial(2, "XXX-XX-", 4)'),
    credit_card STRING MASKED WITH (FUNCTION = 'default()')
);

ALTER TABLE dbo.dim_customer_secure 
ALTER COLUMN email ADD MASKED WITH (FUNCTION = 'email()');
"""
print("Dynamic Data Masking (DDM) syntax ready.")
```

---

### 4.2 Synapse Warehouse Row-Level Security (RLS) via T-SQL
Use Row-Level Security in Fabric Data Warehouse when multiple regions, teams, or tenants share one table and each user must only see their own rows. An inline table-valued predicate function checks `USER_NAME()` against `dbo.UserSecurity` with `SCHEMABINDING`, and `CREATE SECURITY POLICY` enforces that filter automatically on every query. Because enforcement lives inside the SQL engine, individual reports and ad-hoc queries cannot accidentally bypass the filter.

```python
# T-SQL in Synapse Warehouse:
"""
-- 1. Security Lookup Table
CREATE TABLE dbo.UserSecurity (
    UserEmail VARCHAR(100) NOT NULL,
    AllowedRegion VARCHAR(50) NOT NULL
);

-- 2. Security Predicate Function (Inline Table-Valued Function)
CREATE FUNCTION Security.fn_securitypredicate(@Region AS VARCHAR(50))
    RETURNS TABLE
    WITH SCHEMABINDING
AS
    RETURN SELECT 1 AS fn_securitypredicate_result
           FROM dbo.UserSecurity
           WHERE UserEmail = USER_NAME() AND AllowedRegion = @Region;

-- 3. Bind Security Policy to Target Table
CREATE SECURITY POLICY Security.SalesFilterPolicy
    ADD FILTERS PREDICATE Security.fn_securitypredicate(Region)
    ON dbo.SalesData
    WITH (STATE = ON);
"""
print("Row-Level Security (RLS) policy syntax defined.")
```

---

</details>

