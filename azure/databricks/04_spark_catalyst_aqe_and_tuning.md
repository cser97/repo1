# 04 — Spark Catalyst, AQE & Performance Tuning

Visual-first guide to how Spark compiles and runs queries, spotting bottlenecks in the Spark UI, fixing skew/spills/OOMs, and choosing the right join strategy. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Execution Hierarchy (Job → Stage → Task) & Shuffles

When a Spark pipeline suddenly jumps from 2 minutes to 40 minutes, throwing more workers at it rarely helps until you know *where* Spark had to move data across the network. Spark splits every query into a strict **Job → Stage → Task** hierarchy, and stage boundaries mark the exact spots where expensive shuffles happen. The flow below traces how an action gets compiled and executed.

```mermaid
flowchart TD
    Q(["Action (write / count / collect)"]) --> CAT["Catalyst Optimizer<br/>(Filter pushdown + column pruning)"]
    CAT --> JOB["Spark Job"]
    JOB --> S1["Stage 1 (Narrow ops)<br/>select / filter / map"]
    S1 -->|"SHUFFLE (network + disk!)"| S2["Stage 2 (Wide ops)<br/>join / groupBy / orderBy"]
    S2 --> T["Tasks (1 task per partition)"]
```

**Why this matters in production:** Because Spark is **lazy**, nothing actually runs until an action (`write`, `count`, `collect`) triggers **Catalyst** to reorder your filters and drop unused columns *before* reading Parquet. The catch: **every extra stage usually means another shuffle** (writing temp files to disk and shipping them across the network), so filtering early and avoiding unnecessary `distinct()`/`repartition()` calls cuts runtime far more than buying bigger VMs.

---

## 2. Adaptive Query Execution (AQE) Runtime Optimizations

Spark's planner has to guess how many rows will survive a `WHERE` filter or join *before* it runs the query — and stale table stats make those guesses wildly wrong. **AQE** fixes that by pausing between stages, measuring the *real* shuffle sizes, and rewriting the rest of the plan on the fly. The diagram below shows the three automatic rescues AQE performs.

```mermaid
flowchart TD
    AQE{{"AQE (Enabled by default in DBR)<br/>Checks real shuffle stats at runtime"}}
    AQE -->|"Many tiny partitions"| CO["1. Coalesce Shuffle Partitions<br/>(Merges small files -> fewer tasks)"]
    AQE -->|"1 side turns out small"| BJ["2. Dynamic Broadcast Join<br/>(SortMerge -> BroadcastHashJoin)"]
    AQE -->|"1 key has 80% of rows"| SK["3. Skew Join Optimization<br/>(Auto-splits giant partition)"]
```

**Catch:** AQE is on by default in modern Databricks Runtimes, *but* it only works on **shuffle boundaries** — it can't save you from a badly written Python UDF or a cross-join with zero keys. Also watch out for the classic override trap: hardcoding a fixed `spark.sql.shuffle.partitions` value or manually calling `.repartition()` before a join can keep AQE from coalescing or balancing partitions cleanly.

---

## 3. Join Strategies & Dynamic Partition Pruning (DPP)

Joins are the #1 reason Spark jobs shuffle terabytes across the network, and picking the wrong join strategy can make the exact same query **10× slower**. Depending on how big each side is, Spark either ships the small table to every worker or shuffles and sorts both sides together. The flow below maps table sizes to the join strategy Spark picks.

```mermaid
flowchart TD
    J(["Joining Table A and Table B"])
    J -->|"Small Dim (< 10–100 MB)"| B["Broadcast Hash Join (BHJ)<br/>(No shuffle; copy small table to workers)"]
    J -->|"Both tables large"| S["Sort-Merge Join (SMJ)<br/>(Shuffle & sort both tables by key)"]
    J -->|"Large Fact + filtered Dim"| DPP["Dynamic Partition Pruning (DPP)<br/>(Skips irrelevant Fact partitions)"]
```

**Why this matters in production:** Think of **Broadcast Hash Join** as handing every worker a pocket cheat sheet of the small table so they never have to walk across the room to ask about a key. The catch is memory: forcing a `broadcast()` hint on a table that silently grows past a few hundred MB will crash the **Driver** and every **Executor** with `OutOfMemory` — and remember **DPP** only skips Fact data if your Fact table is actually partitioned/clustered on the join key.

---

## 4. Diagnosing Slow Jobs: Spill, Skew & OOM Fixes

When a Spark job crawls or crashes, guessing fixes blindly wastes hours of cluster spend. The **Spark UI** almost always hands you one of four clear symptoms that point straight to the root cause. Use the lookup flow below to match what you see in the UI to the right fix.

```mermaid
flowchart TD
    SYM(["Spark UI Symptom"])
    SYM -->|"Disk Spill > 0 GB"| SP["Fix: Bigger RAM workers, filter earlier,<br/>avoid wide explode() before join"]
    SYM -->|"99/100 tasks done; 1 hangs"| SK["Fix: AQE skew join, handle NULL keys,<br/>or salt hot join key"]
    SYM -->|"Driver OutOfMemory"| DR["Fix: Remove .collect() / .toPandas();<br/>write directly with Spark"]
    SYM -->|"Millions of tiny files"| TF["Fix: Run OPTIMIZE / Liquid Clustering;<br/>coalesce() before write"]
```

**Catch:** **"99/100 tasks finished and 1 is stuck"** is almost never a broken VM — it is usually **data skew** where millions of `NULL`, empty string, or default `-1` keys all landed on the exact same worker. Filter out or split `NULL` keys *before* the join, and fix **Disk Spill** before scaling out blindly (writing spilled partitions to local SSD is often 10–50× slower than keeping them in RAM).
