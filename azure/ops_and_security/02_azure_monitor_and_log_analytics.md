# 02 — Azure Monitor, Diagnostic Settings & Log Analytics

Visual-first guide to capturing logs before cloud services wipe them, routing telemetry into **Log Analytics**, and querying failures quickly with **KQL**.

---

## 1. Metrics vs Logs (Two Telemetry Types)

Azure Monitor collects two completely different kinds of data: tiny **numbers over time** (**Metrics**) and detailed **event rows** (**Logs**). Mixing them up makes you either miss exact error messages or overpay to store verbose logs you didn't need.

```mermaid
flowchart TD
    SRC["Azure Resources<br/>(ADF, SQL, Databricks, ADLS, Apps)"] --> MET["Metrics (Numbers)<br/>CPU %, DTU %, queue depth, HTTP 429 count<br/>Fast, cheap, 93-day retention"]
    SRC --> LOG["Logs (JSON Rows)<br/>Activity runs, SQL audits, error messages<br/>Rich detail, query via KQL"]
```

**Why this matters in production:** Use **Metrics** for fast health checks and real-time spike charts (e.g., `DTU > 90%` or `Failed Pipeline Runs > 0`). Use **Logs** when you actually need to investigate *why* something broke — which table failed, which IP got blocked, or what SQL error message fired.

---

## 2. Diagnostic Settings → Log Analytics (Beat the 45-Day Wipe)

Many Azure services only keep run history briefly inside their own portal tab (for example, ADF's Monitor tab deletes runs after **45 days**). **Diagnostic Settings** copy those logs automatically to a central store on day one so audits and cross-service debugging work months later.

```mermaid
flowchart TD
    RES["ADF / SQL / Key Vault / Databricks"] --> DS["Diagnostic Setting<br/>(Choose log categories)"]
    DS -->|"Hot queries & alerts"| LAW[("Log Analytics Workspace<br/>(Query with KQL)")]
    DS -->|"Cheap long-term compliance"| ADLS[("ADLS Storage Account<br/>(Archive tier, years)")]
    DS -->|"Live streaming"| EH["Event Hub<br/>(SIEM / Splunk / Sentinel)"]
```

**Why this matters in production:** Turn on Diagnostic Settings **before** an outage — Log Analytics never backfills past logs. To control surprise bills, send noisy verbose logs (like high-frequency `ForEach` activity rows) to cheap **ADLS Archive** or shorten hot interactive retention (30–90 days) in Log Analytics.

---

## 3. Basic KQL Pipeline (How Every Log Query Reads)

You don't need to memorize all of KQL (Kusto Query Language) for Data Engineering — almost every troubleshooting query follows the same 4-line top-to-bottom pipe (`|`) flow. Think of `|` as chaining clean steps: pick table → filter time/status → group or sort → show columns.

```mermaid
flowchart LR
    T["1. Table<br/>ADFPipelineRun"] --> W["2. where<br/>TimeGenerated > ago(24h)<br/>and Status == 'Failed'"]
    W --> S["3. summarize / project<br/>Count by PipelineName<br/>or pick ErrorMessage"]
    S --> O["4. order by<br/>desc | take 20"]
```

**Why this matters in production:** Always put **`where TimeGenerated > ago(...)`** first — scanning a 90-day Log Analytics workspace without a time filter makes queries slow and drives up query/scan limits. Once a KQL query catches a real bug, you can save it straight into an **Alert Rule** or **Workbook** in two clicks.

---

<details>
<summary><strong>Reference: 5 Copy-Pasteable KQL Queries for DE & AI</strong></summary>

```kql
// 1. Failed ADF pipeline runs (last 24 hours)
ADFPipelineRun
| where TimeGenerated > ago(24h) and Status == "Failed"
| project TimeGenerated, PipelineName, RunId, Message
| order by TimeGenerated desc

// 2. Exact failed activity & error message inside ADF
ADFActivityRun
| where TimeGenerated > ago(24h) and Status == "Failed"
| project TimeGenerated, PipelineName, ActivityName, ActivityType, ErrorMessage
| order by TimeGenerated desc

// 3. Failure count grouped by pipeline (last 7 days)
ADFPipelineRun
| where TimeGenerated > ago(7d) and Status == "Failed"
| summarize FailCount = count() by PipelineName
| order by FailCount desc

// 4. Azure SQL blocked / failed audit events
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.SQL" and Category == "Errors"
| where TimeGenerated > ago(24h)
| project TimeGenerated, Resource, Message

// 5. Key Vault 403 / access denied checks
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT" and ResultSignature == "Forbidden"
| where TimeGenerated > ago(24h)
| project TimeGenerated, OperationName, CallerIPAddress, id_s
```

</details>
