# 02 — Delta Lake Internals & Maintenance

Visual-first guide to how Delta Lake guarantees ACID reliability on ADLS Gen2: `_delta_log`, MVCC, deletion vectors, Liquid Clustering, `OPTIMIZE`/`VACUUM`, and UniForm. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Transaction Log (`_delta_log`), Checkpoints & MVCC

Plain Parquet folders on ADLS Gen2 have no built-in way to prevent half-written files or readers seeing broken data mid-job. Delta Lake solves this by treating Parquet files as **immutable** and keeping an ordered receipt book inside `_delta_log/` that tracks every committed change. The diagram below shows how writers append safely while concurrent readers grab a consistent snapshot.

```mermaid
flowchart TD
    W(["INSERT / UPDATE / MERGE"]) --> PQ[/"New Immutable Parquet Files"/]
    W --> JSON[("_delta_log/00000N.json<br/>(Add / Remove actions)")]
    JSON -->|"Every 10 commits"| CHK["Checkpoint Parquet File<br/>(Compact state snapshot)"]
    R(["Concurrent Reader"]) -->|"Reads latest committed version"| MVCC["MVCC Snapshot Isolation<br/>(Zero reader/writer blocking)"]
    MVCC --> PQ
```

**Why this matters in production:** Think of `_delta_log/` as a bank ledger — money moves by adding new lines, never by erasing old ones, which is why **Time Travel** (`VERSION AS OF`) works almost for free. The catch is that **readers and writers don't block each other**, *but* two **concurrent writers** updating the same partition or rows can still collide with a `ConcurrentAppendException` unless you design non-overlapping writes (or isolate partitions cleanly).

---

## 2. Copy-on-Write vs Deletion Vectors (`UPDATE` / `DELETE` / `MERGE`)

Because Parquet files are immutable, changing even **5 rows** inside a 1-million-row file used to force Spark to copy and rewrite the entire file from scratch. **Deletion Vectors** avoid that heavy write amplification by marking dead rows in a tiny sidecar file instead. The flow below compares the legacy rewrite path with the modern bitmap approach.

```mermaid
flowchart TD
    U(["UPDATE / DELETE 5 rows<br/>in a 1M-row Parquet file"])
    U -->|"Legacy Copy-on-Write"| COW["Rewrites entire Parquet file<br/>(Slow, heavy write amplification)"]
    U -->|"Deletion Vectors (Modern)"| DV["Writes tiny bitmap file marking<br/>5 deleted row offsets (Fast!)"]
    DV -->|"Next OPTIMIZE"| COMP["Physically compacts & drops<br/>deleted rows cleanly"]
```

**Catch:** Think of a **Deletion Vector** like sticking red Post-it notes on 5 outdated pages of a book instead of reprinting all 500 pages right now. It makes `MERGE`, `UPDATE`, and `DELETE` massively faster — *but* you are trading write speed for slightly heavier reads until the next `OPTIMIZE` physically rewrites the file, and **older non-Delta/legacy readers** that don't understand Deletion Vectors can fail or silently read deleted rows unless you disable them or stay on modern runtimes.

---

## 3. Liquid Clustering vs Partitioning + Z-ORDER

Query speed on big tables depends on **data skipping** — reading only the files that could possibly match your `WHERE` filter. Historically, teams locked themselves into rigid folder partitioning that broke the moment query patterns changed or data grew skewed. The diagram below contrasts the modern **Liquid Clustering** default with legacy partitioning.

```mermaid
flowchart TD
    L(["Need faster file skipping?"])
    L -->|"Modern default"| LC["Liquid Clustering<br/>(CLUSTER BY col1, col2)"]
    LC --> LCA["Flexible: change keys anytime<br/>No small-file over-partitioning"]
    L -->|"Legacy static tables"| PZ["Partitioning + Z-ORDER<br/>(Hard to change; rewrite needed)"]
    PZ --> PZA["Trap: high-cardinality partition<br/>creates millions of tiny files"]
```

**Why this matters in production:** Partitioning by a high-cardinality column like `CustomerID` is like filing every single receipt in its own separate folder — you spend more time opening folders than reading receipts. **Liquid Clustering** skips rigid folders entirely and lets you swap clustering keys later without rewriting history, though remember the catch: **clustering is not instant on write** — new data is laid out cleanly when `OPTIMIZE` (or Predictive Optimization) runs, and **automatic Liquid Clustering** only kicks in on Unity Catalog **Managed** tables.

---

## 4. `OPTIMIZE` & `VACUUM` Maintenance Lifecycle

Frequent streaming writes and `MERGE` jobs leave your table looking like confetti: thousands of tiny Parquet files that slow down reads, plus older replaced files piling up on your ADLS storage bill. Delta splits cleanup into two separate steps — compacting small files and safely deleting dead ones. The flow below shows the order and the dangerous shortcut to avoid.

```mermaid
flowchart TD
    SMALL[/"Many small Parquet files<br/>(from streaming / merges)"/] --> OPT[["OPTIMIZE<br/>(Bin-packs into ~1 GB files)"]]
    OPT --> OLD[/"Stale unreferenced files<br/>(Still needed for Time Travel)"/]
    OLD --> VAC[["VACUUM<br/>(Default 7-day retention)"]]
    VAC -->|"Safe > 7 days"| DEL["Physically deleted from ADLS<br/>(Saves storage cost)"]
    VAC -->|"Forced 0 hours trap"| CORRUPT["Breaks active readers &<br/>loses Time Travel history!"]
```

**Catch:** **`OPTIMIZE` does not save storage money** — it actually *adds* new compacted files while keeping the old small ones around so active queries and Time Travel stay safe. Only **`VACUUM`** frees up disk space, and the golden rule is **never override the 7-day default to `RETAIN 0 HOURS`** on an active table: any long-running job or concurrent reader referencing an older snapshot will immediately crash with `FileNotFoundException`.

---

## 5. UniForm (Read One Table as Delta, Iceberg, or Hudi)

If your company runs Databricks for ETL while another team uses Snowflake, BigQuery, or Trino for analytics, you normally end up duplicating every Gold table into two formats just so both engines can read it. **UniForm** avoids that data copy by writing lightweight Iceberg metadata alongside `_delta_log/` over the exact same Parquet files. The diagram below shows how one physical table serves two ecosystems.

```mermaid
flowchart TD
    DW[["Databricks / Spark Write"]] --> PQ[("Single Set of Parquet Files<br/>in ADLS Gen2")]
    PQ --> DL["_delta_log/ (Delta metadata)"]
    PQ --> IC["metadata.json (Iceberg metadata)"]
    DL --> R1(["Databricks / Fabric / Synapse"])
    IC --> R2(["Snowflake / BigQuery / Trino"])
```

**Why this matters in production:** Think of the Parquet files as one book and `_delta_log/` vs `metadata.json` as two different tables of contents printed in the front. The trade-off to know: **UniForm is one-way and slightly lagged** — Databricks is still the single writer, the Iceberg metadata refreshes asynchronously right after each Delta commit, and **external Iceberg clients get read-only access** (so don't point two engines to write the same table simultaneously).
