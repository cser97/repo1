# 08 — Lakehouse Federation & Streaming Patterns

Visual-first guide to Structured Streaming triggers/watermarks/checkpoints, Unity Catalog Lakehouse Federation, parallel JDBC reads, and essential production job patterns.

---

## 1. Structured Streaming: Output Modes, Watermarks & Checkpoints

```mermaid
flowchart TD
    SRC["Event Hubs / Kafka / Auto Loader"] --> WM["Watermark (handles late data)<br/>+ Time Window (Tumbling / Sliding)"]
    WM --> MODE{{"Output Mode"}}
    MODE -->|"Append (new rows only)"| SINK[("Delta Table + checkpointLocation")]
    MODE -->|"Update / Complete (aggs)"| SINK
```

**Checkpoints** act like a reading bookmark — they guarantee **exactly-once** processing when a stream restarts after failure.
**Watermarks** tell Spark how long to wait for late events before dropping old in-memory window state (prevents OOM).
Use `trigger(availableNow=True)` for cheap scheduled batch-like streaming instead of keeping a cluster running 24/7.

---

## 2. Lakehouse Federation vs Parallel JDBC vs Cosmos DB

```mermaid
flowchart TD
    Q(["How should Databricks read external DBs?"])
    Q -->|"Zero-copy live SQL / cross-cloud"| FED["UC Lakehouse Federation<br/>(Foreign Catalog + predicate pushdown)"]
    Q -->|"Bulk snapshot copy (avoid 1 thread!)"| JDBC["Parallel JDBC Read<br/>(partitionColumn + numPartitions)"]
    Q -->|"NoSQL JSON / OLTP documents"| COS["Azure Cosmos DB Connector<br/>(cosmos.oltp Spark connector)"]
```

**Lakehouse Federation** lets you query SQL Server, Snowflake, or Postgres through Unity Catalog without copying bytes first.
For bulk **JDBC** loads, omitting `partitionColumn`/`numPartitions` forces everything through a single slow thread on the Driver.
Cache hot federated reads in a Materialized View or Bronze Delta table if dashboards hit the external database repeatedly.

---

## 3. Dynamic Partition Overwrite & Null-Safe Joins

```mermaid
flowchart TD
    FIX["Re-run 2026-12-18 Batch"] --> CHK{{"Overwrite Mode?"}}
    CHK -->|"Static (default trap!)"| WIPE["Wipes ALL historical partitions!"]
    CHK -->|"Dynamic (replaceWhere / dynamic)"| SAFE["Replaces ONLY 2026-12-18 partition"]
```

Static overwrite is one of the costliest Spark mistakes — re-running one day can accidentally erase years of table history.
Always set `spark.sql.sources.partitionOverwriteMode = dynamic` (or Delta `replaceWhere`) for idempotent daily backfills.
For CDC hash/diff checks, use null-safe equality **`<=>`** because `NULL = NULL` returns `UNKNOWN` in SQL and creates false duplicates.

---

## 4. Production Orchestration, Exports & Telemetry

- **Parallel Fan-Out:** Use Python `ThreadPoolExecutor` only on the Driver to trigger independent child notebooks in parallel (never inside Spark worker lambdas).
- **Single-File Export:** Use `coalesce(1)` *only* for tiny report exports when a business system demands one named CSV — never on large tables.
- **Metadata-Driven ADF → Widgets:** Store source/target configs in a control table, loop in ADF, and pass parameters cleanly into one reusable notebook via `dbutils.widgets`, streaming run logs to **Azure Log Analytics (KQL)**.
