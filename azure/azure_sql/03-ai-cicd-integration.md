# DP-800 AI, DevOps & Integration — Visual Guide

Visual-first architecture and exam concepts for Azure SQL / SQL Server 2025 / Fabric SQL DB. Copy-pasteable syntax lives in [`repo2/azure_sql/03-ai-cicd-integration.md`](https://github.com/cser97/repo2/blob/main/azure_sql/03-ai-cicd-integration.md).

---

## 1. CI/CD (`.dacpac`) & Change Tracking vs CDC vs CES

```mermaid
flowchart TD
    DEV(["SDK-Style .sqlproj in Git"]) --> CI{{"CI Build + tSQLt Unit Tests"}}
    CI --> DAC[/"Artifact: .dacpac"/]
    DAC -->|"OIDC (passwordless)"| DEP[["SqlPackage Deploy<br/>Deploy & Drift Reports"]]
    CHG(["Need to track row changes?"]) -->|"Keys only (lightest)"| CT["Change Tracking<br/>Azure Functions SQL Trigger"]
    CHG -->|"Before & after values"| CDC["CDC (tx log)<br/>Auditing / ETL history"]
    CHG -->|"Real-time JSON push"| CES["Change Event Streaming<br/>Azure Event Hubs"]
```

State-based `.dacpac` deployments detect manual schema drift in production (unlike migration-based Flyway/DbUp scripts, which excel at complex data moves), and OIDC eliminates stored SQL passwords in CI/CD pipelines. For reacting to row changes, pick lightweight Change Tracking for Functions triggers, CDC for full before/after audit trails, and Change Event Streaming to push live JSON straight to Event Hubs.

---

## 2. External Models, Native `VECTOR` & Freshness

```mermaid
flowchart TD
    DMK["1. Database Master Key"] --> DSC["2. Database Scoped Credential<br/>(Managed Identity)"]
    DSC --> MOD[["3. CREATE EXTERNAL MODEL<br/>(e.g. text-embedding-3-small)"]]
    MOD -->|"AI_GENERATE_EMBEDDINGS"| VEC[("VECTOR(1536) Column<br/>FLOAT32 = 6 KB/row | FLOAT16 = 3 KB")]
    UPD(["Row text updated"]) -->|"Re-embed (< sec)"| FN[["Change Tracking +<br/>Azure Functions SQL Trigger"]]
    UPD -->|"Batch / low-code"| JOB["Logic Apps / Trigger NULL flag"]
```

Register embedding endpoints with `CREATE EXTERNAL MODEL` backed by a Managed Identity credential so no API keys sit in T-SQL, and always embed stored rows and user queries using the exact same model. Pre-compute vectors in advance—using `FLOAT16` in SQL Server 2025 cuts storage by 50%—and keep stale vectors fresh via Change Tracking + Azure Functions or scheduled batch re-embedding.

---

## 3. Vector Search, DiskANN & Hybrid Search (RRF)

```mermaid
flowchart TD
    Q(["Search Query Vector"])
    Q -->|"Small / pre-filtered set"| EX["VECTOR_DISTANCE('cosine')<br/>Exact full scan"]
    Q -->|"Millions of rows (ms)"| ANN["VECTOR_SEARCH + DISKANN<br/>Approximate graph index"]
    ANN --> TRAP{{"Post-Filter Trap!<br/>WHERE runs AFTER TOP 10"}}
    Q -->|"Exact SKU + Meaning"| HYB{{"Hybrid Search (RRF)"}}
    HYB --> FT["Full-Text Index<br/>(CONTAINS / FREETEXT)"]
    HYB --> VS["Vector Search (cosine)"]
```

Use `cosine` distance by default: pick exact `VECTOR_DISTANCE` for small or tightly pre-filtered sets, and approximate `VECTOR_SEARCH` with a `DISKANN` index for millions of rows requiring millisecond latency. Watch out for post-filtering returning fewer than `TOP N` rows when `WHERE` runs afterward, and combine Full-Text keyword search with Vector search via Reciprocal Rank Fusion (RRF) so exact SKUs and concepts both rank high.

---

## 4. In-Database RAG & Outbound REST Guardrails

```mermaid
flowchart TD
    DOC[/"Long Doc / Policy"/] -->|"CROSS APPLY"| CHK[["AI_GENERATE_CHUNKS<br/>(chunk_size + overlap)"]]
    CHK --> EMB[("Embed & Store in VECTOR")]
    EMB -->|"Retrieve top chunks"| PRM["Build Grounded Prompt<br/>System + FOR JSON PATH + User"]
    PRM -->|"HTTPS POST (retval 0 = OK)"| REST[["sp_invoke_external_rest_endpoint<br/>Parse $.result.choices.message.content"]]
    REST --> GUARD{{"EXECUTE ANY EXTERNAL ENDPOINT<br/>Cap: 10% workers (max 150)"}}
```

`AI_GENERATE_CHUNKS` splits long text with overlap so ideas aren't cut mid-sentence, then grounds the LLM prompt with retrieved rows formatted via `FOR JSON PATH` to curb hallucinations. `sp_invoke_external_rest_endpoint` requires `EXECUTE ANY EXTERNAL ENDPOINT` (0 = HTTP 2xx; 429 = throttled) and holds a SQL worker thread—never call it row-by-row inside big queries because outbound calls cap at 10% of workers (max 150).

---

## 5. Data API Builder (DAB) & SQL MCP Server

```mermaid
flowchart TD
    DB[("Azure SQL Tables / Views / SPs")] --> DAB[["Data API Builder<br/>(dab-config.json)"]]
    DAB -->|"$select / $filter / $first"| REST["/api (REST CRUD)"]
    DAB -->|"Related entities, 1 call"| GQL["/graphql (disable introspection)"]
    DAB -->|"Governed AI Agent tools"| MCP["/mcp (SQL MCP Server)<br/>7 built-in tools"]
    MCP --> SEC{{"No raw NL-to-SQL | No DDL<br/>Auth: configure EntraID explicitly"}}
```

DAB exposes SQL tables, views (`key-fields` required), and stored procedures (`execute` only) over REST, GraphQL, and MCP from one `dab-config.json` file with zero custom API code. In DAB 2.0+, configure the auth provider (e.g., `EntraID`) explicitly because the default is unauthenticated; SQL MCP Server gives AI agents 7 governed tools while blocking raw SQL injection and DDL operations.
