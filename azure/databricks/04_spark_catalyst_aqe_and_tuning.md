# 04 — Spark Catalyst, AQE & Performance Tuning

Visual-first guide to how Spark compiles and runs queries, spotting bottlenecks in the Spark UI, fixing skew/spills/OOMs, and choosing the right join strategy. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Execution Hierarchy (Job → Stage → Task) & Shuffles

```mermaid
flowchart TD
    Q(["Action (write / count / collect)"]) --> CAT["Catalyst Optimizer<br/>(Filter pushdown + column pruning)"]
    CAT --> JOB["Spark Job"]
    JOB --> S1["Stage 1 (Narrow ops)<br/>select / filter / map"]
    S1 -->|"SHUFFLE (network + disk!)"| S2["Stage 2 (Wide ops)<br/>join / groupBy / orderBy"]
    S2 --> T["Tasks (1 task per partition)"]
```

Spark evaluates transformations lazily until an **action** triggers execution, allowing Catalyst to push filters down to Parquet and skip unused columns before reading disk. Narrow transformations stay inside one stage, while wide transformations (`join`, `groupBy`, `distinct`, `repartition`) trigger expensive **shuffles** across the network—the #1 source of slow pipelines.

---

## 2. Adaptive Query Execution (AQE) Runtime Optimizations

```mermaid
flowchart TD
    AQE{{"AQE (Enabled by default in DBR)<br/>Checks real shuffle stats at runtime"}}
    AQE -->|"Many tiny partitions"| CO["1. Coalesce Shuffle Partitions<br/>(Merges small files -> fewer tasks)"]
    AQE -->|"1 side turns out small"| BJ["2. Dynamic Broadcast Join<br/>(SortMerge -> BroadcastHashJoin)"]
    AQE -->|"1 key has 80% of rows"| SK["3. Skew Join Optimization<br/>(Auto-splits giant partition)"]
```

Static Spark plans often guess row counts wrong after filters or joins; **AQE** pauses between stages to inspect real data sizes and adapt the physical plan on the fly. It automatically merges tiny shuffle partitions, converts SortMerge joins to fast Broadcast joins when one side shrinks below the threshold, and splits skewed partitions to prevent single-task stragglers.

---

## 3. Join Strategies & Dynamic Partition Pruning (DPP)

```mermaid
flowchart TD
    J(["Joining Table A and Table B"])
    J -->|"Small Dim (< 10–100 MB)"| B["Broadcast Hash Join (BHJ)<br/>(No shuffle; copy small table to workers)"]
    J -->|"Both tables large"| S["Sort-Merge Join (SMJ)<br/>(Shuffle & sort both tables by key)"]
    J -->|"Large Fact + filtered Dim"| DPP["Dynamic Partition Pruning (DPP)<br/>(Skips irrelevant Fact partitions)"]
```

**Broadcast Hash Join** eliminates shuffles entirely by sending a small dimension table to every executor—always verify `NULL` keys or skewed IDs don't bloat the broadcast table and trigger Driver OOM. When joining two massive tables, Spark falls back to **Sort-Merge Join**, while **Dynamic Partition Pruning** reads the filtered dimension keys first to skip unneeded Fact partitions.

---

## 4. Diagnosing Slow Jobs: Spill, Skew & OOM Fixes

```mermaid
flowchart TD
    SYM(["Spark UI Symptom"])
    SYM -->|"Disk Spill > 0 GB"| SP["Fix: Bigger RAM workers, filter earlier,<br/>avoid wide explode() before join"]
    SYM -->|"99/100 tasks done; 1 hangs"| SK["Fix: AQE skew join, handle NULL keys,<br/>or salt hot join key"]
    SYM -->|"Driver OutOfMemory"| DR["Fix: Remove .collect() / .toPandas();<br/>write directly with Spark"]
    SYM -->|"Millions of tiny files"| TF["Fix: Run OPTIMIZE / Liquid Clustering;<br/>coalesce() before write"]
```

Always check the **Spark UI** before blindly throwing larger clusters at a slow job: **Spill (Disk)** means executors ran out of RAM during a shuffle/sort, and a single straggler task signals **data skew** (often caused by `NULL` or default `-1` join keys). Remove `.collect()`/`.toPandas()` on large DataFrames immediately to protect the Driver from crashing with OOM.
