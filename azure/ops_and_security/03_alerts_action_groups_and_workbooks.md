# 03 — Alerts, Action Groups & Dashboards

Visual-first guide to turning silent logs and metrics into timely, non-noisy alerts across ADF, SQL, Databricks, and AI apps.

---

## 1. Choosing the Right Alert Type

Azure Monitor gives you three alert triggers so you don't waste money running heavy KQL queries when a simple number check works better. Picking the right type keeps alerts fast, cheap, and accurate.

```mermaid
flowchart TD
    Q{{"What are you watching?"}}
    Q -->|"Numeric threshold (CPU, DTU, 429)"| M["Metric Alert<br/>(Fastest, near real-time)"]
    Q -->|"Specific error text / failed rows"| L["Log Search Alert (KQL)<br/>(Runs on schedule: e.g. every 5m)"]
    Q -->|"Someone deleted / changed a resource"| A["Activity Log Alert<br/>(Control-plane audit events, free)"]
```

**Why this matters in production:** Use **Metric Alerts** for instant spikes (SHIR offline, SQL DTU > 90%, HTTP 429 bursts), **Log Search Alerts** when you need rich context from KQL (like exact `PipelineName` + `ErrorMessage`), and **Activity Log Alerts** to catch manual changes inside Prod resource groups.

---

## 2. Alert Rule → Action Group (How Notifications Fire)

An Alert Rule only decides *when* something is wrong — it doesn't know *who* to message. **Action Groups** are reusable notification lists so ten pipelines share one Teams/email/webhook target instead of repeating addresses everywhere.

```mermaid
flowchart LR
    ALT["Alert Rule Triggers<br/>(Severity 0-4)"] --> AG["Action Group<br/>(Reusable target list)"]
    AG --> E["Email / SMS / Push"]
    AG --> T["Logic App -> Teams / Slack"]
    AG --> W["Webhook -> PagerDuty / ITSM Ticket"]
```

**Why this matters in production:** Separate **Severity** cleanly — send `Sev 0/1` (Prod pipeline SLA breach, outage) to PagerDuty/on-call, and route `Sev 3` warnings (retry recovered, non-critical dev failure) to a quiet Teams channel or daily digest so engineers don't mute alerts from fatigue.

---

## 3. Stopping Alert Storms & Tracking SLAs

During a brief network outage, 30 pipelines failing at once can blast 300 identical emails into your inbox — hiding the real root cause. Combining **alert processing rules** (mute during planned maintenance) with one clean **Workbook** keeps operations calm.

```mermaid
flowchart TD
    INC["30 Failures Fire"] --> SUP["Alert Processing Rule<br/>(Suppress during maintenance window)"]
    SUP --> DED["Group / Deduplicate<br/>(Smart Alert Grouping)"]
    DED --> DASH["Azure Workbook / Power BI<br/>(Daily SLA, latency & failure trends)"]
```

**Why this matters in production:** Set up **Alert Processing Rules** for planned weekend patching so on-call doesn't wake up for expected restarts. Remember dashboards (**Workbooks** / Power BI) are for *trends and morning reviews*; **Action Groups** are for *things that need action right now* (and can also invoke an **Azure Function** for automated remediation or ticket enrichment). Share custom Azure Dashboards via **Dashboard RBAC** (`Reader` on the shared dashboard resource) instead of granting Subscription-level access.
