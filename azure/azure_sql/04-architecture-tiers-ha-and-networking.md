# Azure SQL Architecture, Tiers, HA & Networking — Visual Guide

Visual-first guide to choosing the right Azure SQL deployment model, compute tier, private networking, high availability, disaster recovery, and Fabric Mirroring.

---

## 1. Deployment Models (Single DB vs Pool vs MI vs VM)

Picking the wrong Azure SQL flavor early forces painful migrations later — choosing a Single DB when you actually need SQL Agent jobs or cross-database joins blocks lift-and-shift apps, while picking a VM for a greenfield microservice wastes team time patching Windows and SQL Server. This decision path routes you to the right deployment option based on compatibility and management overhead.

```mermaid
flowchart TD
    REQ(["Need SQL Server in Azure?"]) -->|"Greenfield / 1-to-few DBs (PaaS)"| SDB["Single Database<br/>(Isolated DB, Microsoft patches all)"]
    REQ -->|"Many spiky SaaS tenant DBs"| EP["Elastic Pool<br/>(Share 1 pool of vCores / DTUs)"]
    REQ -->|"Lift-and-shift (SQL Agent, CLR, Cross-DB)"| MI["SQL Managed Instance<br/>(Near 100% SQL Server parity + VNet)"]
    REQ -->|"Custom OS / drivers / 3rd-party tools"| VM["SQL Server on Azure VM<br/>(IaaS — you patch OS & SQL)"]
```

**Catch:** Teams often reach for **SQL Managed Instance (MI)** out of habit, only to hit higher baseline cost and slow VNet provisioning — only choose MI if your app genuinely needs **SQL Server Agent**, **cross-DB queries**, **CLR**, or **DB Mail**. For multi-tenant apps where each customer gets a quiet database with occasional spikes, **Elastic Pools** slash bills by letting idle DBs borrow compute from the shared pool.

---

## 2. Purchasing & Service Tiers (vCore, GP, BC, Hyperscale, Serverless)

Azure SQL pricing can double or stall an app if you pick the wrong service tier — putting a heavy analytical or >4 TB database on General Purpose hits I/O limits, while leaving an idle dev or overnight batch database on Provisioned compute burns money 24/7. The chart below maps workload patterns to the right vCore tier.

```mermaid
flowchart TD
    T(["Choose vCore Service Tier"]) -->|"Standard apps & balanced I/O"| GP["General Purpose (GP)<br/>Remote Azure Storage | Lowest cost"]
    T -->|"Low-latency OLTP & read replica"| BC["Business Critical (BC)<br/>Local SSD + Always On + 1 free read replica"]
    T -->|"100 TB scale & instant snapshots"| HS["Hyperscale<br/>Decoupled storage + fast scale-out readers"]
    T -->|"Intermittent / spiky / dev workloads"| SL["Serverless (GP)<br/>Auto-scales vCores & auto-pauses to $0 compute"]
```

**Why this matters in production:** Always default new projects to **vCore** (not legacy **DTU**), because vCore separates compute from storage, supports **Azure Hybrid Benefit**, and unlocks **Serverless** and **Hyperscale**. Watch the **Serverless** catch: when a paused database wakes up on the first query, the caller hits a ~1-minute cold-start delay, so disable auto-pause for latency-sensitive user apps.

---

## 3. Private Networking, HA/DR & Zero-ETL Fabric Mirroring

Exposing a database endpoint to `0.0.0.0` invites credential attacks, and assuming "cloud means automatically multi-region" leaves you exposed if an entire Azure region goes down. This flow shows how private networking, built-in local HA, cross-region failover, and zero-ETL analytics fit together cleanly.

```mermaid
flowchart TD
    NET(["Client / ADF / App"]) -->|"No public internet"| PE["Private Endpoint (VNet)<br/>+ Entra ID Auth"]
    PE --> PRI[("Primary Azure SQL DB<br/>Zone-Redundant HA + Auto PITR Backups")]
    PRI -->|"Regional DR + Read Scale"| FG["Failover Group / Active Geo-Replication<br/>Auto DNS switchover to Secondary Region"]
    PRI -->|"Zero-ETL CDC Snapshot"| MIR[["Fabric Mirroring -> OneLake<br/>(Near-real-time Delta tables)"]]
```

**Catch:** Do not confuse **Active Geo-Replication** with **Failover Groups** — Geo-Replication gives you a readable secondary in another region, but your apps still have to change connection strings on failover unless you wrap them in a **Failover Group** (which provides a single listener endpoint). Also remember **Zone-Redundant HA** protects against one datacenter failing *within* a region, whereas only **Failover Groups / Geo-Replication** survive an entire region outage.
