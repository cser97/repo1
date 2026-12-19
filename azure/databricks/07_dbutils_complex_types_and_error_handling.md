# 07 — `dbutils`, Complex Types & Error Handling

Visual-first guide to Databricks notebook utilities (`dbutils`), view lifetimes, nested JSON/Array/Struct flattening, corrupt-record parsing modes, and dead-letter quarantine tables.

---

## 1. `dbutils` Core Toolkit

```mermaid
flowchart TD
    NB["Databricks Notebook"] --> DB{{"dbutils"}}
    DB --> FS["dbutils.fs (Volumes / ADLS ops)"]
    DB --> WG["dbutils.widgets (Runtime params from ADF/Jobs)"]
    DB --> SC["dbutils.secrets (Key Vault lookup + auto-redaction)"]
    DB --> ORCH["dbutils.notebook.run (Child notebook + exit payload)"]
```

Think of `dbutils` as the Swiss Army knife that bridges Python code to the cloud workspace.
Use `dbutils.widgets` for ADF/Job parameters and `dbutils.secrets` so keys are automatically printed as `[REDACTED]`.
Use **Databricks Workflows** instead of heavy `dbutils.notebook.run` chains when you want built-in retries, DAG views, and alerts.

---

## 2. View Lifetimes: Temp vs Global Temp vs Permanent

```mermaid
flowchart TD
    Q(["Where does the view live?"])
    Q -->|"1 notebook session only"| TV["Temp View<br/>(Gone when cluster restarts)"]
    Q -->|"Shared across notebooks on 1 cluster"| GTV["Global Temp View<br/>(global_temp.view_name)"]
    Q -->|"Saved in Unity Catalog forever"| PV["Permanent UC View<br/>(catalog.schema.view_name)"]
```

Temp views act like scratch paper inside a single notebook; Global Temp views live on a shared cluster whiteboard.
Permanent views are saved in Unity Catalog so BI tools and other teams can query them safely with full governance.
Never build production dashboards on temp views — the moment the cluster terminates, they vanish.

---

## 3. Flattening Nested Data (Struct, Array & JSON)

```mermaid
flowchart TD
    RAW[/"Nested JSON / API Payload"/] --> PRS["from_json(col, schema)<br/>(Turns JSON text into Struct)"]
    PRS --> STR["Struct Fields: col.child<br/>(Dot navigation, 1-to-1)"]
    PRS --> ARR["Array / Map: explode(col)<br/>(Turns 1 row into N rows)"]
    ARR --> FLAT[("Clean Flat Silver Table")]
```

Use dot notation (`customer.city`) for nested **Structs** — row count stays the same.
Use `explode` (or `explode_outer` to keep NULL rows!) for **Arrays** and **Maps** — row count multiplies.
To pack rows back into an array later, use `collect_list` (keeps duplicates) or `collect_set` (unique only).

---

## 4. Parse Modes & Dead-Letter Quarantine Pattern

```mermaid
flowchart TD
    BAD[/"Incoming CSV / JSON with bad rows"/] --> PM{{"Parse Mode"}}
    PM -->|"PERMISSIVE (default)"| COR["Saves bad row to _corrupt_record"]
    PM -->|"DROPMALFORMED"| DRP["Silently deletes bad rows (risky!)"]
    PM -->|"FAILFAST"| FAIL["Aborts entire job immediately"]
    COR --> Q["Quarantine / Dead-Letter Table<br/>(Clean rows -> Silver | Bad -> Review)"]
```

Always prefer **`PERMISSIVE` + `_corrupt_record`** (or Auto Loader's `_rescued_data`) over silently dropping bad records.
Split the stream in one pass: good rows flow into Silver, malformed rows route to a **Quarantine** table for debugging.
Pair with fault-tolerant SQL functions (`try_cast`, `try_divide`) and Delta `CHECK` / `NOT NULL` constraints so bad types don't crash overnight jobs.

---

<details>
<summary><b>Syntax Appendix: Complex Types, Deduplication, SCD1/2 & CDF (from repo2)</b></summary>

# Azure Databricks Playbook: 02 Complex Types, Delta Lake & Views
================================================================================

A comprehensive, production-grade reference guide for semi-structured data manipulation 
(Arrays, Structs, Maps, JSON parsing), ACID Delta Lake transactional operations (Schema 
Evolution, MERGE SCD-1, Time Travel, OPTIMIZE, Change Data Feed), and Unity Catalog object 
governance (Managed vs. External tables, Ephemeral Views, Fine-Grained Permissions).

---

### Section Index & Table of Contents

#### 1. Complex Data Handling & Transformations (Section 5)
* **[5.1. Exploding Arrays: explode vs. explode_outer vs. posexplode](#51-exploding-arrays)**
* **[5.2. Flattening Nested Structs & Dot-Notation Extraction](#52-flattening-structs)**
* **[5.3. Parsing JSON Strings: from_json vs. get_json_object](#53-parsing-json-strings)**
* **[5.4. Key-Value Map Operations: MapType Access & Dynamic Extraction](#54-map-operations)**
* **[5.5. Reverse Aggregation: collect_list vs. collect_set](#55-reverse-aggregation)**
* **[5.6. Complex Type Best Practices & Decision Matrix](#56-complex-type-best-practices)**

#### 2. Delta Lake Transactional Operations (Section 6)
* **[6.1. Delta Write Modes & Atomicity Guarantees](#61-delta-write-modes)**
* **[6.2. Schema Evolution: mergeSchema vs. overwriteSchema](#62-schema-evolution)**
* **[6.3. Delta Lake MERGE / Upsert (SCD Type 1 Pattern)](#63-delta-merge-upsert)**
* **[6.4. Time Travel: Historical Auditing & Rollback Operations](#64-time-travel)**
* **[6.5. Compaction & Layout: OPTIMIZE, Z-ORDER, and VACUUM](#65-compaction-and-layout)**
* **[6.6. Change Data Feed (CDF): Row-Level CDC Streaming Architecture](#66-change-data-feed)**
* **[6.7. Delta Lake Maintenance & Governance Checklist](#67-delta-maintenance-checklist)**

#### 3. Tables, Views & Unity Catalog Governance (Section 7)
* **[7.1. Storage Architecture: Managed vs. External Tables](#71-managed-vs-external-tables)**
* **[7.2. Ephemeral Query References: Temp Views vs. Global Temp Views](#72-temp-views-comparison)**
* **[7.3. Unity Catalog 3-Level Namespace Architecture](#73-unity-catalog-namespace)**
* **[7.4. Fine-Grained Access Control: GRANT, REVOKE & Masking Views](#74-uc-permissions-and-views)**
* **[7.5. Tables & Views Architectural Summary](#75-tables-and-views-summary)**

---

## 1. Complex Data Handling & Transformations (Section 5)

### 5.1. Exploding Arrays: explode vs. explode_outer vs. posexplode

#### Mechanics & Execution Behavior
When working with nested lists (`ArrayType`), exploding unflattens array elements into individual 
rows. In distributed Spark operations, exploding multiplies row counts and triggers partition 
memory expansion.

* **`F.explode(col)`:** Creates a new row for each element in the array. **Drops rows** where the 
  array is null or empty (`[]`).
* **`F.explode_outer(col)`:** Unnests array elements while **preserving parent rows** containing null 
  or empty arrays (substituting `NULL` for the child element).
* **`F.posexplode(col)`:** Produces two columns: the zero-based positional index (`pos`) and the 
  actual array element (`col`), maintaining original array order.

#### Production PySpark Syntax
```python
from pyspark.sql import functions as F

# Sample orders DataFrame with nested item arrays
orders_data = [
    (101, "Alice", ["Laptop", "Mouse", "Keyboard"]),
    (102, "Bob",   ["Monitor", "Webcam"]),
    (103, "Carol", ["Headset"]),
    (104, "Dave",  []),          # empty array
    (105, "Eve",   None),        # null array
]
df_orders = spark.createDataFrame(orders_data, ["order_id", "customer", "items"])

# 1. Standard explode: Drops order 104 and 105
df_exploded = df_orders.select("order_id", "customer", F.explode("items").alias("item"))

# 2. Production explode_outer: Preserves Dave and Eve with item=NULL
df_exploded_outer = df_orders.select("order_id", "customer", F.explode_outer("items").alias("item"))

# 3. posexplode: Captures element position for ordered sequential processing
df_pos = df_orders.select("order_id", F.posexplode("items").alias("item_position", "item"))
```

#### Production Decision Rules
* **Preserving Parent Keys:** In financial transactions and audit logging, always use `explode_outer()`. 
  Using `explode()` silently discards zero-item transaction headers, skewing order counts and totals.

---

### 5.2. Flattening Nested Structs & Dot-Notation Extraction

#### Mechanics & Storage Layout
A `StructType` encapsulates multiple named subfields within a single column object (equivalent to a 
C struct or single JSON dictionary). Unlike arrays, structs do not increase the row count when 
flattened.

#### Production PySpark Syntax
```python
from pyspark.sql import Row

# Nested struct DataFrame definition
user_data = [
    Row(user_id=1, profile=Row(first_name="Alice", last_name="Smith", age=30), city="Seattle"),
    Row(user_id=2, profile=Row(first_name="Bob", last_name="Jones", age=25), city="New York"),
]
df_users = spark.createDataFrame(user_data)

# Method 1: Explicit dot notation extraction with aliasing (production standard)
df_flat = df_users.select(
    F.col("user_id"),
    F.col("profile.first_name").alias("first_name"),
    F.col("profile.last_name").alias("last_name"),
    F.col("profile.age").alias("age"),
    F.col("city")
)

# Method 2: Dynamic expansion of all struct subfields
df_all_flat = df_users.select("user_id", "profile.*", "city")
```

#### Production Decision Rules
* **Avoid Star Expansion in Production ETL:** While `select("profile.*")` is convenient, explicitly 
  aliasing specific subfields prevents downstream schema breakage when upstream source schemas add 
  unexpected subfields.

---

### 5.3. Parsing JSON Strings: from_json vs. get_json_object

#### Mechanics & Performance Comparison
Streaming ingestion engines (Event Hubs, Kafka, IoT) deliver raw events as stringified JSON payloads. 
Spark provides two mechanisms to parse these payloads:
* **`F.from_json(col, schema)`:** Compiles the string into a strongly typed `StructType` in a single 
  vectorized pass. Fast and resource-efficient.
* **`F.get_json_object(col, '$.path')`:** Uses JSONPath expressions to extract individual scalar 
  strings. Each function call re-parses the entire JSON string, causing severe CPU thrashing when 
  extracting multiple fields.

#### Production PySpark Syntax
```python
from pyspark.sql.types import StructType, StructField, StringType, DoubleType, MapType

# Raw JSON message stream
json_payloads = [
    (1, '{"customer_id": "C100", "status": "active", "score": 85.5}'),
    (2, '{"customer_id": "C200", "status": "inactive", "score": 42.0}'),
]
df_raw = spark.createDataFrame(json_payloads, ["id", "raw_payload"])

# Method 1: High-Performance from_json with explicit schema (production standard)
payload_schema = StructType([
    StructField("customer_id", StringType(), False),
    StructField("status", StringType(), True),
    StructField("score", DoubleType(), True),
])

df_parsed = (df_raw
    .withColumn("data", F.from_json("raw_payload", payload_schema))
    .select("id", "data.*"))

# Method 2: Dynamic MapType parsing for arbitrary / polymorphic key-value payloads
df_dynamic = (df_raw
    .withColumn("payload_map", F.from_json("raw_payload", MapType(StringType(), StringType())))
    .select("id", F.col("payload_map")["customer_id"].alias("cust_id")))
```

#### Ingestion Performance Comparison
| Parsing Approach | Single Column Scan | Multiple Columns Extracted | Driver Overhead |
| :--- | :--- | :--- | :--- |
| `from_json` + StructType | 1 full parsing pass | 1 full parsing pass (Vectorized) | Negligible |
| `get_json_object` | 1 parsing pass | N separate parsing passes | High CPU consumption |

---

### 5.4. Key-Value Map Operations: MapType Access & Dynamic Extraction

#### Mechanics & Access Patterns
`MapType(keyType, valueType)` stores an arbitrary number of unordered key-value pairs. Subfields can 
be queried dynamically without modifying the table schema DDL.

#### Production PySpark Syntax
```python
# Sample support tickets with dynamic attributes
ticket_data = [
    (1, {"priority": "P1", "source": "API", "department": "Security"}),
    (2, {"priority": "P3", "source": "Web"}),  # missing department key
]
df_tickets = spark.createDataFrame(ticket_data, ["ticket_id", "metadata"])

# 1. Direct key lookups using bracket syntax (returns NULL if key missing)
df_lookup = df_tickets.select(
    "ticket_id",
    F.col("metadata")["priority"].alias("priority"),
    F.col("metadata")["department"].alias("dept")
)

# 2. Extract complete key and value lists as arrays
df_keys = df_tickets.select(
    "ticket_id",
    F.map_keys("metadata").alias("all_attribute_keys"),
    F.map_values("metadata").alias("all_attribute_values")
)

# 3. Explode map into normalized relational key-value rows
df_normalized = df_tickets.select("ticket_id", F.explode("metadata").alias("metric_key", "metric_value"))
```

---

### 5.5. Reverse Aggregation: collect_list vs. collect_set

#### Mechanics & Execution Behavior
When aggregating normalized rows back into nested structures (e.g., building feature vectors for ML 
or preparing JSON payloads for downstream APIs):
* **`F.collect_list(col)`:** Accumulates all row values into an array, preserving duplicate elements 
  and insertion order.
* **`F.collect_set(col)`:** Accumulates unique row values into an array, automatically eliminating 
  duplicate items (unordered).

#### Production PySpark Syntax
```python
# Re-aggregating customer purchased categories
sales_data = [
    (1, "Electronics"), (1, "Electronics"), (1, "Books"),
    (2, "Apparel"), (2, "Home"), (2, "Home"),
]
df_sales = spark.createDataFrame(sales_data, ["customer_id", "category"])

# Rollup aggregations with deduplication and string concatenation
df_customer_profile = (df_sales
    .groupBy("customer_id")
    .agg(
        F.collect_list("category").alias("all_purchases_raw"),
        F.collect_set("category").alias("unique_categories"),
        F.size(F.collect_set("category")).alias("category_count"),
        F.concat_ws(", ", F.sort_array(F.collect_set("category"))).alias("categories_csv")
    ))
```

#### Production Warning: Driver Memory Overflow
* **Memory Danger:** Never apply `collect_list()` on high-cardinality groups (e.g., grouping billions 
  of clickstream rows by a single date). A single executor JVM row limit or array memory allocation 
  failure will trigger an out-of-memory (`java.lang.OutOfMemoryError`) crash.

---

### 5.6. Complex Type Best Practices & Decision Matrix

| Data Structure | Typical Use Case | Recommended Spark Functions |
| :--- | :--- | :--- |
| **Arrays (`ArrayType`)** | Ordered collections, tags, order items | `explode_outer`, `posexplode`, `size`, `sort_array` |
| **Structs (`StructType`)** | Fixed-schema nested records, addresses | `col('struct.field')`, `select('struct.*')` |
| **JSON Strings** | Kafka/Event Hub payloads, webhooks | `from_json(col, schema)` (avoid `get_json_object`) |
| **Maps (`MapType`)** | Dynamic telemetry attributes, HTTP headers | `col('map')['key']`, `map_keys`, `map_values` |
| **Reverse Rollups** | Entity aggregation, customer 360 profiling | `collect_set` (unique), `collect_list` (all) |

---

## 2. Delta Lake Transactional Operations (Section 6)

### 6.1. Delta Write Modes & Atomicity Guarantees

#### Mechanics & ACID Transaction Log
Delta Lake wraps Parquet data files with an ACID transaction log (`_delta_log/`). Every write creates 
a new commit entry (`000000.json`), guaranteeing that failed writes never corrupt existing tables.

#### Production PySpark Syntax
```python
# Base silver DataFrame
df_transactions = spark.table("staging_orders")

# Mode 1: Overwrite — Atomically replaces table state, preserving transaction history
(df_transactions.write
    .format("delta")
    .mode("overwrite")
    .saveAsTable("catalog_prod.silver.orders"))

# Mode 2: Append — Atomically appends new Parquet files to existing table
(df_transactions.write
    .format("delta")
    .mode("append")
    .saveAsTable("catalog_prod.silver.orders"))
```

#### Write Modes Overview
* **`append`:** Appends new data files. Transaction log records additions.
* **`overwrite`:** Logically deletes existing files and appends new ones in a single atomic commit. 
  Historical versions remain accessible via Time Travel.
* **`ignore`:** Silently ignores the write operation if the table already exists.
* **`errorIfExists` (Default):** Throws `AnalysisException` if target directory or table exists.

---

### 6.2. Schema Evolution: mergeSchema vs. overwriteSchema

#### Mechanics & Schema Drift Controls
By default, Delta Lake enforces strict schema validation (**Schema Enforcement**). If an incoming 
DataFrame introduces an unknown column, Spark aborts the write with an `AnalysisException`.

* **`mergeSchema = true`:** Automatically expands the target Delta schema to accommodate new incoming 
  columns during `append` or `overwrite` operations. Existing historical rows receive `NULL` for new columns.
* **`overwriteSchema = true`:** Completely redefines the table schema during `overwrite` mode, discarding 
  old columns and adopting the incoming schema.

#### Production PySpark Syntax
```python
# DataFrame containing newly introduced 'referral_code' column
df_new_features = spark.createDataFrame([
    (101, "Alice", 120.00, "2026-05-15", "PROMO2026"),
], ["order_id", "customer", "amount", "order_date", "referral_code"])

# Evolve schema safely during daily batch append
(df_new_features.write
    .format("delta")
    .mode("append")
    .option("mergeSchema", "true")
    .saveAsTable("catalog_prod.silver.orders"))

# Overwrite entire schema contract (use with caution!)
(df_new_features.write
    .format("delta")
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable("catalog_prod.silver.orders"))
```

---

### 6.3. Delta Lake MERGE / Upsert (SCD Type 1 Pattern)

#### Mechanics & Concurrency Handling
`MERGE INTO` executes atomic Upsert operations (Slowly Changing Dimension Type 1). It compares an 
incoming source DataFrame against a target Delta table on a primary key, updating matched records 
and inserting unmatched ones.

#### Production PySpark & DeltaTable API
```python
from delta.tables import DeltaTable

# Incoming micro-batch changes (updates and new inserts)
df_incoming_updates = spark.createDataFrame([
    (2, "Bob", 275.00, "2026-05-15", "Active"),     # Existing record: update amount
    (8, "Hank", 550.00, "2026-05-15", "New"),       # New record: insert
], ["order_id", "customer", "amount", "order_date", "status"])

# Target production table reference
target_table = DeltaTable.forName(spark, "catalog_prod.silver.orders")

# Execute atomic MERGE operation
(target_table.alias("target")
    .merge(
        df_incoming_updates.alias("source"),
        "target.order_id = source.order_id"
    )
    .whenMatchedUpdate(set={
        "amount": "source.amount",
        "status": "source.status",
        "order_date": "source.order_date"
    })
    .whenNotMatchedInsertAll()
    .execute())
```

#### Production SQL Alternative
```sql
MERGE INTO catalog_prod.silver.orders AS target
USING staging_incoming_orders AS source
ON target.order_id = source.order_id
WHEN MATCHED AND target.amount != source.amount THEN
  UPDATE SET target.amount = source.amount, target.status = source.status
WHEN NOT MATCHED THEN
  INSERT *;
```

---

### 6.4. Time Travel: Historical Auditing & Rollback Operations

#### Mechanics & Snapshot Isolation
Because Delta Lake retains historical Parquet files and commit logs, you can query older snapshots by version number or timestamp for auditing and reproducing bugs. Inspecting `history()` reveals every commit and its metrics, and `RESTORE TABLE` rolls back a bad write by recording a new commit rather than destroying history.

#### Production PySpark & SQL Syntax
```python
# 1. Query by explicit version number
df_v0 = spark.read.format("delta").option("versionAsOf", 0).table("catalog_prod.silver.orders")

# 2. Query by historical timestamp
df_ts = (spark.read
    .format("delta")
    .option("timestampAsOf", "2026-05-01 00:00:00")
    .table("catalog_prod.silver.orders"))

# 3. Inspect audit trail of all commits and DML operations
df_history = DeltaTable.forName(spark, "catalog_prod.silver.orders").history()
df_history.select("version", "timestamp", "userId", "operation", "operationMetrics").show(5, truncate=False)
```

```sql
-- Restore table instantly in the event of an erroneous batch write or accidental deletion
RESTORE TABLE catalog_prod.silver.orders TO VERSION AS OF 14;
```

---

### 6.5. Compaction & Layout: OPTIMIZE, Z-ORDER, and VACUUM

#### File Compaction & Housekeeping Operations
Frequent micro-batch writes and streaming appends create an abundance of small Parquet files 
(the "small file problem"), degrading query scan latency.

* **`OPTIMIZE`:** Merges small files within each partition into larger target files (~1 GB).
* **`Z-ORDER BY`:** Co-locates related data along specified search columns using multidimensional space-filling curves.
* **`VACUUM`:** Permanently purges historical data files unreferenced by the latest transaction log.

#### Production SQL Maintenance Syntax
```sql
-- 1. Compact small files into ~1 GB chunks
OPTIMIZE catalog_prod.silver.orders;

-- 2. Compact and co-locate data by high-cardinality query filter keys
OPTIMIZE catalog_prod.silver.orders ZORDER BY (customer, order_date);

-- 3. Permanently remove obsolete historical files older than 7 days (default retention)
VACUUM catalog_prod.silver.orders RETAIN 168 HOURS;
```

#### Critical Production Caution: VACUUM Safety Guard
* **Permanent Data Deletion:** Running `VACUUM` with retention shorter than the log retention period 
  permanently destroys historical files, breaking `Time Travel` queries prior to that threshold.
* **Spark Safety Switch:** `spark.databricks.delta.vacuum.parallelDelete.enabled` speeds up file removal 
  on massive object stores.

---

### 6.6. Change Data Feed (CDF): Row-Level CDC Streaming Architecture

#### Mechanics & Architecture
Change Data Feed (CDF) instructs Delta Lake to write additional change log files recording row-level 
DML mutations (`insert`, `update_preimage`, `update_postimage`, `delete`).

#### Production Configuration & Read Syntax
```sql
-- Enable Change Data Feed on target table DDL
CREATE TABLE catalog_prod.silver.customers (
    id BIGINT,
    name STRING,
    status STRING,
    balance DOUBLE
)
USING DELTA
TBLPROPERTIES (delta.enableChangeDataFeed = true);

-- Enable CDF on existing table
ALTER TABLE catalog_prod.silver.customers SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
```

Once CDF is enabled, downstream jobs can read only the rows that changed since a given commit version or timestamp instead of rescanning the full table. Each returned row includes `_change_type` (`insert`, `update_preimage`, `update_postimage`, or `delete`) so you can accurately propagate updates and deletes to Silver/Gold marts.

```python
# Downstream ETL: Read row-level CDC mutations incrementally starting from version 1
df_changes = (spark.read
    .format("delta")
    .option("readChangeFeed", "true")
    .option("startingVersion", 1)
    .table("catalog_prod.silver.customers"))

# Filter specifically for deleted records to propagate deletions to Gold downstream marts
df_deleted = df_changes.filter("_change_type = 'delete'")
```

#### Change Data Feed Output Column Schema
| Metadata Column | Meaning / Change Type Payload |
| :--- | :--- |
| `_change_type` | `insert`, `update_preimage` (before update), `update_postimage` (after update), `delete` |
| `_commit_version` | Delta transaction version number where the modification occurred |
| `_commit_timestamp`| Exact cluster timestamp of the transaction commit |

---

### 6.7. Delta Lake Maintenance & Governance Checklist

* **Compaction Cadence:** Run `OPTIMIZE` on high-churn streaming tables daily or post-ingestion.
* **Liquid Clustering Migration:** On Databricks Runtime 13.3+, prefer `CLUSTER BY` over legacy 
  `OPTIMIZE ... ZORDER BY` for dynamic clustering key evolution.
* **Retention Alignment:** Match table property `delta.logRetentionDuration = 'interval 30 days'` with 
  enterprise regulatory compliance guidelines.

---

## 3. Tables, Views & Unity Catalog Governance (Section 7)

### 7.1. Storage Architecture: Managed vs. External Tables

#### Architectural Comparison & Ownership
Unity Catalog governs table lifecycle, file layout, and metadata registration across all storage 
accounts.

```
+-----------------------------------------------------------------------------------------+
|                           MANAGED VS. EXTERNAL TABLES                                   |
|                                                                                         |
|  [ MANAGED TABLE ]                               [ EXTERNAL TABLE ]                     |
|  - UC manages metadata + files                   - UC manages metadata ONLY             |
|  - Storage: Metastore / Schema Root              - Storage: Explicit abfss:// path      |
|  - DROP TABLE: Deletes metadata + DATA           - DROP TABLE: Deletes metadata ONLY    |
+-----------------------------------------------------------------------------------------+
```

#### Production DDL & PySpark Syntax
```sql
-- 1. Create Managed Table (storage auto-managed in schema root storage)
CREATE TABLE catalog_prod.silver.managed_orders (
    order_id BIGINT,
    customer STRING,
    amount DOUBLE
) USING DELTA;

-- 2. Create External Table (points to explicit storage container location)
CREATE TABLE catalog_prod.silver.external_orders (
    order_id BIGINT,
    customer STRING,
    amount DOUBLE
) USING DELTA
LOCATION 'abfss://orders@datalake.dfs.core.windows.net/external_silver/';

-- 3. Inspect table ownership and physical storage paths
DESCRIBE EXTENDED catalog_prod.silver.managed_orders;
DESCRIBE DETAIL catalog_prod.silver.external_orders;
```

#### Managed vs. External Decision Matrix
| Evaluation Aspect | Managed Table | External Table |
| :--- | :--- | :--- |
| **DROP TABLE Impact** | Metadata AND data files permanently deleted | Metadata deleted; data files remain intact |
| **Storage Location** | System-governed schema/metastore bucket | User-specified cloud object storage path |
| **Performance** | Optimized; supports Predictive Optimization | Standard Delta performance |
| **Recommended Usage** | **Default standard for all internal lakehouse layers** | Multi-engine sharing (e.g. Synapse, Snowflake, Fabric) |

---

### 7.2. Ephemeral Query References: Temp Views vs. Global Temp Views

#### Scope & Lifecycle Comparison
Temporary views give you named SQL handles over a DataFrame without writing data to cloud storage or registering anything in Unity Catalog. Local temp views disappear when the notebook session ends, whereas global temp views stay visible to all notebooks on the same cluster under the `global_temp.` prefix until the cluster restarts.

#### Production PySpark Syntax
```python
# Sample employee DataFrame
df_employees = spark.table("catalog_prod.silver.employees")

# 1. Local Temp View (strictly isolated to current notebook SparkSession)
df_employees.createOrReplaceTempView("tmp_active_employees")

# 2. Global Temp View (accessible across all notebooks on the same cluster)
df_employees.createOrReplaceGlobalTempView("global_active_employees")

# Querying local temp view
df_local = spark.sql("SELECT * FROM tmp_active_employees WHERE salary > 90000")

# Querying global temp view (must prefix with `global_temp.`)
df_global = spark.sql("SELECT * FROM global_temp.global_active_employees WHERE dept = 'Eng'")
```

#### Ephemeral View Characteristics
| View Type | Scope | Namespace Prefix | Termination Event |
| :--- | :--- | :--- | :--- |
| **Local Temp View** | Current SparkSession only | None (`tmp_view`) | Notebook detached or session closed |
| **Global Temp View**| All notebooks on cluster | `global_temp.view_name` | Cluster reboot or termination |
| **Catalog View** | Entire Unity Catalog | `catalog.schema.view_name`| Explicit `DROP VIEW` DDL |

---

### 7.3. Unity Catalog 3-Level Namespace Architecture

#### Hierarchy & Unified Governance
Unity Catalog organizes all data assets into a 3-level namespace: `catalog.schema.table` (or view/volume).

```
[ Metastore (Region Level) ]
       │
       └── [ Catalog (Business Domain / Environment: prod_emea, dev_sales) ]
                 │
                 └── [ Schema / Database (Medallion: bronze, silver, gold) ]
                           │
                           └── [ Table / View / Volume / Model ]
```

#### Production SQL Navigation Syntax
```sql
-- Enumerate catalogs accessible to the active user identity
SHOW CATALOGS;

-- Select default working catalog and schema for shorthand queries
USE CATALOG catalog_prod;
USE SCHEMA silver;

-- Shorthand query resolves directly to catalog_prod.silver.orders
SELECT order_id, customer, amount FROM orders LIMIT 10;
```

---

### 7.4. Fine-Grained Access Control: GRANT, REVOKE & Masking Views

#### Permissions Hierarchy & Dynamic Data Masking
Unity Catalog implements hierarchical access control. Users must possess `USAGE` privileges on 
both the parent Catalog and Schema before any object-level privileges (`SELECT`, `MODIFY`) take effect.

#### Production Governance DDL
```sql
-- 1. Grant traverse access on hierarchy
GRANT USAGE ON CATALOG catalog_prod TO `data_engineers`;
GRANT USAGE ON SCHEMA catalog_prod.silver TO `data_engineers`;

-- 2. Grant table-level access
GRANT SELECT, MODIFY ON TABLE catalog_prod.silver.orders TO `data_engineers`;
GRANT SELECT ON TABLE catalog_prod.gold.revenue TO `executive_analysts`;

-- 3. Dynamic Data Masking View: Redact PII based on user group membership
CREATE OR REPLACE VIEW catalog_prod.silver.secure_customers AS
SELECT
    id,
    name,
    CASE 
        WHEN is_account_group_member('pii_admins') THEN credit_card
        ELSE 'XXXX-XXXX-XXXX-' || RIGHT(credit_card, 4)
    END AS credit_card,
    country
FROM catalog_prod.silver.customers_raw;
```

---

### 7.5. Tables & Views Architectural Summary

* **Standardize 3-Level Naming:** Always use fully qualified identifiers (`catalog.schema.table`) in 
  production scripts and pipelines to avoid namespace ambiguity.
* **Leverage Managed Tables:** Default to managed tables for Bronze, Silver, and Gold delta layers.
* **Dynamic Views for PII:** Never duplicate datasets to implement data masking; use dynamic views with 
  `is_account_group_member()` functions.

</details>

