# 03 — Compute Clusters, Warehouses & Cost Sizing

Visual-first guide to picking the right Databricks compute type, balancing cost vs latency, and preventing runaway DBU bills. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Choosing the Right Compute Type

Most surprise Databricks bills don't come from bad Spark code — they come from running a workload on the wrong type of compute (like leaving an expensive interactive cluster running overnight for a 5-minute cron job). Different workloads need different startup speeds, concurrency models, and pricing tiers. The decision tree below maps each workload to its best-fit compute type.

```mermaid
flowchart TD
    W(["What are you running?"])
    W -->|"Interactive dev / debugging"| AP["All-Purpose Cluster<br/>(Highest DBU rate; auto-terminate!)"]
    W -->|"Scheduled ETL / prod pipelines"| JB["Job Cluster<br/>(Ephemeral; ~50%+ cheaper than All-Purpose)"]
    W -->|"BI / Power BI / SQL analytics"| SQLW["SQL Warehouse (Serverless / Pro)<br/>(Concurrency + fast cold start)"]
    W -->|"Zero cluster tuning / fast burst"| SL["Serverless Jobs & Notebooks<br/>(Instant start, pay per run)"]
```

**Why this matters in production:** Moving a scheduled ETL pipeline from an **All-Purpose** cluster to a **Job Cluster** is the single easiest cost win on Databricks — often cutting DBUs in half overnight with zero code changes. The catch with **Serverless** is trade-offs on control: you skip the 3–5 minute VM cold start, but you give up custom init scripts, arbitrary VM family picking, and classic VNet peering tweaks (unless configured via Serverless networking policies).

---

## 2. Cluster Architecture & Single-Node vs Multi-Node

A common beginner mistake is spinning up a giant 10-worker cluster and then running Python code that only executes on **one** machine — paying for 10 VMs while 9 sit completely idle. Understanding which job runs on the **Driver** versus the **Workers** keeps you from oversizing the wrong box. The diagram below shows the split and the #1 command that blows up the Driver.

```mermaid
flowchart TD
    DRV["Driver Node<br/>(SparkSession, DAG planner, collect() target)"]
    DRV -->|"Distributes tasks"| W1["Worker 1<br/>(Executors + RAM/Disk cache)"]
    DRV -->|"Distributes tasks"| W2["Worker 2<br/>(Executors + RAM/Disk cache)"]
    DRV -->|"Distributes tasks"| W3["Worker N<br/>(Scales horizontally)"]
    TRAP{{"Anti-Pattern: df.toPandas() / collect()"}} --> DRV
```

**Catch:** Think of the **Driver** as the foreman reading blueprints and the **Workers** as the crew moving bricks — if you run `df.toPandas()` or `.collect()`, you just told the entire crew to dump every brick onto the foreman's desk, crashing the job with `OutOfMemory`. Conversely, if you're only running pandas, API calls, or scikit-learn, pick a **Single-Node** cluster so you don't pay for idle workers sitting around waiting for Spark tasks that never come.

---

## 3. Photon, Spot Instances & Instance Pools

Once you've picked the right cluster type, three hardware levers control your classic-compute bill and wait time: faster C++ execution (**Photon**), cheap spare VMs (**Spot**), and pre-warmed nodes (**Instance Pools**). Each lever fixes a different bottleneck — and each comes with a cost trap if used blindly. The diagram below summarizes when to pull each one.

```mermaid
flowchart TD
    C{{"Cost & Speed Levers"}}
    C -->|"CPU-bound joins / aggs"| PH["Photon Engine (C++ SIMD)<br/>(Higher DBU/hr, often lower TOTAL cost)"]
    C -->|"Fault-tolerant batch workers"| SP["Spot / Preemptible VMs<br/>(Driver on On-Demand; Workers on Spot!)"]
    C -->|"Cut 3-5 min startup lag"| PL["Instance Pools<br/>(Pre-warmed idle VMs — pay VM cost)"]
```

**Why this matters in production:** Don't judge **Photon** by its hourly DBU rate — judge it by **total cost per job**; heavy SQL/Delta joins often finish 2–4× faster and cost *less*, while Python UDF-heavy notebooks fall back to classic Spark and just pay extra for nothing. Same nuance for **Instance Pools**: you skip the Databricks DBU charge while VMs sit idle, **not** the Azure VM bill, so pools only pay off when back-to-back jobs keep them warm.

---

## 4. Guardrails: Autoscaling, Policies & Cost Monitoring

Relying on developers to remember to turn off clusters or pick modest VM sizes fails the moment a workspace scales past five people. Platform teams lock cost limits *before* jobs launch using **Cluster Policies**, then track every dollar afterward through **System Tables**. The flow below shows the end-to-end FinOps loop.

```mermaid
flowchart TD
    ADM(["Platform Admin"]) --> POL["Cluster Policies<br/>(Enforce max workers, auto-terminate, Photon)"]
    POL --> JOB[["Team Clusters / Jobs"]]
    JOB --> TAG["Custom Cost Tags<br/>(env, team, project, pipeline)"]
    TAG --> SYS[("Unity Catalog System Tables<br/>system.billing.usage")]
    SYS --> DASH(["FinOps Chargeback Dashboard<br/>(Catch idle / oversized clusters)"])
```

**Catch:** **Autoscaling** can quietly mask bad code and burn budget if `max_workers` is set too high — a single unoptimized cross-join will happily scale to 30 nodes before you notice. Also remember **`system.billing.usage` is only part of the bill**: it tracks Databricks **DBUs**, *not* the underlying Azure VM, networking, or ADLS storage charges, so true chargeback joins system tables with your Azure Cost Management export.
