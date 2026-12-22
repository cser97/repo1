# Visual Architecture Flows & Enterprise Notes

Central hub for **short visual flows (HTML/SVG/Mermaid diagrams), engine internals, concepts, and copy-pasteable syntaxes** (including `python/`, `sql/`, `azure/`, `ai_engineering/`, `ai_agents/`, and `apis/`). `repo2` holds `agents/`, `devops/`, `gemini/`, and `voice_companion_agent/`.

- **Visual Standard**: Powered by [`.agents/skills/mermaid-visual-learning/SKILL.md`](.agents/skills/mermaid-visual-learning/SKILL.md) (see [`mermaid_visuals_showcase.md`](mermaid_visuals_showcase.md) for all 18 supported diagram types) and [`.agents/skills/shivam-svg-graphics/SKILL.md`](.agents/skills/shivam-svg-graphics/SKILL.md).

## Domains

| Folder | Focus | Status |
| :--- | :--- | :--- |
| [`azure/`](azure/README.md) | Azure Databricks, Microsoft Fabric, ADF, Azure DevOps, Azure SQL (DP-800), Azure Functions & **AI Foundry** | Ready |
| [`ai_agents/`](ai_agents/README.md) | Practical real-world AI Agents: IDE/coding agents (Copilot, Antigravity, Claude Code), Rules/Skills/MCP/Subagents, Databricks/SQL MCP use cases & dedicated news log | Ready (2 guides + news log) |
| [`ai_engineering/`](ai_engineering/README.md) | Vendor-neutral LLM internals, RAG, hybrid search, ReAct/multi-agent, MCP/A2A, context engineering, evals & ACL/freshness | Ready (10 guides `00–09` + inline syntax) |
| [`apis/`](apis/README.md) | REST/FastAPI hosting, OAuth2/OIDC, cursor pagination, webhooks, 429 fallbacks, SSE | Ready (5 visual guides) |
| [`python/`](python/README.md) | Core syntax, control flow, concurrency, regex, Pandas & distributed NLP | Ready (5 syntax guides) |
| [`sql/`](sql/README.md) | DDL/DML, 6 index types, joins, CTEs, windows, DuckDB & Lakehouse `MERGE INTO` | Ready (4 syntax guides) |

### Azure Sub-Tracks (`azure/`)
- [`azure/databricks/`](azure/databricks/README.md) — Unity Catalog, Delta Lake internals, AQE, Lakeflow/DLT, MLOps
- [`azure/fabric/`](azure/fabric/README.md) — OneLake, Direct Lake, Lakehouse vs Warehouse, DP-600
- [`azure/adf/`](azure/adf/README.md) — SHIR, hybrid ingestion, tumbling windows, CI/CD
- [`azure/azure_devops/`](azure/azure_devops/README.md) — Multi-stage YAML pipelines, GitOps, `.dacpac` & DABs CI/CD
- [`azure/azure_sql/`](azure/azure_sql/README.md) — DP-800 architecture, security/concurrency internals, DiskANN & SQL AI
- [`azure/azure_functions/`](azure/azure_functions/README.md) — Beginner-friendly serverless triggers, bindings, DE glue patterns & limits
