# 05 — Error Handling, Monitoring & Alerts

Visual-first guide to building self-healing ADF pipelines: dependency branch logic, retry policies, audit logging, and Log Analytics / Azure Monitor alerts.

---

## 1. Activity Dependencies (Avoid the Silent-Success Trap)

```mermaid
flowchart TD
    A[["Copy Activity"]] -->|"Succeeded (green)"| OK["Update Watermark"]
    A -->|"Failed (red)"| ERR["Log Error / Send Alert"]
    A -->|"Completed (blue)"| CLN["Cleanup Temp File"]
    A -->|"Skipped (gray)"| SKP["Fallback Path"]
    OK --> TRAP{{"Trap: AND condition!<br/>OK -> Join <- ERR never fires!"}}
```

In ADF, multiple arrows entering the same activity behave as an **AND** condition by default—meaning a cleanup step wired to both *Succeeded* and *Failed* outputs will **never run** because one path is always skipped. Wire cleanup or alerting steps to the **`Completed`** output (or split them into an Execute Pipeline wrapper) so downstream steps fire reliably.

---

## 2. Retry Policies & Centralized Audit Logging

```mermaid
flowchart TD
    RUN[["Critical Activity"]] -->|"Network blip / 429 throttle"| RET["Retry Policy<br/>(Count: 2-3 | Interval: 30-60s)"]
    RET -->|"Still fails after retries"| LOG[("Audit Table (Azure SQL)<br/>Pipeline | RunId | ErrorMsg | Timestamp")]
    LOG --> ALERT["Web Activity -> Logic App / Teams<br/>(Actionable failure alert)"]
```

Set conservative **retry policies** (2–3 retries, 30–60s apart) on external APIs, Databricks jobs, and SHIR copies to absorb transient blips without waking on-call engineers. On final failure, call a reusable logging stored procedure or Logic App webhook carrying `@pipeline().RunId` and `@activity(...).Error.message` so operators jump straight to the failing run.

---

## 3. Monitoring & Log Analytics Integration

```mermaid
flowchart TD
    ADF[["ADF Pipeline / Activity / Trigger Runs"]] --> MON["ADF Monitor Tab<br/>(Built-in 45-day retention only!)"]
    ADF -->|"Diagnostic Settings"| LA[("Log Analytics Workspace<br/>(Long-term KQL + cross-service logs)")]
    LA --> ALT["Azure Monitor Alert Rules<br/>(Failed runs / queue spike / SHIR offline)"]
    LA --> BI(["Power BI SLA Dashboard"])
```

ADF's built-in **Monitor** tab retains run history for only **45 days**, which isn't enough for quarterly SLA audits or trend analysis. Stream PipelineRuns, ActivityRuns, and TriggerRuns to a **Log Analytics Workspace** via Diagnostic Settings so you can query history with KQL and fire proactive Azure Monitor alerts—including critical **SHIR offline** alerts.
