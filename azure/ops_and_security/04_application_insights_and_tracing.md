# 04 — Application Insights & Distributed Tracing

Visual-first guide to monitoring **running apps** (FastAPI, Azure Functions, AI agents & RAG APIs) with **Application Insights** and **OpenTelemetry** — seeing exactly which step was slow or failed.

---

## 1. Log Analytics vs Application Insights

People often treat these as two separate unrelated products, when **Application Insights** is really just an **app-focused lens** that writes straight into your **Log Analytics Workspace**. One watches infrastructure and pipelines; the other traces individual user requests line by line.

```mermaid
flowchart LR
    INF["Infra & Pipelines<br/>(ADF, SQL, Key Vault, VMs)"] --> LAW[("Log Analytics Workspace<br/>(Central storage)")]
    APP["App Code<br/>(FastAPI, Functions, AI Agents)"] --> AI["Application Insights<br/>(Requests, Dependencies, Exceptions)"]
    AI -->|"Workspace-based"| LAW
```

**Why this matters in production:** Always create **Workspace-based Application Insights** (the modern default) linked to your central Log Analytics Workspace — that way one single KQL query can correlate a slow FastAPI request with an Azure SQL lock or a `429` throttle.

---

## 2. Distributed Trace Waterfall (Follow One User Request)

When a user says *"the AI chat felt slow today,"* plain server logs can't tell you whether Python stalled, vector search lagged, or the LLM took 6 seconds. **Distributed tracing** pins one `trace_id` across every hop so you see the exact timing breakdown.

```mermaid
sequenceDiagram
    participant U as User Browser
    participant API as FastAPI (/chat/stream)
    participant VDB as AI Search / Vector DB
    participant LLM as LLM Endpoint
    Note over U,LLM: Single trace_id links every span!
    U->>API: POST /chat (Total: 1,450ms)
    API->>VDB: Hybrid query (120ms)
    VDB-->>API: Top 5 chunks
    API->>LLM: Prompt + chunks (TTFT: 280ms, total: 1,250ms)
    LLM-->>API: Streamed answer
```

**Why this matters in production:** Tracking **dependency spans** lets you pinpoint bottlenecks in seconds (e.g., `Vector DB = 120ms` vs `LLM = 1,250ms` tells you prompt size or model choice is the problem — tuning the database won't help). Start triage in the **Performance** tab (sort slowest endpoints) and **Failures** tab (exception stack traces); if App Service / SQL CPU & memory stay pegged alongside slow response times, compare **Scale Up** (bigger SKU) vs **Scale Out** (more instances). For AI apps, attach custom attributes like `model`, `prompt_tokens`, `completion_tokens`, and `cache_hit` to each span.

---

## 3. OpenTelemetry & Cost-Saving Sampling

High-traffic APIs generate millions of trace spans a day — shipping 100% of healthy `200 OK` health checks straight into Application Insights can quietly double your monitoring bill. **OpenTelemetry** standardizes instrumentation (no vendor lock-in) while **sampling** keeps bills sane.

```mermaid
flowchart TD
    CODE["FastAPI / Functions<br/>(OpenTelemetry SDK)"] --> SAMP{{"Sampling Gate"}}
    SAMP -->|"Errors / Slow traces"| KEEP["Keep 100%<br/>(Never drop failures!)"]
    SAMP -->|"Routine 200 OK traffic"| DROP["Sample e.g. 10–25%<br/>(Cuts ingestion bill 4x-10x)"]
    KEEP --> AI[("Application Insights")]
    DROP --> AI
```

**Why this matters in production:** Use **`azure-monitor-opentelemetry`** so switching later to Grafana, LangSmith, or Arize Phoenix only changes an exporter endpoint — zero app rewrites. Always **exclude noisy `/health` and `/ready` probes** or set adaptive sampling so health checks don't eat your daily GB cap.

---

<details>
<summary><strong>Reference: Minimal Python Setup & KQL App Insights Query</strong></summary>

```python
# Minimal FastAPI + Azure Monitor OpenTelemetry setup
# pip install azure-monitor-opentelemetry
from azure.monitor.opentelemetry import configure_azure_monitor
from fastapi import FastAPI

configure_azure_monitor(
    # Reads APPLICATIONINSIGHTS_CONNECTION_STRING from env / Key Vault
)
app = FastAPI()
```

```kql
// Slowest or failed API requests (last 24h)
requests
| where timestamp > ago(24h) and (success == false or duration > 2000)
| project timestamp, name, resultCode, duration, operation_Id
| order by duration desc

// Trace dependency breakdown for one slow request
dependencies
| where operation_Id == "<paste-operation-id>"
| project timestamp, type, target, name, duration, success
| order by timestamp asc
```

</details>
