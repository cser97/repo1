# 02 — Data Platform Agents & Real MCP Use Cases

> **Where we are (Step 2 of 2):** Now that you know **Rules, Skills, MCP & Subagents** (`01`), here's how engineers actually connect **VS Code / GitHub Copilot / Antigravity** to **Databricks, Azure SQL, GitHub & Power BI** — safely, without letting an agent wipe production.

---

## 1. Real IDE-to-Data-Platform Flow

Instead of bouncing between 5 browser portals to debug a broken pipeline, you ask one question inside VS Code and the agent pulls live metadata via MCP servers.

```mermaid
flowchart LR
    DEV(["You in VS Code / Chat"]) --> IDE["Coding Agent<br/>(Copilot / Antigravity / Claude Code)"]
    IDE --> G["GitHub MCP<br/>(PRs, YAML, commits)"]
    IDE --> DBX["Databricks MCP<br/>(Unity Catalog, jobs, SQL)"]
    IDE --> SQL["Azure SQL MCP<br/>(Schemas, EXPLAIN, queries)"]
    IDE --> OUT(["Root cause + Draft PR"])
```

**Why this changes daily work:** The agent joins context across tools — e.g., reads a failing **Databricks job error**, checks the **Azure SQL target table schema**, spots a column mismatch, and opens a **GitHub draft PR** with the fix for your review.

---

## 2. High-Value Data Engineering Agent Workflows

| Daily Headache | What the Agent Does Automatically | Human Approval Gate |
| :--- | :--- | :--- |
| **Pipeline failure triage** | Pulls job logs → compares source vs target schema → summarizes root cause | You approve the fix |
| **SQL / Spark tuning** | Inspects query plan (`EXPLAIN`), indexes, or skew → suggests rewrite + benchmark | You run/review on dev |
| **PR & CI/CD review** | Checks YAML, secrets, drift, naming rules & missing tests before merge | Human merges PR |
| **Docs & lineage maps** | Reads repo tables + SQL → generates accurate Mermaid / SVG lineage diagram | You verify & commit |
| **Data quality checks** | Writes Great Expectations / SQL reconciliation checks for a new Bronze→Gold table | You review thresholds |

---

## 3. Mandatory Safety Boundaries (Read-Only First!)

Giving an autonomous loop direct `DROP TABLE` or `prod` write credentials is asking for an outage. Treat agent permissions like a brand-new intern on Day 1.

```mermaid
flowchart TD
    ACT["Agent Wants to Run Action"] --> CHK{{"Risk Level?"}}
    CHK -->|"Read metadata / SELECT / Logs"| AUTO["Allow (Read-Only SP / Role)"]
    CHK -->|"Dev edit / Draft PR / Branch"| REV["Run in Dev + Human Review"]
    CHK -->|"Prod DDL / DELETE / Access Grant"| STOP["BLOCK or Explicit Human Approval"]
```

**3 golden rules in production:**
1. **Least-privilege MCP login:** Use a **read-only** role (`db_datareader` / read-only Unity Catalog grant) by default.
2. **Row & cost caps:** Force `LIMIT` / `TOP 100` and query timeouts so a looping agent can't burn your SQL/warehouse budget.
3. **Audit trail + human-in-the-loop:** Log every tool call (who, what query, when) and require human click-to-approve for writes, deploys, or production PR merges.

> **Tip:** Never paste raw database passwords or API keys into prompts, `AGENTS.md`, or `SKILL.md` — MCP servers should read credentials from environment variables or a secret vault (Key Vault / Secret Manager).
