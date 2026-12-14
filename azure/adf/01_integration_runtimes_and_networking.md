# 01 — Integration Runtimes & Networking

Visual-first guide to ADF compute & network engines: Azure IR, Managed VNet with Private Endpoints, Self-Hosted IR (SHIR) high availability, and passwordless Key Vault auth.

---

## 1. Choosing the Right Integration Runtime (IR)

Azure Data Factory itself is just an **orchestrator** — it schedules jobs and tracks logs, but it can't read a single byte until you give it a worker engine inside the right network. Picking the wrong engine either leaves your private database unreachable or forces unnecessary VM maintenance. The flow below helps you match each source location to the right **Integration Runtime**.

```mermaid
flowchart TD
    SRC(["Where does the source live?"])
    SRC -->|"Public cloud / SaaS / ADLS"| AIR[["Azure IR<br/>(Serverless, elastic DIUs)"]]
    SRC -->|"Azure PaaS with Private Link"| MVR[["Azure IR + Managed VNet<br/>(Private Endpoints)"]]
    SRC -->|"On-prem / private VM / firewall"| SHIR[["Self-Hosted IR (SHIR)<br/>(Installed on Windows VM)"]]
    AIR --> SINK[("ADLS Gen2 / Azure SQL / Synapse")]
    MVR --> SINK
    SHIR --> SINK
```

**Why this matters in production:** Think of the IR like a **delivery truck** — **Azure IR** uses Microsoft's elastic highway fleet with zero patching, while **SHIR** is a truck parked *inside* your gated factory so it can reach on-prem SQL Server directly. The non-obvious trade-off is cold-start vs. cost: **Managed VNet** keeps traffic strictly on Microsoft's private backbone, but each job waits a few minutes to spin up isolated compute unless you enable TTL (keeping it warm, which bills continuously).

---

## 2. How SHIR Connects Without Inbound Firewall Holes

Most corporate security teams flatly refuse to open inbound firewall ports so a cloud service can reach inside the data center. If ADF tried to *push* commands directly to your on-prem SQL Server, the firewall would block it immediately. The sequence below shows how **SHIR** flips that direction so data moves without exposing your network.

```mermaid
sequenceDiagram
    participant SQL as On-Prem SQL Server
    participant SHIR as SHIR VM (Inside Corp Net)
    participant ADF as Azure Data Factory
    participant ADLS as ADLS Gen2
    ADF->>SHIR: Queued job (polled outbound over HTTPS 443)
    SHIR->>SQL: Read rows locally inside private network
    SQL-->>SHIR: Return data batch
    SHIR->>ADLS: Upload encrypted over TLS (outbound 443)
```

**Catch:** Even though ADF shows a "running" job, ADF never *reaches in* — the SHIR VM simply **polls outbound over HTTPS (port 443)** like a browser checking for new mail. The big hidden bottleneck is the SHIR VM itself: because bytes stream *directly* from your SHIR machine to ADLS Gen2 (not through the ADF control plane), an under-sized VM CPU or corporate proxy can silently throttle your entire cloud migration.

---

## 3. SHIR High Availability & Shared IR Pattern

A single Windows VM running SHIR is a ticking clock: the moment Windows Update reboots it or the box runs out of memory, every on-prem pipeline stops dead. On top of that, letting every team spin up its own separate SHIR multiplies patching, firewall approvals, and VM spend. The pattern below shows how to cluster nodes for resilience and share one gateway across multiple factories.

```mermaid
flowchart TD
    ADF1[["ADF Dev / Prod"]] -->|"Linked SHIR"| SHIR["Shared Logical SHIR"]
    ADF2[["Other Team ADF"]] -->|"Linked SHIR"| SHIR
    SHIR --> N1["Node 1 (Active VM)"]
    SHIR --> N2["Node 2 (Active VM)"]
    SHIR --> N3["Node 3 (Max 4 nodes)"]
```

**Why this matters in production:** Grouping **2–4 Windows VMs** into one logical SHIR gives you active-active failover — if one VM drops for patching, the remaining nodes keep draining the queue. The subtle catch is **noisy neighbors**: because Linked SHIR shares the same physical CPU and RAM across Dev, Prod, and other teams, a heavy ad-hoc Dev backfill can starve critical Prod jobs unless you separate Prod onto its own dedicated cluster or cap concurrent jobs.

---

## 4. Passwordless Auth: Managed Identity + Key Vault

Hardcoding connection strings or passwords inside ADF Linked Services means secrets end up baked into Git JSON files and break the instant someone rotates a password. Worse, manually swapping credentials across Dev, UAT, and Prod is a classic source of production outages. The flow below shows how to eliminate secrets for Azure services and safely isolate the legacy passwords you still have to keep.

```mermaid
flowchart TD
    ADF[["ADF System-Assigned<br/>Managed Identity"]] -->|"Native Azure source"| AZ[("ADLS Gen2 / Azure SQL<br/>(RBAC, zero secrets)")]
    ADF -->|"Third-party / on-prem secret"| KV[("Azure Key Vault<br/>(Get / List secret)")]
    KV -->|"Fetched at runtime"| LS["Linked Service Connection"]
```

**Catch:** Treat **Managed Identity** as your default for every Azure-to-Azure connection — ADF proves who it is via Entra ID, so there is literally no password to rotate or leak. For on-prem or third-party secrets stored in **Key Vault**, remember that a secret rotation doesn't require any pipeline change *except* one trap: when promoting Dev → Prod via ARM templates, make sure the **Key Vault URL** is parameterized per environment, or Prod ADF will silently try to read Dev secrets (and fail with 403).
