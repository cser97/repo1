# 04 — Ingestion: Dataflows Gen2, Pipelines, Notebooks & Mirroring

Visual-first guide to picking the right Fabric ingestion and transformation tool for each data shape, team skill set, and orchestration pattern. Copy-pasteable runtime & `notebookutils` syntax sits in the collapsible drill-down at the bottom of this file.

---

## 1. Choosing the Right Fabric Ingestion Tool

Fabric intentionally gives you four overlapping ways to bring data in, from zero-code replication to full PySpark notebooks. Reaching straight for the tool you already know (like building a complex Notebook just to copy a SQL table) wastes engineering time and capacity units. The chart below helps you match the lightest tool that can actually handle the job.

```mermaid
flowchart TD
    Q(["How should data enter / transform?"])
    Q -->|"Zero-ETL DB replication"| MIR["Database Mirroring<br/>(Azure SQL / Cosmos / Snowflake -> OneLake)"]
    Q -->|"Low-code Power Query prep"| DF2[["Dataflows Gen2<br/>(Visual M transforms -> Lakehouse / WH)"]]
    Q -->|"Bulk Copy + Orchestration DAG"| PL[["Data Pipelines<br/>(ADF-like Copy, ForEach, Lookup)"]]
    Q -->|"High-scale code / complex logic"| NB[["Notebooks (PySpark / Scala / SQL)<br/>(Heavy ETL + ML + Delta MERGE)"]]
```

**Why this matters in production:** The hidden trade-off is **compute cost vs. ease of use**. **Dataflows Gen2** are fast for analysts to build, but their Power Query mashup engine can quietly burn far more Fabric CUs on large tables than a clean PySpark **Notebook** or **Mirroring**—so always reserve low-code flows for smaller, messy sources rather than multi-terabyte fact loads.

---

## 2. Typical Medallion Orchestration Pipeline

Running separate cron schedules for ingestion, cleansing, Gold modeling, and Power BI refresh always breaks the day an upstream step runs late—dashboards end up showing half-baked data. You need one coordinator that guarantees each layer only runs after the previous one succeeds. The flow below shows the standard end-to-end medallion chain.

```mermaid
flowchart TD
    TRG(["Schedule / Event Trigger"]) --> PL[["Master Data Pipeline"]]
    PL -->|"1. Land raw files"| CPY["Copy Activity -> Bronze Files/"]
    CPY -->|"2. Clean & deduplicate"| NB1["Notebook -> Silver Delta Tables"]
    NB1 -->|"3. Star schema + V-Order"| NB2["Notebook / SQL -> Gold Publish"]
    NB2 -->|"4. Update metadata pointer"| SEM["Semantic Model Refresh (Framing)"]
```

**Why this matters in production:** Passing parameters like `envName` or table lists from the pipeline into reusable notebooks keeps one codebase working cleanly across Dev, UAT, and Prod. The production catch is **Spark startup latency**: chaining five tiny sequential Notebook activities can waste minutes spinning up new sessions—so batch related child notebooks together where possible instead of triggering them one by one.

---

## 3. Notebook Utilities (`notebookutils` / `mssparkutils`)

Inside a Fabric notebook, plain Python and PySpark can't easily list OneLake folders, pull passwords from Azure Key Vault, or kick off parallel child notebooks on their own. Hardcoding credentials or launching extra pipeline hops gets messy fast. **`notebookutils`** bundles those platform-level helpers into one built-in library, summarized below.

```mermaid
flowchart TD
    NB[["Fabric Notebook"]] --> U{{"notebookutils (replaces mssparkutils)"}}
    U -->|"File ops"| FS["fs.ls / cp / mv / rm on OneLake"]
    U -->|"Fetch secrets safely"| KV["credentials.getSecret(KeyVault)"]
    U -->|"Run child notebook DAG"| DAG["notebook.runMultiple(dag_json)"]
```

**Catch:** If you're reading older tutorials, you'll see **`mssparkutils`** everywhere—switch new code to **`notebookutils`**, which is Fabric's unified replacement. Using `notebook.runMultiple` is a big cost win because it runs parallel child notebooks inside a **single shared Spark session** (high-concurrency mode), avoiding repeated cluster spin-up delays—just remember shared sessions mean bad memory leaks in one child can affect its siblings.

---

## 4. Quick Notes from Core T4 & T15 (Patterns & Traps)

- **Metadata-Driven Loops:** Store source table lists + last **watermark** in a control table, then loop dynamically with `ForEach` instead of building one pipeline per table.
- **Snowflake / External Sources:** Use **Fast Copy** + mandatory staging when moving bulk data into Lakehouse/Warehouse to avoid slow row-by-row reads.
- **Double-Execution Trap:** Avoid overlapping schedule triggers with long runs — guard pipelines with concurrency limits and transient Key Vault SAS tokens.

- **Query Folding (DP-600):** In **Dataflows Gen2**, keep filter/join/group steps foldable so the source SQL engine executes them instead of pulling raw rows into Power Query RAM.

---

<details>
<summary><b>Syntax Appendix: Runtime Config, notebookutils/mssparkutils & Orchestration (from repo2)</b></summary>

# 🔷 Microsoft Fabric Guide 4: Runtime Configuration, mssparkutils & Orchestration
================================================================================

# 🔷 Microsoft Fabric Guide 4: Runtime Configuration, mssparkutils & Orchestration

A production reference for session hardware sizing (`%%configure`), Adaptive Query Execution (AQE), dynamic
ABFSS path resolution, Azure Key Vault secret retrieval, child notebook orchestration
(`mssparkutils.notebook.run`), and concurrency isolation.

---
## 1. Hardware Sizing & Software Tuning

### 1.1 Session Hardware Sizing (`%%configure` Magic)
Use `%%configure` when a notebook needs custom driver/executor cores, memory, instance counts, or immutable JVM settings that cannot be changed with `spark.conf.set`. It must sit in the **very first cell** of the notebook before the Spark session starts, because those settings take effect at JVM launch. Placing it later or running `spark.conf.set` for hardware configs mid-session will fail.

```python
# %%configure
# {
#     "driverCores": 4,
#     "driverMemory": "28g",
#     "executorCores": 4,
#     "executorMemory": "28g",
#     "conf": {
#         "spark.executor.instances": "8",
#         "spark.sql.parquet.vorder.enabled": "true",
#         "spark.microsoft.delta.optimizeWrite.enabled": "true",
#         "spark.microsoft.delta.autoCompact.enabled": "true"
#     }
# }
print("%%configure template defined.")
```

---

### 1.2 Runtime Software Tuning (`spark.conf.set`)
Use `spark.conf.set` to tune dynamic query behavior mid-session without restarting the Spark cluster. Turning on Adaptive Query Execution (AQE) lets Spark coalesce tiny shuffle partitions and split skewed joins automatically at runtime, while lowering `spark.sql.shuffle.partitions` from the default `200` to `16` avoids excessive task scheduling overhead on medium workloads. Setting `timeZone` to `UTC` keeps timestamp parsing consistent across regions and daylight-saving shifts.

```python
def apply_runtime_spark_tuning(spark):
    # Adaptive Query Execution for dynamic partition coalescing and skew join resolution
    spark.conf.set("spark.sql.adaptive.enabled", "true")
    spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
    spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
    
    # Tune shuffle partitions (lower from default 200 to 16-32 for medium workloads)
    spark.conf.set("spark.sql.shuffle.partitions", "16")
    
    # Consistent UTC timestamps
    spark.conf.set("spark.sql.session.timeZone", "UTC")

print("Runtime Spark software tuning function ready.")
```

---

---
## 2. Fabric Utilities (`mssparkutils` / `notebookutils`) & Secrets

### 2.1 Dynamic Environment Metadata & Medallion Paths
Use `mssparkutils.metadata` to avoid hardcoding workspace or lakehouse GUIDs so the same notebook promotes cleanly from Dev to Test to Prod. Calling `getWorkspaceId()` and `getLakehouseId()` dynamically builds the canonical OneLake `abfss://` base URI for the currently attached Lakehouse. Returning a dictionary of Bronze, Silver, Gold, and checkpoint paths keeps downstream read/write calls consistent and environment-agnostic.

```python
def resolve_lakehouse_paths(mssparkutils):
    WORKSPACE_ID = mssparkutils.metadata.getWorkspaceId()
    LAKEHOUSE_ID = mssparkutils.metadata.getLakehouseId()
    
    BASE_PATH = f"abfss://{WORKSPACE_ID}@onelake.dfs.fabric.microsoft.com/{LAKEHOUSE_ID}"
    
    paths = {
        "bronze": f"{BASE_PATH}/Files/bronze",
        "silver": f"{BASE_PATH}/Tables/silver",
        "gold": f"{BASE_PATH}/Tables/gold",
        "checkpoints": f"{BASE_PATH}/Files/checkpoints"
    }
    return paths

print("Dynamic OneLake Medallion path resolver defined.")
```

---

### 2.2 Secure Credential Management via Azure Key Vault
Use `mssparkutils.credentials.getSecret` to fetch database passwords, API tokens, and connection strings at runtime instead of hardcoding secrets in notebooks or Git repos. Fabric authenticates against the vault using the workspace/user identity and returns the secret value in memory without exposing it in source control. Avoid printing the returned variable to cell outputs, and store only the vault URL and secret name in config or pipeline parameters.

```python
def fetch_db_secret(mssparkutils, vault_url, secret_name):
    # Retrieves secret securely without logging plaintext credentials
    secret_value = mssparkutils.credentials.getSecret(vault_url, secret_name)
    return secret_value

print("Azure Key Vault secret retrieval helper defined.")
```

---

### 2.3 OneLake Fast Copy File System Operations
Use `mssparkutils.fs.fastcp` when archiving or moving large raw folders inside OneLake without stalling the Spark driver. Unlike standard file copies that pull bytes through the driver JVM, `fastcp` delegates the copy directly to OneLake server-side storage APIs for high-throughput recursive transfers. It returns quickly and prevents driver out-of-memory failures on multi-gigabyte landing zones.

```python
def copy_raw_to_archive(mssparkutils, raw_path, archive_path):
    files = mssparkutils.fs.ls(raw_path)
    # Fast copy runs server-side in OneLake without pulling data through Spark driver
    mssparkutils.fs.fastcp(raw_path, archive_path, recurse=True)
    return len(files)

print("OneLake Fast Copy helper configured.")
```

---

---
## 3. Production Notebook Lifecycle & Orchestration

### 3.1 Child Notebook Programmatic Orchestration
Use `mssparkutils.notebook.run` to break large ETL workflows into modular, reusable child notebooks instead of maintaining one giant script. It launches the target notebook with an explicit timeout (`3600` seconds here) and passes a dictionary of runtime parameters into its parameter cell. When the child finishes, the parent receives whatever string or JSON payload the child passed to `mssparkutils.notebook.exit()`.

```python
def execute_child_pipeline(mssparkutils, child_name, params_dict):
    # Syntax: mssparkutils.notebook.run(notebook_path, timeout_seconds, arguments_dict)
    exit_payload = mssparkutils.notebook.run(child_name, 3600, params_dict)
    return exit_payload

print("Child notebook execution orchestrator defined.")
```

---

### 3.2 Defensive Pre-Execution Guard & Exit Payloads
Use a pre-execution guard to avoid wasting Spark compute when an upstream drop is empty, while still returning a structured status to Fabric Pipelines or ADF. Checking `f.size > 0` lets the notebook exit early with a JSON `SKIPPED` payload instead of throwing an error or writing empty batches. On normal completion, calling `notebook.exit()` with `SUCCESS`, `pipeline_run_id`, and `batch_id` gives orchestrators reliable metadata for logging and conditional branching.

```python
import json
from datetime import datetime

def guard_and_exit(mssparkutils, raw_path, pipeline_run_id, batch_id):
    files = mssparkutils.fs.ls(raw_path)
    if not any(f.size > 0 for f in files):
        mssparkutils.notebook.exit(json.dumps({"status": "SKIPPED", "message": "No input files found."}))
        return
    
    # Successful execution payload:
    result = {
        "status": "SUCCESS",
        "pipeline_run_id": pipeline_run_id,
        "batch_id": batch_id,
        "completion_time": str(datetime.now())
    }
    mssparkutils.notebook.exit(json.dumps(result))

print("Defensive pre-execution guard & exit payload logic defined.")
```

---

---
## 4. High Concurrency Spark Session Optimization

### 4.1 Thread-Safe Dynamic Temporary Views (Preventing Collisions)
In Fabric High Concurrency mode, concurrent notebook sessions share the same Spark JVM. Static view names
overwrite each other. Use UUID-suffixed view names to guarantee thread safety.

```python
import uuid

def create_threadsafe_view(spark, df, base_name="temp_sales"):
    unique_id = str(uuid.uuid4())[:8]
    temp_view_name = f"{base_name}_{unique_id}"
    df.createOrReplaceTempView(temp_view_name)
    print(f"Registered thread-safe view: {temp_view_name}")
    return temp_view_name

print("Thread-safe dynamic view generator configured.")
```

---

### 4.2 Isolated Physical Staging Tables in OneLake
Use physical staging tables scoped by notebook name when concurrent High Concurrency runs need to materialize intermediate Delta data without overwriting each other. Extracting the active notebook name via `entryPoint().getName()` produces a unique table identifier such as `stg_sales_<notebook_name>` inside the target lakehouse. Clean up obsolete staging tables periodically if notebook names are generated dynamically per run so unused Delta files do not pile up.

```python
def write_isolated_staging_table(mssparkutils, df, target_lakehouse="lh_sales_bronze"):
    notebook_name = mssparkutils.notebook.entryPoint().getName().replace(" ", "_").lower()
    staging_table = f"stg_sales_{notebook_name}"
    
    df.write \
      .format("delta") \
      .mode("overwrite") \
      .saveAsTable(f"{target_lakehouse}.{staging_table}")
    print(f"Written isolated staging table: {target_lakehouse}.{staging_table}")

print("Isolated physical staging writer configured.")
```

---

</details>

