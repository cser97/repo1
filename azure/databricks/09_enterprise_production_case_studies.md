# 09 — Enterprise Production Case Studies & Databricks Apps

Visual-first guide to real-world Azure Databricks enterprise architectures (from `T16`) and serverless **Databricks Apps** hosting.

---

## 1. Databricks Apps (Serverless Web Hosting Inside Workspace)

```mermaid
flowchart TD
    USR(["Business User (Entra ID SSO)"]) --> APP["Databricks App<br/>(Streamlit / Dash / Gradio / FastAPI / React)"]
    APP -->|"OAuth pass-through (zero secrets!)"| UC["Unity Catalog & SQL Warehouse<br/>(Honors user's own permissions)"]
    APP -->|"Model Serving API"| AI["GenAI / LLM Endpoint"]
```

**Databricks Apps** lets you host interactive Python or React apps right inside your workspace without provisioning Azure App Service, Docker, or AKS.
Structure is tiny: `app.yaml` (command + env vars), `app.py`, and `requirements.txt` — deploy straight from Git or **DABs** (`databricks apps deploy`).
Use **AI/BI Dashboards** for quick SQL charts, **Power BI** for corporate reporting, and **Databricks Apps** for custom Python tools, write-backs, or GenAI chat UIs.

---

## 2. Synapse Serverless Views Over Delta (`OPENROWSET`)

```mermaid
flowchart TD
    ADLS[("Delta Tables in ADLS Gen2")] --> ORCH["Orchestrator Notebook<br/>(Reads table metadata + maps types)"]
    ORCH --> WRK["Parallel Worker Threads"]
    WRK --> SYN["Synapse Serverless SQL Views<br/>(OPENROWSET FORMAT = 'DELTA')"]
```

When SQL-only teams live in Synapse, automate `CREATE OR ALTER VIEW` over Delta folders instead of copying data into a separate warehouse.
Map Spark types safely to T-SQL (e.g., `STRING` → `VARCHAR`, avoiding oversized `MAX` columns that hurt query speed).

---

## 3. Workspace BCDR & Automated DR Backup

```mermaid
flowchart TD
    PROD["Primary Databricks Workspace"] --> META["Metadata Store (EntitiesMetadata_Store)<br/>Saves DDLs, ACLs, jobs & configs"]
    META --> REST["Databricks REST API 2.0<br/>(Rebuilds secondary DR workspace)"]
```

Delta files survive via ADLS geo-redundancy, but workspace **metadata** (cluster configs, jobs, permissions, views) still needs automated export.
Capturing DDLs + JSON configs on a schedule lets you stand up a clean DR workspace via REST APIs in minutes instead of days.

---

## 4. High-Scale Production Patterns (Summary)

- **BizDART (Regression Engine):** Automated closed-loop testing compares source vs target row counts/checksums across platforms before promoting releases.
- **Celonis REST Push:** Stages incremental Parquet deltas using a **watermark**, then pushes parallel chunks to external REST APIs without overloading API limits.
- **AutoHeal (ML Error Triage):** Clusters recurring pipeline failure logs with ML to surface root causes and trigger automated remediation playbooks.
- **Event Hub Avro + PII Scrub:** Decodes Avro telemetry in flight, masks/scrubs PII columns before persistence, and lands clean rows into ODS/Bronze.

---

<details>
<summary><b>Syntax Appendix: Enterprise Production Systems (Synapse, BCDR, BizDART, Celonis, AutoHeal) (from repo2)</b></summary>

# Azure Databricks Playbook: 08 Enterprise Production Systems & Case Studies
================================================================================

A comprehensive, production-grade architectural guide covering real-world enterprise frameworks 
deployed in multi-region Azure Databricks environments. Covers automated Synapse Serverless SQL 
views over Delta Lake, JSON-backed DBFS metadata tables, workspace disaster recovery (BCDR) with 
dynamic DDL generation, multi-platform data regression testing (BizDART), high-throughput REST 
data push pipelines (Celonis), ML-driven error remediation (AutoHeal), and Event Hub stream 
scrubbing.

---

### Section Index & Table of Contents

#### 1. Automated Synapse SQL View Deployment (Section 1)
* **[1.1. OPENROWSET Synapse Serverless Views over Delta Lake](#11-openrowset-synapse-views)**
* **[1.2. Schema Drift Detection & Spark-to-SQL Type Mapping](#12-schema-drift-detection)**
* **[1.3. 40-Thread Fan-Out Parallel Orchestration Architecture](#13-fan-out-orchestration)**

#### 2. Metadata Architecture & Disaster Recovery (Section 2)
* **[2.1. JSON-Backed Lightweight DBFS Configuration Tables](#21-json-backed-metadata-tables)**
* **[2.2. Workspace BCDR: Dynamic DDL Generation & Backup Rotation](#22-workspace-bcdr-backup)**
* **[2.3. Automated Workspace Restoration via Databricks REST API 2.0](#23-workspace-restore-rest-api)**

#### 3. Enterprise Data Quality & Ingestion Case Studies (Section 3)
* **[3.1. BizDART: Multi-Platform Automated Regression Testing](#31-bizdart-regression-testing)**
* **[3.2. High-Throughput REST API Push & Watermark Sync (Celonis)](#32-rest-api-push-celonis)**
* **[3.3. AutoHeal: ML Error Clustering & Automated Remediation](#33-autoheal-error-clustering)**
* **[3.4. Event Hub Avro Stream Preprocessing & PII Scrubbing](#34-event-hub-avro-preprocessing)**
* **[3.5. Production Metastore Maintenance, SG Sync & GDPR Extraction](#35-metastore-maintenance-and-gdpr)**

---

## 1. Automated Synapse SQL View Deployment (Section 1)

### 1.1. OPENROWSET Synapse Serverless Views over Delta Lake

#### Architecture & Business Value
In enterprise lakehouse architectures, business analysts and Power BI reports often consume data 
through Azure Synapse Serverless SQL pools. The **AutomationViewCreation** system automatically 
exposes Delta Lake tables residing on ADLS Gen2 as queryable Synapse SQL views using `OPENROWSET` 
without duplicating data.

```
+-----------------------------------------------------------------------------------------+
|                         SYNAPSE DELTA VIEW ARCHITECTURE                                 |
|                                                                                         |
|  [ ADLS Gen2 Delta Tables ]                                                             |
|  abfss://silver@datalake.dfs.core.windows.net/orders/                                    |
|          │                                                                              |
|          ▼ (Direct Storage Access)                                                      |
|  [ Synapse Serverless SQL View ]                                                        |
|  CREATE OR ALTER VIEW sales.orders_view AS                                              |
|  SELECT * FROM OPENROWSET(BULK 'abfss://...', FORMAT='DELTA') AS [rows];                |
|          │                                                                              |
|          ▼                                                                              |
|  [ Power BI / Reporting Queries ] (Direct Lake / SQL DirectQuery with Zero Data Duplication) |
+-----------------------------------------------------------------------------------------+
```

#### Production DDL & PyODBC Implementation
Because Apache Spark JDBC connections cannot execute DDL statements like `CREATE VIEW`, the 
driver utilizes `pyodbc` authenticated with Azure Active Directory (AAD / Entra ID) service 
principal tokens.

```python
import struct
import pyodbc
from azure.identity import DefaultAzureCredential

def execute_synapse_ddl(sql_statement, server, database):
    """Executes DDL statements on Azure Synapse Serverless SQL using AAD token auth."""
    credential = DefaultAzureCredential()
    token = credential.get_token("https://database.windows.net//.default").token
    token_bytes = token.encode("utf-16-le")
    token_struct = struct.pack(f"<I{len(token_bytes)}s", len(token_bytes), token_bytes)

    conn_str = f"Driver={{ODBC Driver 18 for SQL Server}};Server={server};Database={database};Encrypt=yes;"
    conn = pyodbc.connect(conn_str, attrs_before={1256: token_struct})
    cursor = conn.cursor()
    cursor.execute(sql_statement)
    conn.commit()
    conn.close()

# Example: Deploying OPENROWSET view over Delta Lake
view_ddl = """
CREATE OR ALTER VIEW sales.orders_view AS
SELECT *
FROM OPENROWSET(
    BULK 'abfss://silver@datalakeprod.dfs.core.windows.net/orders/',
    FORMAT = 'DELTA'
) AS [rows];
"""
execute_synapse_ddl(view_ddl, "synapse-prod.sql.azuresynapse.net", "EnterpriseDW")
```

---

### 1.2. Schema Drift Detection & Spark-to-SQL Type Mapping

#### Automated Type Translation
The automation pipeline reads the Delta table schema from ADLS Gen2 using Spark, inspects the 
active Synapse catalog via `sys.views` and `sys.columns`, and compares column definitions. If schema 
drift is detected (e.g., new columns added or types modified), it re-generates the view DDL.

#### Spark to SQL Server Type Mapping Matrix
| Spark DataType | Synapse Serverless SQL Type | Precision / Sizing Rule |
| :--- | :--- | :--- |
| `IntegerType` | `INT` | 32-bit signed integer |
| `LongType` | `BIGINT` | 64-bit signed integer |
| `StringType` | `NVARCHAR(256)` | Dynamically sized based on column metadata |
| `DoubleType` | `FLOAT` | 64-bit floating point |
| `DecimalType(p, s)` | `DECIMAL(p, s)` | Exact numeric precision preserved |
| `DateType` | `DATE` | Calendar date |
| `TimestampType` | `DATETIME2` | Microsecond timestamp accuracy |
| `BooleanType` | `BIT` | Boolean flag |

---

### 1.3. 40-Thread Fan-Out Parallel Orchestration Architecture

#### High-Concurrency Notebook Dispatch
To process hundreds of tables across dozens of business schemas within minutes, the master orchestrator 
uses a two-tier fan-out model:
1. **Tier 1 (Master Orchestrator):** Reads metadata configuration and launches 40 concurrent child 
   notebooks using `ThreadPoolExecutor(40)`, dispatching one notebook per schema.
2. **Tier 2 (Schema-Level Worker):** Iterates sequentially over tables belonging to its assigned 
   schema, executing schema comparison and DDL deployment inline to minimize notebook startup overhead.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

schemas = ["sales", "customers", "inventory", "finance", "telemetry", "logistics"]

def process_schema(schema_name):
    return dbutils.notebook.run(
        "./workers/PSDLSynpaseView_SchemaLevel_flow",
        timeout_seconds=900,
        arguments={"schema": schema_name, "env": "prod"}
    )

# 40-thread concurrent driver execution
with ThreadPoolExecutor(max_workers=40) as executor:
    futures = {executor.submit(process_schema, s): s for s in schemas}
    for future in as_completed(futures):
        s_name = futures[future]
        print(f"Schema {s_name} completed with result: {future.result()}")
```

---

## 2. Metadata Architecture & Disaster Recovery (Section 2)

### 2.1. JSON-Backed Lightweight DBFS Configuration Tables

#### Architecture & Use Case
For human-editable operational metadata (e.g. security group role mappings, table distribution keys, 
view definition overrides), storing configurations in relational databases introduces overhead. 
Instead, raw JSON files stored in DBFS are mounted as Spark SQL tables using `USING json`.

#### Production DDL & Query Syntax
```sql
-- Create external table pointing directly to DBFS JSON folder
CREATE TABLE IF NOT EXISTS computestore.synapseaccessconfig (
    Database STRING,
    dataproduct STRING,
    usergroup STRING,
    role STRING,
    accesstype STRING,
    tablename STRING
)
USING json
LOCATION 'dbfs:/Metadata/AutomationViewCreation/SynapseAccess/';

-- Any file added or edited in dbfs:/Metadata/... is immediately queryable via SQL
SELECT tablename, usergroup, role 
FROM computestore.synapseaccessconfig 
WHERE Database = 'sales' AND accesstype = 'READ';
```

---

### 2.2. Workspace BCDR: Dynamic DDL Generation & Backup Rotation

#### Business Continuity Architecture
The **EntitiesMetadata_Store** system protects enterprise workspaces against catastrophic cloud region 
outages by exporting complete workspace DDL snapshots on a daily 7-day rotation.

```
[ EntitiesMetadata_Store (Runs Daily) ]
       │
       ├── Iterates all databases: SHOW DATABASES
       ├── Iterates all tables: SHOW TABLES IN <db>
       ├── Extracts physical metadata: DESCRIBE TABLE EXTENDED <db>.<table>
       ├── Generates CREATE TABLE / CREATE VIEW DDL strings
       │
       └── Writes to ADLS Gen2: /bcdr/backups/day_{day_of_week}/metadata.csv
```

#### Production PySpark Dynamic DDL Generator
```python
def generate_table_ddl(catalog_table):
    """Parses DESCRIBE EXTENDED output to construct idempotent CREATE TABLE DDL."""
    desc_df = spark.sql(f"DESCRIBE EXTENDED {catalog_table}").collect()
    desc_map = {row["col_name"]: row["data_type"] for row in desc_df if row["col_name"]}

    table_type = desc_map.get("Type", "MANAGED")
    location = desc_map.get("Location", "")
    provider = desc_map.get("Provider", "delta")

    # Extract schema fields
    schema_fields = spark.table(catalog_table).schema
    cols_ddl = ", ".join([f"`{f.name}` {f.dataType.simpleString().upper()}" for f in schema_fields])

    if table_type == "EXTERNAL":
        ddl = f"CREATE TABLE IF NOT EXISTS {catalog_table} ({cols_ddl}) USING {provider} LOCATION '{location}';"
    else:
        ddl = f"CREATE TABLE IF NOT EXISTS {catalog_table} ({cols_ddl}) USING {provider};"

    return ddl
```

---

### 2.3. Automated Workspace Restoration via Databricks REST API 2.0

#### Failover Orchestration
During a secondary region disaster recovery event, the restoration script reads the latest backup 
CSV and calls Databricks REST API 2.0 endpoints to re-provision the workspace:
* **SCIM API (`/api/2.0/preview/scim/v2/Users`):** Recreates user identities and Service Principals.
* **Groups API (`/api/2.0/groups/add-member`):** Re-establishes security group hierarchies.
* **Clusters API (`/api/2.0/clusters/create`):** Recreates autoscaling cluster definitions and init scripts.
* **Permissions API (`/api/2.0/permissions`):** Re-applies RBAC entitlements on clusters and catalogs.
* **SQL Engine:** Executes the generated DDL statements to remount external Delta tables instantly.

---

## 3. Enterprise Data Quality & Ingestion Case Studies (Section 3)

### 3.1. BizDART: Multi-Platform Automated Regression Testing

#### Multi-Engine Quality Assurance
**BizDART (Data Automated Regression Testing)** executes SQL test cases simultaneously across 
Delta Lake, Azure SQL Database, and Azure Cosmos DB. Discrepancies are logged into a Delta audit 
table, and error details are automatically submitted to an OpenAI API to generate recommended SQL fixes.

```python
def run_bizdart_test(test_id, query_delta, query_sql, threshold=0.01):
    """Executes cross-engine regression validation between Delta Lake and Azure SQL."""
    res_delta = spark.sql(query_delta).collect()[0][0]
    res_sql = read_sql_scalar(query_sql)  # executes via JDBC/pyodbc

    diff = abs(float(res_delta) - float(res_sql))
    status = "PASS" if diff <= threshold else "FAIL"

    # Log results to Delta table
    audit_row = [(test_id, str(res_delta), str(res_sql), float(diff), status)]
    (spark.createDataFrame(audit_row, ["test_id", "delta_val", "sql_val", "diff", "status"])
        .write.format("delta").mode("append").saveAsTable("audit.bizdart_results"))

    return status
```

---

### 3.2. High-Throughput REST API Push & Watermark Sync (Celonis)

#### Staged Chunked REST Ingestion Architecture
When transmitting hundreds of gigabytes from Delta Lake to external SaaS APIs (e.g. Celonis Process 
Mining) that do not support direct Delta Lake reads:
1. **Incremental Query:** Reads Delta rows where `updated_timestamp > :last_watermark`.
2. **Local Staged Parquet:** Writes the slice as Parquet files to `/dbfs/celonistemp/`.
3. **Chunk Sizing:** Uses `DESCRIBE DETAIL` to size files into ~1 GB chunks.
4. **Concurrent Multipart Upload:** Fanning out HTTP POST requests using `ThreadPoolExecutor(15)`.
5. **Atomic Watermark Commit:** Executes a Delta `MERGE INTO` to advance the watermark upon HTTP 200.

```python
import glob
import requests
from concurrent.futures import ThreadPoolExecutor

def upload_parquet_chunk(file_path, upload_endpoint, auth_headers):
    with open(file_path, "rb") as f:
        resp = requests.post(upload_endpoint, files={"file": f}, headers=auth_headers)
        resp.raise_for_status()
    return resp.status_code

# Upload 15 chunks concurrently
chunks = glob.glob("/dbfs/celonistemp/orders/*.parquet")
with ThreadPoolExecutor(max_workers=15) as executor:
    futures = [executor.submit(upload_parquet_chunk, c, "https://api.celonis.cloud/push", headers) for c in chunks]
    results = [f.result() for f in futures]
```

---

### 3.3. AutoHeal: ML Error Clustering & Automated Remediation

#### Operational Self-Healing System
1. **Error Log Extraction:** Ingests failure traces from ADF and Databricks system event logs.
2. **Word2Vec & KMeans Clustering:** Embeds error messages into semantic vectors and clusters 
   failures into root-cause buckets (e.g., transient network timeout, duplicate key violation).
3. **Config-Driven SQL Remediation:** Reads `computestore.ConfigAutoHealDedup` and automatically 
   executes compensating SQL queries (e.g. partition de-duplication) without human intervention.

---

### 3.4. Event Hub Avro Stream Preprocessing & PII Scrubbing

#### Ingestion & Cleansing Pipeline
* Ingests high-velocity Avro streaming batches from Azure Event Hubs landing directories on ADLS Gen2.
* Evaluates dynamic JSON configuration to drop unrecognized payload keys, flatten nested structures, 
  and apply regex-based PII masking to credit card and national identity columns.
* Writes cleansed Avro/Delta records into Bronze storage and continuously streams mutations to 
  downstream SQL Server ODS replicas.

---

### 3.5. Production Metastore Maintenance, SG Sync & GDPR Extraction

#### Security Group Delta Synchronization (`EXCEPT`)
Syncing thousands of users one by one against the Databricks SCIM API quickly hits rate limits. Using SQL `EXCEPT` computes the set difference between your identity directory and current metastore users, returning only net-new accounts that need to be provisioned.
```sql
-- Identify newly onboarded users requiring security group enrollment
SELECT user_principal_name FROM active_directory_users
EXCEPT
SELECT user_principal_name FROM metastore_active_users;
```

#### GDPR Right-to-be-Forgotten Data Retrieval
Ingests multi-year partitioned Parquet archives across multiple paths (`spark.read.parquet(*paths)`), 
filters on customer subject ID, fills null fields using `.na.fill("")`, and serializes JSON 
export payloads via `.toJSON()` for regulatory reporting.

</details>

