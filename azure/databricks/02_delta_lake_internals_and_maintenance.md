# 02 — Delta Lake Internals & Maintenance

Visual-first guide to how Delta Lake guarantees ACID reliability on ADLS Gen2: `_delta_log`, MVCC, deletion vectors, Liquid Clustering, `OPTIMIZE`/`VACUUM`, and UniForm. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Transaction Log (`_delta_log`), Checkpoints & MVCC

```mermaid
flowchart TD
    W(["INSERT / UPDATE / MERGE"]) --> PQ[/"New Immutable Parquet Files"/]
    W --> JSON[("_delta_log/00000N.json<br/>(Add / Remove actions)")]
    JSON -->|"Every 10 commits"| CHK["Checkpoint Parquet File<br/>(Compact state snapshot)"]
    R(["Concurrent Reader"]) -->|"Reads latest committed version"| MVCC["MVCC Snapshot Isolation<br/>(Zero reader/writer blocking)"]
    MVCC --> PQ
```

Delta Lake never modifies Parquet files in place; every write creates new files and atomically appends a numbered JSON commit to `_delta_log/` listing which files were added or logically removed. Every 10 commits (by default), Delta rolls state into a Parquet checkpoint so reads stay fast, while MVCC gives concurrent readers a clean snapshot with Time Travel (`VERSION AS OF`).

---

## 2. Copy-on-Write vs Deletion Vectors (`UPDATE` / `DELETE` / `MERGE`)

```mermaid
flowchart TD
    U(["UPDATE / DELETE 5 rows<br/>in a 1M-row Parquet file"])
    U -->|"Legacy Copy-on-Write"| COW["Rewrites entire Parquet file<br/>(Slow, heavy write amplification)"]
    U -->|"Deletion Vectors (Modern)"| DV["Writes tiny bitmap file marking<br/>5 deleted row offsets (Fast!)"]
    DV -->|"Next OPTIMIZE"| COMP["Physically compacts & drops<br/>deleted rows cleanly"]
```

On large tables, updating or deleting a handful of rows used to trigger slow Copy-on-Write rewrites of the entire Parquet file. Enabling **Deletion Vectors** records deleted row positions in a tiny sidecar bitmap so `MERGE`, `UPDATE`, and `DELETE` finish dramatically faster, deferring physical row removal until the next background compaction (`OPTIMIZE`).

---

## 3. Liquid Clustering vs Partitioning + Z-ORDER

```mermaid
flowchart TD
    L(["Need faster file skipping?"])
    L -->|"Modern default"| LC["Liquid Clustering<br/>(CLUSTER BY col1, col2)"]
    LC --> LCA["Flexible: change keys anytime<br/>No small-file over-partitioning"]
    L -->|"Legacy static tables"| PZ["Partitioning + Z-ORDER<br/>(Hard to change; rewrite needed)"]
    PZ --> PZA["Trap: high-cardinality partition<br/>creates millions of tiny files"]
```

Avoid traditional `PARTITIONED BY` on high-cardinality columns like `CustomerID` or `OrderDate` in medium tables because it fractures storage into thousands of tiny files that kill scan speed. **Liquid Clustering** (`CLUSTER BY`) adapts automatically as data grows and lets you evolve clustering keys later with zero full-table rewrite, making it the default choice for new Delta tables.

---

## 4. `OPTIMIZE` & `VACUUM` Maintenance Lifecycle

```mermaid
flowchart TD
    SMALL[/"Many small Parquet files<br/>(from streaming / merges)"/] --> OPT[["OPTIMIZE<br/>(Bin-packs into ~1 GB files)"]]
    OPT --> OLD[/"Stale unreferenced files<br/>(Still needed for Time Travel)"/]
    OLD --> VAC[["VACUUM<br/>(Default 7-day retention)"]]
    VAC -->|"Safe > 7 days"| DEL["Physically deleted from ADLS<br/>(Saves storage cost)"]
    VAC -->|"Forced 0 hours trap"| CORRUPT["Breaks active readers &<br/>loses Time Travel history!"]
```

Streaming and frequent `MERGE` jobs leave behind tiny files; run `OPTIMIZE` (or enable **Predictive Optimization** on UC managed tables) to bin-pack them into optimal larger files for faster reads. Run `VACUUM` with its default **7-day retention** to purge obsolete files safely—forcing `RETAIN 0 HOURS` risks corrupting active jobs and permanently destroys Time Travel recovery.

---

## 5. UniForm (Read One Table as Delta, Iceberg, or Hudi)

```mermaid
flowchart TD
    DW[["Databricks / Spark Write"]] --> PQ[("Single Set of Parquet Files<br/>in ADLS Gen2")]
    PQ --> DL["_delta_log/ (Delta metadata)"]
    PQ --> IC["metadata.json (Iceberg metadata)"]
    DL --> R1(["Databricks / Fabric / Synapse"])
    IC --> R2(["Snowflake / BigQuery / Trino"])
```

**Delta Universal Format (UniForm)** writes Iceberg-compatible metadata alongside `_delta_log/` every time you write a Delta table, without duplicating a single byte of underlying Parquet data. External engines like Snowflake, BigQuery, or Trino can query your live Gold tables natively as Iceberg while Databricks keeps full Delta write performance and governance.
