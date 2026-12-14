# 05 — Error Handling, Monitoring & Alerts

Visual-first guide to building self-healing ADF pipelines: dependency branch logic, retry policies, audit logging, and Log Analytics / Azure Monitor alerts.

---

## 1. Activity Dependencies (Avoid the Silent-Success Trap)

Every engineer eventually wires both a *Succeeded* and a *Failed* branch into a single cleanup or notification step — expecting it to run either way. In ADF, that step silently sits **unexecuted forever**, leaving temp files behind or hiding real outages. The diagram below lays out the four dependency paths and flags the exact **AND-join** trap that catches teams off guard.

```mermaid
flowchart TD
    A[["Copy Activity"]] -->|"Succeeded (green)"| OK["Update Watermark"]
    A -->|"Failed (red)"| ERR["Log Error / Send Alert"]
    A -->|"Completed (blue)"| CLN["Cleanup Temp File"]
    A -->|"Skipped (gray)"| SKP["Fallback Path"]
    OK --> TRAP{{"Trap: AND condition!<br/>OK -> Join <- ERR never fires!"}}
```

**Catch:** Multiple arrows pointing into the same activity in ADF act like an **AND** gate, not an OR gate — since `OK` and `ERR` can never both succeed in one run, a shared downstream box never fires. Always hang always-run cleanup off the **`Completed` (blue)** edge instead. One more gotcha: if you handle a failure with an `ERR` branch and that error-logging activity *succeeds*, ADF can mark the overall pipeline run as **Succeeded** unless you explicitly raise a failure afterward.

---

## 2. Retry Policies & Centralized Audit Logging

Paging an on-call engineer at 3:00 AM for a 2-second network blip or an API `429` throttle burns out the team fast. Yet simply swallowing errors makes it impossible to debug real failures across dozens of pipelines the next morning. The flow below absorbs brief hiccups automatically and routes only *real* failures into a structured audit log and alert.

```mermaid
flowchart TD
    RUN[["Critical Activity"]] -->|"Network blip / 429 throttle"| RET["Retry Policy<br/>(Count: 2-3 | Interval: 30-60s)"]
    RET -->|"Still fails after retries"| LOG[("Audit Table (Azure SQL)<br/>Pipeline | RunId | ErrorMsg | Timestamp")]
    LOG --> ALERT["Web Activity -> Logic App / Teams<br/>(Actionable failure alert)"]
```

**Why this matters in production:** Keep retries modest (2–3 attempts, 30–60s apart) — aggressively retrying a broken SQL password or bad schema just delays the alert and wastes compute. Note that ADF retry policies apply cleanly to **non-idempotent traps** only if your step is safe to re-run (an append-only Stored Procedure or API POST can duplicate data on retry!), and always pass `@pipeline().RunId` plus `@activity(...).Error.message` into the alert so responders skip hunting through UI logs.

---

## 3. Monitoring & Log Analytics Integration

ADF's built-in **Monitor** tab is great while you're debugging yesterday's run, but it quietly wipes history after **45 days**. When an audit asks why an SLA slipped last quarter — or you need a single alert across 10 factories plus SHIR health — the built-in tab leaves you blind. The flow below exports run telemetry so you own both long-term history and proactive alerting.

```mermaid
flowchart TD
    ADF[["ADF Pipeline / Activity / Trigger Runs"]] --> MON["ADF Monitor Tab<br/>(Built-in 45-day retention only!)"]
    ADF -->|"Diagnostic Settings"| LA[("Log Analytics Workspace<br/>(Long-term KQL + cross-service logs)")]
    LA --> ALT["Azure Monitor Alert Rules<br/>(Failed runs / queue spike / SHIR offline)"]
    LA --> BI(["Power BI SLA Dashboard"])
```

**Catch:** Turn on **Diagnostic Settings** on day one because Log Analytics does *not* backfill past ADF runs — if you wait until an incident happens, those older logs are already gone. Keep an eye on ingestion cost, though: high-frequency `ForEach` loops running every minute generate huge `ActivityRuns` log volumes, so route verbose activity logs to lower-cost archival storage or tune retention windows in Log Analytics instead of keeping everything hot forever.
