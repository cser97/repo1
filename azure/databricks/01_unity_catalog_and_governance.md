# 01 — Unity Catalog & Data Governance

Visual-first guide to Databricks Unity Catalog: 3-level namespace, managed vs external tables, storage credentials, fine-grained access control, and Delta Sharing. Code syntax lives inline in the collapsible drill-down at the bottom of this file.

---

## 1. 3-Level Namespace & Metastore Isolation

Without a shared governance layer, every Databricks workspace ends up with its own copy of table definitions, siloed permissions, and messy ACL scripts you have to keep in sync by hand. A single **Unity Catalog metastore** puts all your workspaces in the same Azure region under one `catalog.schema.object` address space. The diagram below shows how workspaces connect to it and how data, files, and AI assets live under one roof.

```mermaid
flowchart TD
    MS["Unity Catalog Metastore<br/>(1 per Azure region)"] --> W1["Dev Workspace"]
    MS --> W2["Prod Workspace"]
    MS --> CAT["Catalog (prod / dev / finance)"]
    CAT --> SCH["Schema (bronze / silver / gold)"]
    SCH --> TBL[("Tables & Views")]
    SCH --> VOL[("Volumes (unstructured files)")]
    SCH --> MOD[("Models & Functions")]
```

**Why this matters in production:** Think of the metastore as one building directory shared by multiple offices (`Dev`, `Prod`) — you bind catalogs to the right workspaces instead of rebuilding locks on every floor. The real win is that **Volumes** (PDFs, CSVs, images), **tables**, **UDFs**, and **ML models** all use the exact same permission rules and audit log, though remember the hard boundary: a metastore is tied to **one Azure region**, so multi-region setups need one metastore per region plus replication or Delta Sharing.

---

## 2. Managed vs External Tables

Every table in Unity Catalog looks identical when you run `SELECT *`, so it is easy to forget who actually owns the underlying Parquet files in ADLS Gen2. That ownership choice decides what happens when someone runs `DROP TABLE` and whether Databricks can optimize the files automatically. The flow below splits the two options at creation time.

```mermaid
flowchart TD
    T(["Create Table in Unity Catalog"])
    T -->|"Managed (default)"| M[("UC owns metadata + ADLS files")]
    M -->|"DROP TABLE"| MD["Metadata + Files BOTH deleted"]
    T -->|"External (LOCATION 'abfss://...')"| E[("UC owns metadata only;<br/>ADLS files live outside")]
    E -->|"DROP TABLE"| ED["Metadata removed;<br/>ADLS files KEPT intact"]
```

**Catch:** Default to **Managed** tables for new lakehouse assets because Unity Catalog automatically runs **Predictive Optimization** (`OPTIMIZE`, `VACUUM`, clustering) on them — and if someone accidentally drops a Managed table, UC holds the files briefly for recovery (`UNDROP TABLE`) before purging. Use **External** tables only when legacy pipelines or non-Databricks engines must read or own the raw ADLS folders directly, since dropping the metadata leaves orphaned files sitting in storage forever.

---

## 3. Storage Credentials & External Locations

Hardcoding storage account keys or mounting ADLS containers inside notebooks is a security headache: anyone on the cluster can read every file in the bucket, bypassing table permissions entirely. Unity Catalog replaces raw mounts with a chain of short-lived Entra ID identity checks between your query and ADLS Gen2. The diagram below traces how a query earns temporary access to storage.

```mermaid
flowchart TD
    U(["User / Job runs query"]) --> UC{{"Unity Catalog Permission Check"}}
    UC --> EL["External Location<br/>(abfss://container@account/)"]
    EL --> SC["Storage Credential<br/>(Access Connector Managed Identity)"]
    SC -->|"Short-lived Entra token"| ADLS[("ADLS Gen2 Container")]
```

**Why this matters in production:** Think of the **Storage Credential** as the building keycard (backed by an Azure **Access Connector** Managed Identity) and the **External Location** as the specific hallway door that keycard unlocks. The catch teams miss: if you grant broad `READ FILES` on a top-level External Location to end users, they can sidestep your table-level row filters and read the raw Parquet files directly — keep raw file grants restricted to ingestion service principals and give analysts table access only.

---

## 4. Access Control Hierarchy, Row Filters & Column Masks

When you serve the same Gold table to finance, regional managers, and AI agents, the classic workaround is cloning five filtered views — which immediately drift out of sync. Unity Catalog lets you layer permissions from catalog down to table and attach dynamic SQL rules right on the table itself. Follow the flow below to see every gate a query has to pass before rows come back.

```mermaid
flowchart TD
    GRP(["Entra ID Security Group"]) --> UCG["1. USE CATALOG"]
    UCG --> UCS["2. USE SCHEMA"]
    UCS --> TBLG["3. SELECT / MODIFY on Table"]
    TBLG --> RLS{{"Row Filter Function<br/>(e.g. region = current_user_region())"}}
    TBLG --> CLM{{"Column Mask Function<br/>(e.g. hide SSN / email PII)"}}
    RLS --> RES(["Filtered Result Returned"])
    CLM --> RES
```

**Catch:** Unity Catalog privileges do **not** cascade invisibly — granting `SELECT` on a table throws a permissions error unless the Entra group also has `USE CATALOG` and `USE SCHEMA` above it. The trade-off with **row filters** and **column masks** is that they execute on *every* read, so keep the SQL functions lightweight (avoid expensive correlated subqueries) and always grant access to **Entra ID groups**, never individual user emails.

> **Before / After Example (`SELECT * FROM prod.silver.dim_customer`):**
> - **HR Global (`hr_payroll_team`):** Sees all regions (`US`, `EMEA`) with plaintext `ssn` and `salary`.
> - **US Analyst (`sales_us`):** `EMEA` rows disappear silently, `ssn` shows `XXX-XX-XXXX`, and `salary` shows `[REDACTED]` — zero cloned views needed.

---

## 5. System Tables (Audit, Billing & Lineage)

- **`system.billing.usage`:** Tracks DBUs and cost by cluster/job (`ALL_PURPOSE_COMPUTE` vs cheaper `JOBS_COMPUTE` vs `SQL_SERVERLESS`).
- **`system.access.audit`:** Records who ran what (`getTable`, `dropTable`) and whether Unity Catalog returned `SUCCESS` or `DENIED`.
- **`system.lineage.table_lineage`:** Auto-logs source → target table hops plus the service principal and timestamp.

---

## 6. Lineage & Delta Sharing (Zero-Copy External Sharing)

Before you rename a column or share a Gold table with an external partner, you usually face two painful problems: not knowing which dashboards will break, and having to export brittle SFTP CSV dumps. Unity Catalog captures column-level lineage automatically and uses **Delta Sharing** to hand external tools live read access without copying files. The flow below shows how metadata tracking and zero-copy sharing work together.

```mermaid
flowchart TD
    SRC[("Bronze Table")] -->|"Auto-captured"| LIN["Column-Level Lineage Graph<br/>(Impact & GDPR audit)"]
    LIN --> GOLD[("Gold Delta Table")]
    GOLD -->|"Delta Sharing Protocol<br/>(Open REST + Pre-signed URLs)"| REC1(["External Partner (Power BI / Spark)"])
    GOLD -->|"Databricks-to-Databricks"| REC2(["Another Org / Cloud Region"])
```

**Why this matters in production:** Think of **Delta Sharing** as handing someone a read-only pass that expires quickly instead of emailing them a zip file of your database — you pay for **one** copy of storage, and revocation is instant. The catch is **egress cost and latency**: when an external partner in another cloud or region reads large Parquet files via pre-signed URLs, your cloud provider still bills for cross-region/internet data transfer, and row-level lineage can miss hops if you drop out of Spark SQL into plain Python or external tools.

---

<details>
<summary><b>Syntax Appendix: Unity Catalog, dbutils & Auto Loader Ingestion (from repo2)</b></summary>

# Azure Databricks Playbook: 01 SparkSession, dbutils & Ingestion
================================================================================

A comprehensive, production-grade reference guide for SparkSession driver configuration, 
Databricks Utilities (dbutils.fs, dbutils.widgets, dbutils.secrets, dbutils.notebook), batch 
file ingestion (CSV, JSON, Parquet, Delta Lake), and Auto Loader (cloudFiles) incremental 
streaming pipelines in Azure Databricks.

---

### Section Index & Table of Contents

#### 1. SparkSession & Driver Environment (Section 1)
* **[1.1. SparkSession Runtime & Environment Inspection](#11-sparksession-runtime--environment-inspection)**
* **[1.2. Spark Session Configuration Keys & Tuning](#12-spark-session-configuration-keys--tuning)**

#### 2. Databricks Utilities (dbutils) Reference (Section 2)
* **[2.1. File System Operations (dbutils.fs)](#21-file-system-operations-dbutilsfs)**
* **[2.2. Widgets & Parameter Passing](#22-notebook-widgets--parameter-injection-dbutilswidgets)**
* **[2.3. Secret Scopes & Key Vault](#23-secret-scopes--key-vault-credential-access-dbutilssecrets)**
* **[2.4. Notebook Orchestration](#24-notebook-orchestration--control-flow-dbutilsnotebook)**

#### 3. Data Ingestion & Auto Loader (Section 3)
* **[3.1. CSV Ingestion: inferSchema vs. Explicit StructType](#31-csv-ingestion-inferschema-vs-explicit-structtype)**
* **[3.2. JSON Ingestion: MultiLine vs. Single-Line JSONL](#32-json-ingestion-multiline-arrays-vs-single-line-jsonl)**
* **[3.3. Columnar: Parquet vs. Delta](#33-columnar-storage-parquet-vs-delta-lake-storage-formats)**
* **[3.4. SQL Tables & Temporary View Interoperability](#34-sql-tables--temporary-view-interoperability)**
* **[3.5. Auto Loader Incremental Mechanics (cloudFiles)](#35-auto-loader-cloudfiles-incremental-ingestion-mechanics)**
* **[3.6. Auto Loader Production Implementation (3 Steps)](#36-auto-loader-production-implementation-3-step-pipeline)**
* **[3.7. Ingestion Best Practices & Decision Matrix](#37-ingestion-best-practices--production-decision-matrix)**

---

## 1. SparkSession & Driver Environment (Section 1)

### 1.1. SparkSession Runtime & Environment Inspection

#### Concept & Driver Mechanics
Inside Azure Databricks notebooks and jobs, the `SparkSession` is automatically pre-instantiated 
as the global variable `spark`. The driver process manages the interactive execution context, 
coordinates distributed task scheduling across worker nodes, and tracks cluster-level properties.

#### Production PySpark Syntax
```python
# Inspect Spark application, engine version, and user identity
print("App Name      :", spark.conf.get("spark.app.name"))
print("Spark Version :", spark.version)
print("Runtime       :", spark.conf.get("spark.databricks.clusterUsageTags.sparkVersion", "N/A"))
print("Current User  :", spark.sql("SELECT current_user()").collect()[0][0])
```

#### Production Decision Rules
* **No Manual Builders:** Never execute `SparkSession.builder.getOrCreate()` inside Databricks 
  notebooks; doing so attempts redundant initialization and may desynchronize session state.
* **Cluster Version Tag:** `spark.databricks.clusterUsageTags.sparkVersion` returns the exact 
  Databricks Runtime (DBR) string (e.g., `15.4.x-scala2.12`), which is essential for conditional 
  feature branching in shared utility libraries.

---

### 1.2. Spark Session Configuration Keys & Tuning

#### Concept & Configuration Scopes
Spark configuration settings dictate resource allocation, shuffle partitioning behavior, and 
engine optimizer switches. Databricks allows dynamic runtime modification of SQL configurations 
at the session level using `spark.conf.set(key, value)`.

#### Production PySpark Syntax
```python
# Inspect core session performance parameters
configs = [
    "spark.sql.shuffle.partitions",
    "spark.sql.adaptive.enabled",
    "spark.sql.adaptive.coalescePartitions.enabled",
    "spark.databricks.delta.optimizeWrite.enabled",
    "spark.sql.files.maxPartitionBytes",
]

for key in configs:
    val = spark.conf.get(key, "Not Set")
    print(f"  {key} = {val}")

# Set session-scoped shuffle partitions for small-workload development
spark.conf.set("spark.sql.shuffle.partitions", "8")

# Reset to default cluster configuration (default is 200)
spark.conf.set("spark.sql.shuffle.partitions", "200")
```

#### Key Configuration Reference
| Configuration Property | Default | Production Sizing Recommendation |
| :--- | :--- | :--- |
| `spark.sql.shuffle.partitions` | 200 | Match total available cluster cores for batch pipelines (or rely on AQE). |
| `spark.sql.adaptive.enabled` | true | Always keep enabled to dynamically coalesce shuffle partitions and mitigate skew. |
| `spark.sql.adaptive.coalescePartitions.enabled` | true | Combines small shuffle partitions down to `advisoryPartitionSizeInBytes` (~128 MB). |
| `spark.databricks.delta.optimizeWrite.enabled` | false/true | Enable for high-volume streaming/batch writes to prevent small file generation. |
| `spark.sql.files.maxPartitionBytes` | 134217728 (128 MB) | Adjust to 256 MB or 512 MB when reading massive datasets with few large partitions. |

---

## 2. Databricks Utilities (dbutils) Reference (Section 2)

### 2.1. File System Operations (dbutils.fs)

#### Concept & Storage Abstraction
`dbutils.fs` provides high-level file system manipulation across Databricks File System (DBFS), 
mounted cloud object storage paths (`abfss://`, `s3://`, `gs://`), and Unity Catalog Volumes. 
It abstracts underlying storage APIs into simple file and folder commands.

#### Production PySpark Syntax
```python
# Write string payload directly to file system (scratch directory)
dbutils.fs.put("/tmp/practice/config.json", '{"env": "staging", "retries": 3}', overwrite=True)

# Read preview (first N bytes) without launching Spark executor tasks
content = dbutils.fs.head("/tmp/practice/config.json", 100)
print("File preview:", content)

# Enumerate contents of a storage path
for f in dbutils.fs.ls("/tmp/practice/"):
    print(f"Name: {f.name:20s} | Size: {f.size:8d} bytes | Path: {f.path}")

# Create directories and copy files
dbutils.fs.mkdirs("/tmp/practice/backup/")
dbutils.fs.cp("/tmp/practice/config.json", "/tmp/practice/backup/config_backup.json")

# Recursive deletion of directory
dbutils.fs.rm("/tmp/practice/", recurse=True)
```

#### Production Decision Rules
* **Avoid Driver Local FS:** Commands like `os.remove()` operate only on the driver node's local 
  POSIX filesystem; use `dbutils.fs` to target distributed storage across all nodes.
* **Volume Pathing:** When operating on Unity Catalog Volumes, standard POSIX file paths 
  (`/Volumes/catalog/schema/volume/file.csv`) are accessible directly via Python `open()` as well 
  as `dbutils.fs`.

---

### 2.2. Notebook Widgets & Parameter Injection (dbutils.widgets)

#### Concept & ADF Pipeline Integration
Widgets provide input parameter fields at the top of a notebook. When orchestrating Databricks 
notebooks from Azure Data Factory (ADF), Azure Synapse, or Databricks Workflows, pipeline 
parameters (`baseParameters`) are injected directly into notebook widgets.

#### Production PySpark Syntax
```python
# 1. Initialize widgets with default values
dbutils.widgets.text("run_date", "2026-05-01", "Execution Date (YYYY-MM-DD)")
dbutils.widgets.dropdown("environment", "dev", ["dev", "staging", "prod"], "Target Environment")
dbutils.widgets.text("source_path", "abfss://landing@storage.dfs.core.windows.net/orders/", "Landing Path")

# 2. Extract runtime parameter values
run_date = dbutils.widgets.get("run_date")
env = dbutils.widgets.get("environment")
source_path = dbutils.widgets.get("source_path")

# 3. Build dynamic catalog, table, and storage targets
target_table = f"{env}_catalog.silver.orders"
checkpoint_dir = f"abfss://checkpoints@storage.dfs.core.windows.net/{env}/orders/{run_date}"

print(f"Executing pipeline for: {run_date} in {env}")
print(f"Target Table         : {target_table}")
print(f"Checkpoint Path      : {checkpoint_dir}")

# 4. Clean up widgets after notebook execution completes
dbutils.widgets.removeAll()
```

#### Production Decision Rules
* **Widget Types:** Supported widgets include `text`, `dropdown`, `combobox`, and `multiselect`.
* **ADF Parameter Mapping:** In Azure Data Factory, pass parameter names matching the widget keys 
  under the Notebook activity's `Base Parameters` section.
* **Clean State:** Always call `dbutils.widgets.removeAll()` at the end of parameter extraction 
  in development to avoid retaining stale UI state across test runs.

---

### 2.3. Secret Scopes & Key Vault Credential Access (dbutils.secrets)

#### Concept & Security Architecture
Databricks Secret Scopes provide secure access to credentials, database connection strings, 
API keys, and service principal certificates without hardcoding sensitive strings in code. 
Secret scopes can be Databricks-backed or directly backed by Azure Key Vault (AKV).

#### Production PySpark Syntax
```python
# List available secret scopes (inspect accessible scopes)
scopes = dbutils.secrets.listScopes()
for s in scopes:
    print(f"Configured Scope: {s.name}")

# Retrieve secrets at runtime (automatically redacted in UI and driver logs)
db_password = dbutils.secrets.get(scope="akv-prod-secrets", key="sql-db-password")
api_token = dbutils.secrets.get(scope="akv-prod-secrets", key="external-api-token")

# Use secret securely in JDBC connection configuration
jdbc_url = "jdbc:sqlserver://sql-prod.database.windows.net:1433;database=EnterpriseDB"
connection_properties = {
    "user": "sqladmin",
    "password": db_password,
    "driver": "com.microsoft.sqlserver.jdbc.SQLServerDriver"
}
```

#### Security Guardrails
* **Automatic Redaction:** Databricks automatically masks any retrieved secret printed to stdout 
  as `[REDACTED]` to prevent credential leakage in notebook execution outputs.
* **Never Circumvent Masking:** Never split, base64-encode, or iterate character-by-character over 
  secret values to bypass UI redaction; this constitutes an egregious enterprise security breach.

---

### 2.4. Notebook Orchestration & Control Flow (dbutils.notebook)

#### Concept & Workflow Modularization
`dbutils.notebook` enables parent-child notebook modularization, allowing a master orchestrator 
notebook to invoke sub-tasks with arguments and capture return exit payloads.

#### Production PySpark Syntax
```python
# Parent Notebook: Execute child worker notebook with timeout and arguments
try:
    return_status = dbutils.notebook.run(
        path="./modules/02_silver_transformations",
        timeout_seconds=600,
        arguments={"batch_id": "BATCH_20260515", "env": "prod"}
    )
    print(f"Child notebook executed successfully with response: {return_status}")
except Exception as e:
    print(f"Child notebook execution failed: {str(e)}")
    raise e

# Child Notebook: Terminate execution gracefully with JSON response string
import json
response_payload = json.dumps({"status": "SUCCESS", "rows_processed": 145000})
dbutils.notebook.exit(response_payload)
```

#### Production Decision Rules
* **Modern Migration:** In production DBR 13.3+, prefer **Databricks Workflows** (Multi-Task Jobs) 
  over `dbutils.notebook.run()`. Workflows provide centralized retry policies, modular error handling, 
  and independent compute cluster allocation per task without driver memory bottlenecks.

---

## 3. Data Ingestion & Auto Loader (Section 3)

### 3.1. CSV Ingestion: inferSchema vs. Explicit StructType

#### Mechanics & Architectural Comparison
When reading delimiter-separated files (CSV/TSV), Spark provides two ingestion approaches:
1. **inferSchema=True (Development/Exploratory):** Spark initiates an extra full scan over the 
   dataset to deduce column data types. This doubles execution time and storage I/O.
2. **Explicit StructType (Production):** Eliminates preliminary scans, guarantees strict typing, 
   prevents schema drift, and allows corrupted records to be safely captured.

#### Production PySpark Syntax
```python
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType, DateType

# 1. Define explicit schema contract
orders_schema = StructType([
    StructField("order_id", IntegerType(), False),
    StructField("product", StringType(), True),
    StructField("price", DoubleType(), True),
    StructField("order_date", DateType(), True),
    StructField("region", StringType(), True),
])

# 2. Production batch read with explicit schema
df_orders = (spark.read
    .format("csv")
    .schema(orders_schema)
    .option("header", "true")
    .option("sep", "|")
    .option("dateFormat", "yyyy-MM-dd")
    .option("nullValue", "")
    .load("abfss://landing@storage.dfs.core.windows.net/orders/*.csv"))

df_orders.printSchema()
```

#### Comparison Matrix: Ingestion Modes
| Feature | `inferSchema=True` | Explicit `StructType` |
| :--- | :--- | :--- |
| **I/O Overhead** | High (2 full passes over the files) | Minimal (1 single pass over data) |
| **Type Safety** | Fragile (dates parsed as strings) | Exact deterministic type enforcement |
| **Schema Evolution** | Silent unexpected type changes | Controlled schema contract validation |
| **Production Standard** | Prohibited for datasets >100 MB | **Mandatory enterprise standard** |

---

### 3.2. JSON Ingestion: MultiLine Arrays vs. Single-Line JSONL

#### Mechanics & Scalability
* **Single-Line JSON (NDJSON / JSONL):** Each row represents a complete JSON object on one line. 
  Spark splits these files across multiple worker partitions seamlessly, enabling massive parallelism.
* **Multi-Line JSON (`multiLine=True`):** The entire file or JSON array is formatted across multiple 
  lines. Spark cannot split the file across executors; a single executor core must read the entire 
  file, resulting in an I/O bottleneck.

#### Production PySpark Syntax
```python
# Reading multi-line nested JSON file
df_json_multiline = (spark.read
    .option("multiLine", "true")
    .json("abfss://landing@storage.dfs.core.windows.net/users/users_formatted.json"))

# Reading scalable single-line NDJSON with schema
from pyspark.sql.types import ArrayType

user_schema = StructType([
    StructField("user_id", IntegerType(), False),
    StructField("name", StringType(), True),
    StructField("signup", StringType(), True),
    StructField("balance", DoubleType(), True),
    StructField("tags", ArrayType(StringType()), True)
])

df_json_scalable = (spark.read
    .schema(user_schema)
    .json("abfss://landing@storage.dfs.core.windows.net/users/users_stream/*.json"))
```

---

### 3.3. Columnar Storage: Parquet vs. Delta Lake Storage Formats

#### Mechanics & Architectural Comparison
Both Parquet and Delta Lake utilize columnar storage with file-level metadata statistics (min/max 
values, null counts, dictionary encodings). However, Delta Lake introduces an ACID transaction log 
(`_delta_log/`) on top of Parquet files.

#### Production PySpark Syntax
```python
# Write sample dataset as raw Parquet
(df_orders.write
    .format("parquet")
    .mode("overwrite")
    .save("abfss://silver@storage.dfs.core.windows.net/orders_parquet"))

# Write sample dataset as ACID Delta Lake
(df_orders.write
    .format("delta")
    .mode("overwrite")
    .save("abfss://silver@storage.dfs.core.windows.net/orders_delta"))

# Read Parquet by path
df_parquet = spark.read.parquet("abfss://silver@storage.dfs.core.windows.net/orders_parquet")

# Read Delta Lake by path
df_delta = spark.read.format("delta").load("abfss://silver@storage.dfs.core.windows.net/orders_delta")
```

#### Feature Comparison: Parquet vs. Delta Lake
| Capability | Apache Parquet | Delta Lake |
| :--- | :--- | :--- |
| **Storage Structure** | Standalone `.parquet` columnar files | Parquet data files + `_delta_log/` JSON commits |
| **ACID Transactions** | None (failed writes leave orphan files) | Complete ACID guarantees (Serializable / WriteSerializable) |
| **Time Travel** | Not supported | Full historical versioning (`VERSION AS OF`, `TIMESTAMP AS OF`) |
| **DML Support** | Append or overwrite only (no in-place updates) | Full `MERGE INTO`, `UPDATE`, `DELETE` operations |
| **Compaction & Indexing** | Manual file compaction scripts | Built-in `OPTIMIZE`, `Z-ORDER`, and Liquid Clustering |

---

### 3.4. SQL Tables & Temporary View Interoperability

#### Concept & View Lifecycles
Spark lets you switch seamlessly between PySpark DataFrames and ANSI SQL by registering DataFrames as temporary views—no data is copied or written to storage. `createOrReplaceTempView` is scoped to the current session, while `createGlobalTempView` persists across sessions on the same cluster under the `global_temp` namespace.

#### Production PySpark Syntax
```python
# Register session-scoped temporary view
df_orders.createOrReplaceTempView("tmp_orders")

# Register global cross-session temporary view
df_orders.createGlobalTempView("global_orders")

# Query session temporary view using ANSI SQL
df_high_value = spark.sql("""
    SELECT order_id, product, price, region
    FROM tmp_orders
    WHERE price > 100.00
    ORDER BY price DESC
""")

# Query global temporary view (always resides in `global_temp` database)
df_global_view = spark.sql("SELECT * FROM global_temp.global_orders")

# Query managed Unity Catalog production table
df_catalog_table = spark.table("catalog_prod.silver.orders")
```

#### View Lifecycle Summary
* **`createOrReplaceTempView`:** Bound strictly to the current `SparkSession`. Terminated when the 
  notebook or session disconnects.
* **`createGlobalTempView`:** Shared across all active sessions and notebooks on the same shared cluster. 
  Persists under the system catalog namespace `global_temp`.

---

### 3.5. Auto Loader (cloudFiles) Incremental Ingestion Mechanics

#### Architecture & Operating Principle
Databricks Auto Loader (`cloudFiles`) is an optimized Structured Streaming source designed to ingest 
millions of files incrementally from cloud object storage (ADLS Gen2, AWS S3, GCS) into Delta Lake.

```
+-----------------------------------------------------------------------------------------+
|                              AUTO LOADER ARCHITECTURE                                   |
|                                                                                         |
|  [ Cloud Landing Zone ]          [ Auto Loader Engine ]             [ Bronze Delta ]    |
|  abfss://landing/orders/         spark.readStream.format('cloudFiles')                  |
|  - batch1_001.csv ---------->    - Directory Listing / Event Grid   --> catalog.bronze  |
|  - batch1_002.csv                - Schema Inference & Evolution          .raw_orders    |
|  - batch2_001.csv (NEW)          - RocksDB Checkpoint Tracking                          |
+-----------------------------------------------------------------------------------------+
```

#### Why Auto Loader Supersedes Standard Batch Ingestion
1. **Incremental Processing:** Tracks processed files via an internal RocksDB state checkpoint. 
   Never rescans or reprocesses already ingested files.
2. **Exactly-Once Guarantees:** End-to-end ACID transactions prevent duplicate rows upon restart.
3. **Scalability:** Scales to billions of files without performance degradation using Cloud Notification 
   mode (Azure Event Grid / AWS SQS).
4. **Schema Evolution & Rescued Data:** Automatically detects new columns and routes malformed rows 
   into `_rescued_data`.

---

### 3.6. Auto Loader Production Implementation (3-Step Pipeline)

#### Step 1: Simulate Landing Zone Files
This step creates two small CSV files in a landing directory to simulate an initial daily drop from an upstream system. In production, ADF, an external vendor, or an app writes files to an ADLS Gen2 container instead.
```python
# Simulate incoming daily landing batch in ADLS Gen2
batch1_file1 = """order_id,product,amount,order_date
1,Laptop,1200.00,2026-05-01
2,Mouse,25.99,2026-05-01
3,Keyboard,75.50,2026-05-01"""

batch1_file2 = """order_id,product,amount,order_date
4,Monitor,350.00,2026-05-02
5,Headset,89.99,2026-05-02"""

dbutils.fs.put("/tmp/practice/landing/orders/batch1_file1.csv", batch1_file1, overwrite=True)
dbutils.fs.put("/tmp/practice/landing/orders/batch1_file2.csv", batch1_file2, overwrite=True)
```

#### Step 2: Ingest via Auto Loader with trigger(availableNow=True)
Auto Loader (`cloudFiles`) incrementally discovers and ingests new landing files into a Delta table without you tracking processed filenames manually. `schemaLocation` persists the inferred schema for evolution, `checkpointLocation` tracks processed files in RocksDB for exactly-once guarantees, and `trigger(availableNow=True)` drains all pending files in micro-batches and stops cleanly like a batch job.
```python
# Define Auto Loader stream with schema inference and checkpointing
df_autoloader_stream = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("cloudFiles.inferColumnTypes", "true")
    .option("cloudFiles.schemaLocation", "/tmp/practice/autoloader/schema/orders")
    .load("/tmp/practice/landing/orders/"))

# Write micro-batch to Bronze Delta table
query = (df_autoloader_stream.writeStream
    .format("delta")
    .option("checkpointLocation", "/tmp/practice/autoloader/checkpoint/orders")
    .outputMode("append")
    .trigger(availableNow=True)
    .start("/tmp/practice/bronze/orders"))

query.awaitTermination()
print("Batch 1 successfully ingested into Bronze Delta table.")
```

#### Step 3: Incremental Arrival & Execution
When a new file lands, re-running the exact same Auto Loader query reads only the unseen file (`batch2_file1.csv`) and skips the files already recorded in `checkpointLocation`. Never delete the checkpoint directory in production, or Auto Loader will reprocess the entire landing folder and create duplicate rows.
```python
# Simulate newly arrived files (Batch 2)
batch2_file = """order_id,product,amount,order_date
6,Webcam,65.00,2026-05-03
7,NVMe SSD,110.00,2026-05-03
8,RTX GPU,520.00,2026-05-04"""

dbutils.fs.put("/tmp/practice/landing/orders/batch2_file1.csv", batch2_file, overwrite=True)

# Run the exact same Auto Loader stream again
df_stream_step2 = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("cloudFiles.inferColumnTypes", "true")
    .option("cloudFiles.schemaLocation", "/tmp/practice/autoloader/schema/orders")
    .load("/tmp/practice/landing/orders/"))

query_step2 = (df_stream_step2.writeStream
    .format("delta")
    .option("checkpointLocation", "/tmp/practice/autoloader/checkpoint/orders")
    .outputMode("append")
    .trigger(availableNow=True)
    .start("/tmp/practice/bronze/orders"))

query_step2.awaitTermination()

# Validate that only the 3 new records were appended (total: 8 records)
df_bronze = spark.read.format("delta").load("/tmp/practice/bronze/orders")
print(f"Total Bronze records after incremental batch: {df_bronze.count()}")
```

---

### 3.7. Ingestion Best Practices & Production Decision Matrix

| Workload Characteristic | Recommended Ingestion Strategy | Key Options / Configurations |
| :--- | :--- | :--- |
| **Continuous Streaming (IoT, Logs)** | Auto Loader (`cloudFiles`) | `.trigger(processingTime='10 seconds')` |
| **Scheduled Micro-Batches (Hourly/Daily)** | Auto Loader (`cloudFiles`) | `.trigger(availableNow=True)` |
| **Static One-Off Dumps (< 100 MB)** | Batch `spark.read` with Schema | `.schema(explicit_schema).option("header", "true")` |
| **Transactional DB CDC Logs** | Auto Loader or Lakeflow Pipelines | `cloudFiles.format="json"`, schema evolution enabled |
| **High File Count (> 100K files/day)** | Auto Loader in File Notification Mode | `.option("cloudFiles.useNotifications", "true")` |

#### Critical Ingestion Anti-Patterns
* **Batch Polling Loop:** Writing scheduled cron jobs that call `spark.read.csv()` on landing folders 
  and track processed files in SQL metadata tables. Use Auto Loader instead.
* **InferSchema on Production CSV:** Running `inferSchema=True` on multi-gigabyte production files. 
  Always specify an explicit `StructType`.
* **Missing Checkpoint Path:** Omitting `checkpointLocation` on streaming writes, which leads to 
  unrecoverable state loss upon cluster restart.

</details>

