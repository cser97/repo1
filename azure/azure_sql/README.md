# Azure SQL & DP-800 — Visual Guides

Visual-first architecture notes, engine internals, security, concurrency, and SQL-native AI concepts. Collapsible T-SQL syntax appendices are included at the bottom of Guides 01–03.

## Visual Guides

| # | Guide | Topics |
| :--- | :--- | :--- |
| 01 | [`01-core-t-sql.md`](01-core-t-sql.md) | Specialized tables, constraints, `IDENTITY`/`SEQUENCE`, server-side logic, JSON, Regex/Fuzzy, Copilot/MCP |
| 02 | [`02-security-performance.md`](02-security-performance.md) | Always Encrypted, DDM, RLS, Query Store, DMVs, Parameter Sniffing, RCSI/deadlocks, Rowstore/Columnstore, partitioning |
| 03 | [`03-ai-cicd-integration.md`](03-ai-cicd-integration.md) | `.dacpac` CI/CD, CT/CDC/CES, `VECTOR` & external models, DiskANN & hybrid RRF, in-DB RAG, DAB & SQL MCP Server |
| 04 | [`04-architecture-tiers-ha-and-networking.md`](04-architecture-tiers-ha-and-networking.md) | Single DB vs Pool vs MI vs VM, vCore tiers (GP/BC/Hyperscale/Serverless), Private Endpoints, HA/DR & Fabric Mirroring |
