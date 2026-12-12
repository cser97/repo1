# 05 — Auto Loader, Lakeflow (DLT) & Asset Bundles (DABs)

Visual-first guide to incremental file ingestion with Auto Loader, streaming triggers, declarative Lakeflow (DLT) pipelines with data quality expectations, and CI/CD via Databricks Asset Bundles. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Auto Loader (`cloudFiles`) & Schema Evolution

```mermaid
flowchart TD
    ADLS[("ADLS Gen2 Landing Zone<br/>(Millions of JSON / CSV / Parquet)")] -->|"File Notification / Listing"| AL[["Auto Loader (cloudFiles)"]]
    AL --> CHK[("Checkpoint + RocksDB State<br/>(Exactly-once file tracking)")]
    AL -->|"Unknown / bad column?"| RES["Schema Evolution & _rescued_data<br/>(Never drops surprise fields!)"]
    RES --> BRZ[("Bronze Delta Table")]
```

**Auto Loader** incrementally ingests new files from ADLS as they arrive, tracking processed paths inside a durable **checkpoint** so jobs never re-read old files or double-load data on restart. Setting `schemaEvolutionMode` with the **`_rescued_data`** column captures unexpected JSON keys or type mismatches safely instead of crashing your nightly ingestion pipeline.

---

## 2. Structured Streaming Trigger Modes (Batch vs Real-Time)

```mermaid
flowchart TD
    T(["Choose Streaming Trigger"])
    T -->|"Scheduled cost-effective batch"| AV["trigger(availableNow=True)<br/>(Process all new files, then STOP)"]
    T -->|"Predictable micro-batches"| PI["trigger(processingTime='30s')<br/>(Always-on cluster)"]
    T -->|"Sub-second continuous"| CT["trigger(continuous='1s')<br/>(Rare; narrow ops only)"]
    AV --> SAV(["Lowest cost: cluster terminates!"])
```

For most enterprise lakehouse pipelines, **`trigger(availableNow=True)`** gives you the best of both worlds: incremental streaming checkpoints and exactly-once tracking, combined with batch economics because the cluster shuts down once caught up. Reserve always-on `processingTime` triggers strictly for genuinely low-latency operational dashboards or real-time alerting workloads.

---

## 3. Lakeflow Declarative Pipelines (DLT) & Quality Expectations

```mermaid
flowchart TD
    RAW[/"Bronze Streaming Table<br/>(Append-only raw)"/] --> TRN[["Silver Transformation<br/>(CDC / APPLY CHANGES INTO)"]]
    TRN --> EXP{{"Data Quality Expectations"}}
    EXP -->|"expect (warn)"| LOG["Keep row + log metric"]
    EXP -->|"expect_or_drop"| DRP["Drop bad row + track count"]
    EXP -->|"expect_or_fail"| STP["Halt pipeline immediately"]
    LOG --> GLD[("Gold Materialized View")]
    DRP --> GLD
```

Lakeflow (formerly **Delta Live Tables / DLT**) lets you declare Bronze streaming tables, Silver CDC merges (`APPLY CHANGES INTO`), and Gold materialized views while Databricks manages orchestration, retries, and cluster sizing automatically. Built-in **Expectations** enforce data contracts inline—choosing to log warnings, quarantine/drop corrupt rows, or halt the run before bad records pollute BI dashboards.

---

## 4. Databricks Asset Bundles (DABs) CI/CD

```mermaid
flowchart TD
    DEV(["Git Repo: databricks.yml + src/"]) --> PR{{"Pull Request CI<br/>(databricks bundle validate + pytest)"}}
    PR -->|"Target: dev"| D1[["Dev Workspace<br/>(Isolated dev catalog/prefix)"]]
    PR -->|"Target: uat"| D2[["UAT Workspace<br/>(Approval Gate)"]]
    PR -->|"Target: prod"| D3[["Prod Workspace<br/>(Service Principal deploy)"]]
```

**Databricks Asset Bundles (DABs)** package notebooks, Python wheels, jobs, DLT pipelines, and cluster definitions as code inside a single `databricks.yml` file. Parameterized `targets` (`dev`, `uat`, `prod`) let Azure DevOps or GitHub Actions deploy everything under a Service Principal with zero manual UI clicking or configuration drift.
