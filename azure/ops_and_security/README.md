# Azure Ops, Monitoring & Security (`ops_and_security/`)

Visual-first, cross-cutting guide covering the **15–20% of Azure platform ops** every Data Engineer & Applied AI Engineer actually needs in production — Entra ID / RBAC, Azure Monitor, Log Analytics / KQL, Alerts, and Application Insights.

## Learning Path

1. [RBAC, Entra ID & Managed Identities](01_rbac_entra_id_and_managed_identities.md) — 3 identity types, scope inheritance, Control vs Data Plane (`Contributor` 403 trap), role cheat sheet.
2. [Azure Monitor, Diagnostic Settings & Log Analytics](02_azure_monitor_and_log_analytics.md) — Metrics vs Logs, escaping ADF's 45-day wipe, basic KQL pipeline + 5 DE queries.
3. [Alerts, Action Groups & Dashboards](03_alerts_action_groups_and_workbooks.md) — Metric vs Log vs Activity alerts, Severity/Action Groups, suppression & Workbooks.
4. [Application Insights & Distributed Tracing](04_application_insights_and_tracing.md) — Workspace-based App Insights, request/dependency waterfall, OpenTelemetry & sampling.

> For the end-to-end Portal → Private Endpoint → SQL security walkthrough, see [`../azure_high_level_architecture.md`](../azure_high_level_architecture.md).
