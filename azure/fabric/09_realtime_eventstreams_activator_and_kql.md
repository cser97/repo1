# 09 — Real-Time Intelligence, Eventstreams & KQL

Visual-first guide to Fabric's streaming stack: Eventstreams low-code routing, windowing functions, Data Activator (Reflex) alerts, and KQL Eventhouse Hot/Cold storage tiering.

---

## 1. Eventstreams: Low-Code Ingress, Processing & Fan-Out

```mermaid
flowchart TD
    SRC["Ingress Sources<br/>(Event Hub / IoT / Kafka / Custom)"] --> PROC["Low-Code Event Processor<br/>(Filter, Select, Aggregate in RAM)"]
    PROC --> HOT["Hot Path: KQL Database<br/>(Sub-second live dashboards)"]
    PROC --> COLD["Cold Path: Lakehouse Delta<br/>(Historical BI & ML)"]
    PROC --> ACT["Alert Path: Data Activator (Reflex)<br/>(Automated rules & triggers)"]
```

Eventstreams let you filter, reshape, and fan out live telemetry in memory without spinning up Spark clusters.
Enable **Enhanced Capabilities** when creating an Eventstream to unlock the visual processor and multi-destination routing.
One live stream can feed KQL (real-time), Lakehouse (history), and Activator (alerts) at the exact same time.

---

## 2. Stream Windowing Functions (Batching Time)

```mermaid
flowchart TD
    EV["Continuous Event Stream"] --> W{{"Which Time Window?"}}
    W -->|"Non-overlapping fixed buckets"| TMB["Tumbling Window<br/>(e.g., 0–5m, 5–10m)"]
    W -->|"Overlapping fixed buckets"| HOP["Hopping Window<br/>(e.g., 5m window, every 1m)"]
    W -->|"Activity bursts + idle gap"| SES["Session Window<br/>(Groups clicks until quiet)"]
```

Infinite streams never end, so you must chop them into time buckets before counting or averaging events.
**Tumbling** gives clean, non-overlapping buckets; **Hopping** gives smooth rolling overlaps; **Session** closes automatically after inactivity.
Checkpoints track the stream's bookmark so a restart resumes cleanly without dropping or duplicating counts.

---

## 3. Data Activator (Reflex) Automated Alerting

```mermaid
flowchart TD
    SIG["Live Stream / Power BI Metric"] --> OBJ["Object (e.g., Temperature Sensor)"]
    OBJ --> PROP["Property (e.g., AvgTemp)"]
    PROP --> TRIG{{"Trigger Rule<br/>(AvgTemp > 80°C for 5 min)"}}
    TRIG --> ACT["Action<br/>(Email / Teams / Power Automate)"]
```

Think of Data Activator as a digital smoke detector watching your live streams or Power BI visuals 24/7.
Define an object, pick the metric to watch, set a threshold rule, and connect it straight to Teams, email, or Power Automate.
It reacts automatically so teams stop staring at dashboards waiting for something to break.

---

## 4. Eventhouse & KQL Database: Hot vs Cold Tiering

```mermaid
flowchart TD
    ING["Live Telemetry Stream"] --> IDX["Auto Inverted Index<br/>(Every column indexed automatically!)"]
    IDX --> HOT["Hot Cache (Fast SSD)<br/>Sub-second recent queries (e.g., 7–30d)"]
    IDX --> COLD["Cold Retention (OneLake)<br/>Cheap long-term Delta history"]
    COLD --> OL["OneLake Availability Toggle<br/>(Zero-copy shortcuts for Spark & BI!)"]
```

**Eventhouse** manages the compute capacity; **KQL Databases** hold the tables inside it.
Unlike SQL or Lakehouse, KQL automatically indexes every column and string on ingest for millisecond log searches.
Keep recent hot data on SSD cache, age old data to OneLake, and toggle **OneLake availability** so Spark and Power BI query live logs with zero copies.

---

## 5. KQL Query Rules & Time-Series Anomaly Detection

```mermaid
flowchart TD
    TBL["Telemetry Table"] --> FLT["where (strictly lowercase ops)<br/>== exact | =~ ignore case | has indexed word"]
    FLT --> MV["Materialized Views<br/>(Pre-aggregated real-time rollups)"]
    FLT --> TS["make-series<br/>(Time-series buckets + anomaly detection)"]
```

KQL operators are strictly lowercase: use `==` for exact case match, `=~` for case-insensitive, and `has` for fast indexed word search.
Use **Materialized Views** for live dashboard aggregations so KQL doesn't re-scan raw logs on every refresh.
Use `make-series` to fill empty time gaps and detect sudden spikes or drops automatically across sensors.

- **Kusto Update Policy (DP-700):** Auto-transform incoming raw Eventhouse/KQL rows into a clean parsed target table immediately on ingestion — zero extra pipeline needed.

---

<details>
<summary><b>Syntax Appendix: Semantic Link, OneLake Shortcuts & Real-Time Patterns (from repo2)</b></summary>

# Microsoft Fabric Playbook: 05 Semantic Link, OneLake Shortcuts & Architecture
================================================================================

A comprehensive, production-grade reference guide for bridging Microsoft Fabric Spark runtimes 
with Power BI Semantic Models, automating Best Practice Analyzers (BPA), warming Direct Lake memory 
caches, executing high-throughput intra-OneLake fast copies, creating multi-cloud shortcuts, and 
navigating enterprise platform decision matrices across Lakehouse, Warehouse, and Dataflows.

---

### Section Index & Table of Contents

#### 1. Semantic Link (`sempy.fabric`) & Governance Automation (Section 1)
* **[1.1. Semantic Model Discovery & Programmatic Table Reading](#11-semantic-model-discovery)**
* **[1.2. Best Practice Analyzer (BPA) Across 60+ Rules](#12-best-practice-analyzer-bpa)**
* **[1.3. Model Memory Analyzer & Storage Sizing](#13-model-memory-analyzer)**
* **[1.4. Direct Lake Memory Cache Warming (sempy-labs)](#14-direct-lake-cache-warming)**
* **[1.5. Dynamic Semantic Model Refresh Orchestration](#15-dynamic-model-refresh)**

#### 2. Advanced `mssparkutils` & High-Throughput File System Ops (Section 2)
* **[2.1. Zero-Copy Intra-OneLake Fast Copy (fastcp)](#21-fastcp-intra-onelake)**
* **[2.2. Dual Key Vault Credential Resolution Patterns](#22-dual-key-vault-resolution)**
* **[2.3. Dynamic ABFSS Cross-Workspace Path Resolution](#23-dynamic-abfss-paths)**

#### 3. OneLake Shortcuts, OneCopy & Database Mirroring (Section 3)
* **[3.1. Internal Shortcuts: Zero-Copy Cross-Workspace Lakehouse Federation](#31-internal-shortcuts)**
* **[3.2. External Multi-Cloud Shortcuts (AWS S3, Google Cloud Storage & ADLS)](#32-external-multicloud-shortcuts)**
* **[3.3. Database Mirroring: Zero-ETL Sync from Cosmos DB, SQL & Snowflake](#33-database-mirroring)**

#### 4. Enterprise Architecture & Engine Decision Matrix (Section 4)
* **[4.1. Lakehouse vs. Data Warehouse: Deep Architectural Nuances](#41-lakehouse-vs-warehouse)**
* **[4.2. Tool Selection: Dataflows vs. Pipelines vs. Spark vs. SJDs](#42-tool-selection-framework)**
* **[4.3. Capacity Units (CU) Sizing, Smoothing & Throttling Defense](#43-capacity-units-sizing)**

---

## 1. Semantic Link (`sempy.fabric`) & Governance Automation (Section 1)

### 1.1. Semantic Model Discovery & Programmatic Table Reading

#### Concept & Operational Value
Semantic Link (`sempy`) is a native Python library pre-installed in Microsoft Fabric Spark runtimes. 
It establishes a bidirectional bridge between PySpark DataFrames and Power BI semantic models, 
allowing data engineers to inspect business logic, read curated measures, and evaluate DAX 
expressions directly inside data engineering notebooks without export pipelines.

```
+-----------------------------------------------------------------------------------------+
|                        SEMANTIC LINK BIDIRECTIONAL ARCHITECTURE                         |
|                                                                                         |
|  [ OneLake Delta Tables ] ──► [ Direct Lake Semantic Model ]                            |
|                                         │                                               |
|                    ┌────────────────────┴────────────────────┐                          |
|                    ▼                                         ▼                          |
|         [ Power BI Reports / DAX ]                [ sempy.fabric in Spark ]             |
|         (Interactive Visual Queries)              (Programmatic Inspection & BPA)       |
+-----------------------------------------------------------------------------------------+
```

#### Production Python Syntax
```python
# Install latest Semantic Link and community automation extensions
# %pip install -U semantic-link semantic-link-labs

import sempy.fabric as fabric

# 1. Enumerate all semantic models across a specific target workspace
workspace_id = fabric.get_workspace_id("PSDIGRMProdWS01")
models_df = fabric.list_datasets(workspace=workspace_id)
display(models_df[["Dataset Name", "Configured By", "Endorsement"]])

# 2. Inspect table schemas and relationships declared inside the semantic model
tables_df = fabric.list_tables(dataset="Enterprise_Sales_Model", workspace=workspace_id)
display(tables_df)

# 3. Read curated semantic model tables directly into a PySpark DataFrame with DAX measures
sales_df = fabric.read_table(
    dataset="Enterprise_Sales_Model",
    table="Fct_Sales_Orders",
    workspace=workspace_id
)
sales_df.printSchema()
```

---

### 1.2. Best Practice Analyzer (BPA) Across 60+ Rules

#### Concept & Architecture
The Best Practice Analyzer evaluates semantic models against 60+ rules established by the 
Microsoft Power BI CAT team and the Fabric Community. It detects suboptimal DAX logic, performance 
bottlenecks, circular dependencies, unformatted measures, and excessive cardinality.

#### Production Python Syntax
```python
# Execute comprehensive BPA evaluation over enterprise semantic model
bpa_results = fabric.run_model_bpa(
    dataset="Enterprise_Sales_Model",
    workspace="PSDIGRMProdWS01"
)

# Filter for High Severity and Critical Errors requiring pipeline failure
critical_violations = bpa_results[bpa_results["Severity"].isin(["Error", "Warning"])]
display(critical_violations[["RuleName", "Category", "Severity", "ObjectName", "Description"]])

# Production CI/CD Gate: Fail execution if high-severity DAX errors exist
if len(bpa_results[bpa_results["Severity"] == "Error"]) > 0:
    raise ValueError(f"Semantic Model failed BPA CI/CD gate with {len(critical_violations)} errors!")
```

#### Common High-Impact BPA Rules & Remediation

| Category | Severity | Rule Description | Production Remediation |
| :--- | :--- | :--- | :--- |
| **Performance** | ❌ Error | Unqualified column references | Prefix columns with table name: `'Table'[Col]`. |
| **Performance** | ⚠️ Warning | Division without divide-by-zero guard | Replace `a / b` with `DIVIDE(a, b)`. |
| **Performance** | ⚠️ Warning | Inefficient virtual relationship | Replace `INTERSECT()` with `TREATAS()`. |
| **Maintenance** | ℹ️ Info | Unused hidden columns consuming RAM | Drop or exclude columns from semantic model. |

---

### 1.3. Model Memory Analyzer & Storage Sizing

#### Concept & Memory Optimization
Power BI VertiPaq and Direct Lake engines store data in memory. High-cardinality columns (GUIDs, 
unrounded timestamps, raw URLs) consume massive memory budgets. The Model Memory Analyzer exposes 
exact byte counts per column, hierarchy, and partition to guide dimensional optimization.

#### Production Python Syntax
```python
# Analyze memory distribution across tables, columns, and dictionary encoding
memory_stats = fabric.model_memory_analyzer(
    dataset="Enterprise_Sales_Model",
    workspace="PSDIGRMProdWS01"
)

# Isolate top 10 memory-consuming columns across the entire semantic model
top_columns = (
    memory_stats["Columns"]
    .sort_values(by="Total Size (MB)", ascending=False)
    .head(10)
)
display(top_columns[["Table", "Column", "Cardinality", "Total Size (MB)", "Dictionary Size (KB)"]])
```

---

### 1.4. Direct Lake Memory Cache Warming (sempy-labs)

#### Concept & Cold-Start Latency Prevention
In Direct Lake mode, Power BI reads Delta Lake Parquet files directly from OneLake without importing. 
However, the very first user query on an un-cached column triggers a disk-to-memory paging load, 
causing a perceptible cold-start query delay (2 to 8 seconds). 

Cache warming actively pages critical columns into VertiPaq memory immediately after ETL 
completion, guaranteeing sub-second response times for executive dashboards.

#### Production Python Syntax
```python
from sempy_labs.directlake import warm_direct_lake_cache_isresident

dataset_id = fabric.resolve_dataset_id("Enterprise_Sales_Model", workspace="PSDIGRMProdWS01")
workspace_id = fabric.resolve_workspace_id("PSDIGRMProdWS01")

try:
    # Pre-warm resident column cache in VertiPaq memory immediately following Lakehouse ingestion
    warm_direct_lake_cache_isresident(
        dataset=dataset_id,
        workspace=workspace_id
    )
    print("Direct Lake resident memory cache successfully warmed.")
except ValueError as e:
    if "no columns are in Direct Lake" in str(e).lower():
        print("Model is in Import or DirectQuery mode; Direct Lake warming bypassed.")
    else:
        raise e
```

---

### 1.5. Dynamic Semantic Model Refresh Orchestration

#### Concept & Code-Driven Refreshes
Rather than scheduling fixed-time cron refreshes in the Power BI portal (which risk running before 
upstream Lakehouse Delta pipelines finish), Semantic Link allows data engineers to dynamically 
trigger semantic model refresh from within the concluding cell of their ingestion notebook.

#### Production Python Syntax
```python
import sempy_labs as labs

# Trigger transactional semantic model refresh upon successful ETL completion
labs.refresh_semantic_model(
    dataset="Enterprise_Sales_Model",
    workspace="PSDIGRMProdWS01",
    refresh_type="full"   # "full", "automatic", "dataOnly", or "calculate"
)
print("Triggered programmatic semantic model refresh with active execution polling.")
```

---

## 2. Advanced `mssparkutils` & High-Throughput File System Ops (Section 2)

### 2.1. Zero-Copy Intra-OneLake Fast Copy (fastcp)

#### Concept & Driver Bypass
Standard file copying (`mssparkutils.fs.cp` or Python `shutil`) streams bytes sequentially through the 
Spark driver process, causing high network serialization overhead and potential driver OOM errors on 
multi-gigabyte directories. 

`mssparkutils.fs.fastcp` delegates execution directly to Azure OneLake storage APIs, executing fast 
directory transfers and recursive copies at server-side storage speeds.

#### Production PySpark Syntax
```python
from notebookutils import mssparkutils

# Fast copy raw ingested directory directly into bronze storage without driver serialization
source_dir = "Files/landing/iot_telemetry_stream"
target_dir = "Files/bronze/iot_telemetry_historical"

mssparkutils.fs.fastcp(
    source_dir,
    target_dir,
    recurse=True
)
print(f"Fast copy completed from {source_dir} to {target_dir}.")
```

---

### 2.2. Dual Key Vault Credential Resolution Patterns

#### Architecture: URL vs. Linked Service
Microsoft Fabric supports two distinct patterns for resolving secrets via `mssparkutils.credentials`:
* **Pattern 1 (Direct Key Vault HTTPS URL)**: Directly queries Azure Key Vault via Managed Identity. 
  Recommended for dynamic environments where linked services are not pre-registered.
* **Pattern 2 (Fabric Linked Service Name)**: References an existing workspace Linked Service connection. 
  Recommended for secure corporate environments where direct vault URLs are restricted by firewall.

#### Production PySpark Syntax
```python
# Pattern 1: Direct Azure Key Vault HTTPS URL
db_password_direct = mssparkutils.credentials.getSecret(
    "https://corp-prod-kv.vault.azure.net/",
    "DatabasePassword"
)

# Pattern 2: Fabric Workspace Linked Service Connection Name
db_password_linked = mssparkutils.credentials.getSecret(
    "AzureKeyVault_Prod_LinkedService",
    "DatabasePassword"
)

# Pass safely into JDBC connector properties
jdbc_url = f"jdbc:sqlserver://corp-sql.database.windows.net:1433;database=SalesDW"
connection_props = {
    "user": "sql_admin",
    "password": db_password_direct,
    "driver": "com.microsoft.sqlserver.jdbc.SQLServerDriver"
}
```

---

### 2.3. Dynamic ABFSS Cross-Workspace Path Resolution

#### Architecture & Multi-Lakehouse Federation
Use a fully qualified `abfss://` path when a notebook needs to read a Delta table sitting in another workspace or lakehouse without copying it into local storage. Combining the target Workspace GUID and Lakehouse GUID builds a direct OneLake URI that `spark.read.format("delta").load()` reads in place, provided the caller has read permission on the remote asset.

#### Production PySpark Syntax
```python
# Construct fully qualified ABFSS path targeting cross-workspace gold dimension table
target_workspace_id = "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
target_lakehouse_id = "f6e5d4c3-b2a1-0f9e-8d7c-6b5a4f3e2d1c"

abfss_path = (
    f"abfss://{target_workspace_id}@onelake.dfs.fabric.microsoft.com/"
    f"{target_lakehouse_id}/Tables/dim_customer"
)

# Query remote Delta table directly without duplicating data
cross_ws_customer_df = spark.read.format("delta").load(abfss_path)
print("Cross-workspace schema verified successfully.")
```

---

## 3. OneLake Shortcuts, OneCopy & Database Mirroring (Section 3)

### 3.1. Internal Shortcuts: Zero-Copy Cross-Workspace Lakehouse Federation

#### Architectural Mechanics
OneLake Shortcuts are embedded pointers that virtualize target folders or Delta tables into another 
Lakehouse without duplicating data. Changes written to the primary table are instantly visible in the 
shortcut lakehouse without copy latency or dual-storage costs.

```
+-----------------------------------------------------------------------------------------+
|                         ONELAKE SHORTCUT VIRTUALIZATION                                 |
|                                                                                         |
|  [ Finance Workspace Lakehouse ]                                                        |
|  abfss://finance@onelake/.../Tables/fct_general_ledger ◄──┐ (Single Physical Copy)      |
|                                                           │                             |
|  [ Sales Workspace Lakehouse ]                            │                             |
|  Tables/shortcut_general_ledger ──────────────────────────┘ (Zero-Copy Virtual Pointer) |
+-----------------------------------------------------------------------------------------+
```

---

### 3.2. External Multi-Cloud Shortcuts (AWS S3, Google Cloud Storage & ADLS)

#### Concept & Multi-Cloud Lakehouse
OneLake eliminates the need for expensive cross-cloud extraction pipelines. External shortcuts 
map Amazon S3 buckets (`s3://`) or Google Cloud Storage buckets (`gs://`) directly into OneLake. 
Fabric Spark and SQL engines query external clouds using native Delta and Parquet protocols.

| Cloud Target | Connection Protocol | Authentication Mechanism |
| :--- | :--- | :--- |
| **Azure Data Lake Gen2** | `abfss://` | Organizational Account, Service Principal, SAS Token |
| **Amazon AWS S3** | `s3://` | AWS IAM Role with External ID, Access/Secret Key |
| **Google Cloud Storage** | `gs://` | Google Cloud Service Account Key (JSON) |

---

### 3.3. Database Mirroring: Zero-ETL Sync from Cosmos DB, SQL & Snowflake

#### Concept & Continuous CDC Synchronization
Mirroring continuously replicates operational transactional databases into OneLake in Delta format:
* **Zero-ETL**: Microsoft handles change capture, compression, and conversion to Delta Lake.
* **Auto-Reconciliation**: Operational inserts, updates, and deletes are reflected in seconds.
* **Direct Lake Readability**: Mirrored tables can be directly wired to Power BI Direct Lake reports.

---

## 4. Enterprise Architecture & Engine Decision Matrix (Section 4)

### 4.1. Lakehouse vs. Data Warehouse: Deep Architectural Nuances

| Architectural Dimension | Microsoft Fabric Lakehouse | Microsoft Fabric Data Warehouse |
| :--- | :--- | :--- |
| **Primary Compute Engine** | Apache Spark (Distributed JVM / Photon) | Synapse Distributed SQL Engine (T-SQL) |
| **Data Format** | Delta Lake (Parquet + `_delta_log`) | Delta Lake (native OneLake storage) |
| **Developer Personas** | Data Engineers, ML Engineers (Python/R) | SQL Developers, BI Analysts (T-SQL) |
| **Schema Paradigm** | Schema-on-Read / Schema Evolution | Schema-on-Write (Strict DDL & Constraints) |
| **Multi-Table ACID** | Single-table ACID per Delta transaction | Multi-table ACID transactions (`BEGIN TRAN`) |
| **Direct Lake Support** | Native (Direct Lake on Gold Delta tables) | Native (Exposes SQL tables as Direct Lake) |

---

### 4.2. Tool Selection: Dataflows vs. Pipelines vs. Spark vs. SJDs

#### Production Selection Framework
1. **Use Dataflow Gen2 When**:
   * Transforming data via visual low-code Power Query M interface.
   * Connecting to 100+ business SaaS connectors with citizen data analysts.
   * Staging intermediate data into Lakehouse with automated schema drift.
2. **Use Fabric Data Pipelines When**:
   * Orchestrating control-flow logic (Foreach loops, Webhook calls, If-Condition).
   * High-throughput raw file movement via Copy Activity (Binary/CSV to OneLake).
   * Scheduling and triggering notebooks with parameter injection.
3. **Use Fabric Spark Notebooks When**:
   * Writing complex business logic in PySpark, SQL, and Delta Lake.
   * Executing machine learning, embeddings, or Semantic Link governance (`sempy`).
   * Developing interactively with cell-by-cell inspection and data visualization.
4. **Use Spark Job Definitions (SJD) When**:
   * Deploying headless, compiled, production batch jobs (Scala/JAR or Python scripts).
   * Strict CI/CD requirements where interactive notebook UI overhead is prohibited.

---

### 4.3. Capacity Units (CU) Sizing, Smoothing & Throttling Defense

#### Architectural Mechanics: The Smoothing Algorithm
Fabric compute is billed in Capacity Units (e.g., F64 = 64 CUs). Fabric applies **Smoothing** 
across workloads:
* **Interactive Operations (Notebooks, SQL Queries)**: Smoothed over a 5-minute rolling window.
* **Background Operations (Scheduled Pipelines, Spark Jobs)**: Smoothed over a 24-hour window.
* **Bursting**: Workloads can temporarily consume up to 3x-4x allocated CUs without penalty, provided 
  usage drops back down within the rolling evaluation window.
* **Throttling Defense**: If cumulative consumption exceeds capacity, Fabric triggers progressive 
  throttling (interactive operations rejected first, then background jobs delayed). 
  Always decouple high-priority reporting semantic models from heavy nightly batch ingestions.

</details>

