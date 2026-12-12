# 03 — Compute Clusters, Warehouses & Cost Sizing

Visual-first guide to picking the right Databricks compute type, balancing cost vs latency, and preventing runaway DBU bills. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Choosing the Right Compute Type

```mermaid
flowchart TD
    W(["What are you running?"])
    W -->|"Interactive dev / debugging"| AP["All-Purpose Cluster<br/>(Highest DBU rate; auto-terminate!)"]
    W -->|"Scheduled ETL / prod pipelines"| JB["Job Cluster<br/>(Ephemeral; ~50%+ cheaper than All-Purpose)"]
    W -->|"BI / Power BI / SQL analytics"| SQLW["SQL Warehouse (Serverless / Pro)<br/>(Concurrency + fast cold start)"]
    W -->|"Zero cluster tuning / fast burst"| SL["Serverless Jobs & Notebooks<br/>(Instant start, pay per run)"]
```

Never schedule production pipelines on an **All-Purpose** interactive cluster—you pay significantly higher DBU rates and risk paying for idle uptime between runs. Switch production jobs to **Job Clusters** (spun up only for the run) or **Serverless Compute** for instant startup, and point BI tools like Power BI strictly at **SQL Warehouses**.

---

## 2. Cluster Architecture & Single-Node vs Multi-Node

```mermaid
flowchart TD
    DRV["Driver Node<br/>(SparkSession, DAG planner, collect() target)"]
    DRV -->|"Distributes tasks"| W1["Worker 1<br/>(Executors + RAM/Disk cache)"]
    DRV -->|"Distributes tasks"| W2["Worker 2<br/>(Executors + RAM/Disk cache)"]
    DRV -->|"Distributes tasks"| W3["Worker N<br/>(Scales horizontally)"]
    TRAP{{"Anti-Pattern: df.toPandas() / collect()"}} --> DRV
```

The **Driver** coordinates the DAG plan and holds metadata while **Workers** process partitions in parallel; sizing the Driver for massive memory wastes money unless you mistakenly collect huge DataFrames back to it. Use **Single-Node** clusters for lightweight pandas/API/ML scripts that don't use Spark distribution, and scale horizontally with more workers only for true parallel ETL.

---

## 3. Photon, Spot Instances & Instance Pools

```mermaid
flowchart TD
    C{{"Cost & Speed Levers"}}
    C -->|"CPU-bound joins / aggs"| PH["Photon Engine (C++ SIMD)<br/>(Higher DBU/hr, often lower TOTAL cost)"]
    C -->|"Fault-tolerant batch workers"| SP["Spot / Preemptible VMs<br/>(Driver on On-Demand; Workers on Spot!)"]
    C -->|"Cut 3-5 min startup lag"| PL["Instance Pools<br/>(Pre-warmed idle VMs — pay VM cost)"]
```

**Photon** charges more DBUs per hour but frequently cuts total job cost by finishing heavy SQL/DataFrame joins 2–4× faster. Put **Workers** on Spot VMs to save up to 60–80% on compute while keeping the **Driver on On-Demand** so an eviction never kills the entire job mid-run.

---

## 4. Guardrails: Autoscaling, Policies & Cost Monitoring

```mermaid
flowchart TD
    ADM(["Platform Admin"]) --> POL["Cluster Policies<br/>(Enforce max workers, auto-terminate, Photon)"]
    POL --> JOB[["Team Clusters / Jobs"]]
    JOB --> TAG["Custom Cost Tags<br/>(env, team, project, pipeline)"]
    TAG --> SYS[("Unity Catalog System Tables<br/>system.billing.usage")]
    SYS --> DASH(["FinOps Chargeback Dashboard<br/>(Catch idle / oversized clusters)"])
```

Unconstrained workspaces bleed budget through forgotten idle clusters and oversized drivers; enforce **Cluster Policies** to cap max workers, require short auto-termination (10–20 min), and lock approved runtimes. Tag every job by team/project and query **`system.billing.usage`** to build FinOps chargeback alerts before month-end surprises arrive.
