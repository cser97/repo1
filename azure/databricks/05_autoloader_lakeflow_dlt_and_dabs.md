# 05 — Auto Loader, Lakeflow (DLT) & Asset Bundles (DABs)

Visual-first guide to incremental file ingestion with Auto Loader, streaming triggers, declarative Lakeflow (DLT) pipelines with data quality expectations, and CI/CD via Databricks Asset Bundles. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Auto Loader (`cloudFiles`) & Schema Evolution

Scanning an ADLS landing folder with millions of raw JSON or CSV files using plain `spark.read` gets slower every single day — and a single surprise column from an upstream API breaks the whole nightly run. **Auto Loader (`cloudFiles`)** keeps track of exactly which files it already read and safely catches unexpected schema changes. The diagram below traces how new files move into Bronze without duplicates or crashes.

```mermaid
flowchart TD
    ADLS[("ADLS Gen2 Landing Zone<br/>(Millions of JSON / CSV / Parquet)")] -->|"File Notification / Listing"| AL[["Auto Loader (cloudFiles)"]]
    AL --> CHK[("Checkpoint + RocksDB State<br/>(Exactly-once file tracking)")]
    AL -->|"Unknown / bad column?"| RES["Schema Evolution & _rescued_data<br/>(Never drops surprise fields!)"]
    RES --> BRZ[("Bronze Delta Table")]
```

**Why this matters in production:** Think of the **checkpoint** as a bookmark that survives restarts — **never delete or lose it** in prod, or Auto Loader will treat every file in the landing zone as brand new and duplicate your entire Bronze table. For **large directories** (millions of files), switch from Directory Listing to **File Notification** mode so Azure Event Grid pushes new file events instead of burning API calls scanning old folders, and always check `_rescued_data` with alerts so silent upstream schema changes don't go unnoticed.

---

## 2. Structured Streaming Trigger Modes (Batch vs Real-Time)

The word "streaming" scares teams into thinking they need an expensive cluster running 24/7 just to get incremental file tracking. In Databricks, *how* you track files (Structured Streaming checkpoints) is completely separate from *how often* the cluster stays awake (**triggers**). The flow below compares the three trigger modes so you only pay for the latency you actually need.

```mermaid
flowchart TD
    T(["Choose Streaming Trigger"])
    T -->|"Scheduled cost-effective batch"| AV["trigger(availableNow=True)<br/>(Process all new files, then STOP)"]
    T -->|"Predictable micro-batches"| PI["trigger(processingTime='30s')<br/>(Always-on cluster)"]
    T -->|"Sub-second continuous"| CT["trigger(continuous='1s')<br/>(Rare; narrow ops only)"]
    AV --> SAV(["Lowest cost: cluster terminates!"])
```

**Catch:** **`trigger(availableNow=True)`** is the secret weapon for 80–90% of enterprise pipelines — you keep incremental streaming checkpoints and automatic retries, *but* pay batch prices because the cluster shuts down the second it finishes catching up. If you move to `processingTime='30s'` when the dashboard only refreshes once an hour, you're paying for an idle cluster 59 minutes out of every 60.

---

## 3. Lakeflow Declarative Pipelines (DLT) & Quality Expectations

Hand-wiring Bronze → Silver → Gold jobs with custom dependency graphs, retry logic, and separate data-quality scripts creates a lot of boilerplate that breaks quietly when schemas shift. **Lakeflow** (formerly **DLT**) lets you declare *what* each table should look like while Databricks handles execution order, checkpoints, and inline quality checks. The diagram below shows how bad rows are caught before they reach Gold.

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

**Why this matters in production:** The catch with **`expect_or_drop`** is silent data loss — it keeps the pipeline green while quietly throwing away bad rows, so always monitor the dropped-row metric (or route dropped rows to a **quarantine table**) for financial or compliance data. Use **`expect_or_fail`** strictly for hard contract violations where partial data is worse than a delayed dashboard, and weigh the trade-off: DLT trades a bit of flexibility and an extra DBU surcharge for much less orchestration code.

---

## 4. Databricks Asset Bundles (DABs) CI/CD

Clicking around the Databricks UI to configure jobs, clusters, and permissions works in Dev — until someone has to copy everything into UAT and Prod without forgetting a single flag or secret. **Databricks Asset Bundles (DABs)** turn the entire workspace deployment into version-controlled YAML (`databricks.yml`) that your CI/CD tool promotes identically across environments. The flow below traces code from Git into each target workspace.

```mermaid
flowchart TD
    DEV(["Git Repo: databricks.yml + src/"]) --> PR{{"Pull Request CI<br/>(databricks bundle validate + pytest)"}}
    PR -->|"Target: dev"| D1[["Dev Workspace<br/>(Isolated dev catalog/prefix)"]]
    PR -->|"Target: uat"| D2[["UAT Workspace<br/>(Approval Gate)"]]
    PR -->|"Target: prod"| D3[["Prod Workspace<br/>(Service Principal deploy)"]]
```

**Catch:** Always run **Prod deployments as a Service Principal**, *not* a developer's personal account — otherwise the day that engineer leaves the company and their Entra token is disabled, every scheduled production job fails at once. Remember too that `dev` mode prefixes resource names automatically so teammates don't overwrite each other's jobs, while `prod` mode locks permissions and skips dev prefixes (so be careful never to point `dev` tests at a `prod` Unity Catalog schema!).
