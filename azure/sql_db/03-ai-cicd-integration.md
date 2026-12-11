# DP-800 AI, DevOps, and Integration — Theory & Concepts

## CI/CD, DevOps & Change Tracking

### 1. Database CI/CD: SDK-Style SQL Projects & `.dacpac`
Instead of manually running scripts against production databases, treat your database schema like application code:
1. **Commit (SDK-Style `.sqlproj`)**: A modern, lightweight project format storing every table, view, and procedure as `.sql` files in Git.
2. **Build & Test**: CI pipelines (like GitHub Actions) compile the project to catch broken dependencies (e.g., a view referencing a deleted column) and run unit tests using `tSQLt` (which tests stored procedures in isolation using fake tables).
3. **Package (`.dacpac`)**: Compiling produces a Data-Tier Application Package (`.dacpac`)—a single deployable artifact representing your entire desired database schema.
4. **Deploy (`SqlPackage`)**: Compares the `.dacpac` against the target database and generates the exact incremental update script.
   - **Deploy Report**: Previews every change before applying it to production.
   - **Drift Report**: Detects manual out-of-band changes ("schema drift") made directly in production outside the pipeline.
   - **Static Reference/Lookup Data**: Seeded using Post-Deployment `MERGE` scripts (e.g., country or currency codes).

**State-Based vs. Migration-Based Deployments (Exam Comparison)**
- **State-Based (`.dacpac` / SQL Projects)**: You define the final desired state; the tool calculates the diff. Best for detecting and fixing schema drift.
- **Migration-Based (Flyway / DbUp / Numbered Scripts)**: You write ordered scripts (`V1__init.sql`, `V2__split_name.sql`). Best for complex data transformations (like splitting `FullName` into `FirstName` and `LastName` without losing data), but cannot detect manual schema drift.

**Passwordless CI/CD Pipelines (Zero Secrets)**
- **OpenID Connect (OIDC) + Workload Identity Federation**: Never store SQL admin passwords in GitHub Secrets. GitHub Actions requests a short-lived token from Microsoft Entra ID, deploys using a temporary identity, and leaves zero credentials to leak or rotate.

### 2. Tracking Data Changes: Change Tracking vs. CDC vs. Change Event Streaming
AI pipelines and caches need to know when rows change without re-reading the entire table. Pick the right tool based on what details you need:

| Feature | What It Captures | Best Use Case |
| --- | --- | --- |
| Change Tracking (CT) | Which rows changed (primary keys + I/U/D operation), NOT the old values. Very lightweight. | Syncing caches, triggering Azure Functions SQL Triggers to re-generate embeddings for updated rows. |
| Change Data Capture (CDC) | Reads the transaction log to record full before-and-after column values in system change tables (`sp_cdc_enable_db`). | Compliance audit trails and ETL/ELT data pipelines that need historical before/after values. |
| Change Event Streaming (CES) | Pushes row changes immediately as JSON events directly to Azure Event Hubs. | Real-time event-driven architectures where downstream AI microservices react instantly without polling SQL. |

### Quick Exam Cheat Sheet
- Detect and fix manual schema drift in production? → State-based deployment (`.dacpac`).
- Split a column or move data safely during schema updates? → Migration-based deployment.
- Passwordless GitHub Actions CI/CD to Azure SQL? → OpenID Connect (OIDC) + Workload Identity Federation (never GitHub Secrets).
- Know which rows changed (for Azure Functions trigger) with lowest overhead? → Change Tracking.
- Need before and after column values for auditing? → Change Data Capture (CDC).
- Stream real-time JSON changes to Azure Event Hubs? → Change Event Streaming.

---

## Embeddings, VECTOR Data Type & External Models

Traditional keyword search (`LIKE '%kitchen remodel%'`) fails when a product is titled "Complete Guide to Cabinet Installation" because the exact words don't match. Embeddings solve this by turning text into lists of numbers (vectors) that capture semantic meaning, allowing SQL Server 2025, Azure SQL, and Fabric SQL Database to search by concept directly inside the database.

### 1. Registering an External AI Model in SQL
Instead of exporting SQL data to Python or an external vector database, SQL treats an AI embedding model (hosted in Azure OpenAI or Microsoft Foundry) like a native database object.
- **Setup Flow**:
  1. Create a Database Master Key (encrypts credentials inside the database).
  2. Create a Database Scoped Credential (ideally using Managed Identity so no API keys sit in your T-SQL code).
  3. Run `CREATE EXTERNAL MODEL` pointing to your embedding model endpoint (e.g., `text-embedding-3-small` or `text-embedding-3-large`).
  4. Use `ALTER EXTERNAL MODEL` to upgrade to a newer model version, or `DROP EXTERNAL MODEL` to remove it.
- **Golden Rule**: Always embed your stored rows and your incoming user search query using the exact same embedding model—vectors from two different models cannot be compared.

### 2. The Native `VECTOR` Data Type & Storage Sizing
- **`VECTOR(dimensions)`**: A native SQL data type built specifically to store arrays of floating-point numbers representing embeddings (e.g., `VECTOR(1536)` for `text-embedding-3-small`, or `VECTOR(3072)` for `text-embedding-3-large`).
- **Storage Cost & `FLOAT16` Optimization**:
  - By default, each dimension is stored as a 4-byte `FLOAT32` value. A `VECTOR(1536)` column takes 1536 × 4 bytes = 6 KB per row (~6 GB for 1 million rows).
  - In SQL Server 2025, you can specify `FLOAT16` (`VECTOR(1536, FLOAT16)`), which uses 2 bytes per dimension—cutting vector storage space in half (50%) with virtually no loss in search accuracy.
- **Pre-Computing Embeddings**: Generating embeddings via an AI endpoint costs money and takes time (network latency). Always pre-compute and store embeddings in a table column in advance rather than generating them on the fly during user searches.
  - **Tip**: If a table has multiple useful columns (like `ProductName`, `Category`, and `Description`), concatenate them into one combined string before generating the embedding for richer search matches.

### 3. Vector Helper Functions & Keeping Vectors Fresh
- **Helper Functions**:
  - `VECTOR_NORM(vector, norm_type)`: Returns the length/magnitude of a vector.
  - `VECTOR_NORMALIZE(vector, norm_type)`: Scales a vector to unit length (1), which is useful when models output unnormalized vectors outside the -1 to +1 range.
- **Maintenance (Keeping Embeddings Up to Date)**: When a product description is updated, its stored vector becomes stale and must be regenerated. Match the maintenance pattern to the latency requirement:
  - **Near Real-Time (< seconds)**: Azure Functions with Azure SQL Trigger (requires Change Tracking enabled) or Change Event Streaming to Event Hubs.
  - **Scheduled / Low-Code**: Change Tracking + scheduled SQL job, Azure Logic Apps (using a `ROWVERSION` or `ModifiedDate` column), or Table Triggers that set `DescriptionVector = NULL` so a batch job re-embeds `NULL` rows.

### Quick Exam Cheat Sheet
- Register an Azure OpenAI / Foundry embedding model in SQL? → `CREATE EXTERNAL MODEL... WITH (MODEL_TYPE = EMBEDDINGS)`.
- Generate an embedding vector inside a T-SQL query? → `AI_GENERATE_EMBEDDINGS(text USE MODEL ModelName)`.
- Cut vector storage size by 50% in SQL Server 2025? → Use `FLOAT16` (`VECTOR(1536, FLOAT16)`).
- Update embeddings automatically in near real-time with zero polling? → Change Tracking + Azure Functions SQL Trigger.

---

## Vector Search, DiskANN Indexing & Hybrid Search

Once embeddings are stored in a `VECTOR` column, you need to find the closest matches to a user's question. On the exam, you must choose between exact search, approximate indexed search, and hybrid search depending on table size, latency, and filtering needs.

### 1. Distance Metrics (Measuring Similarity)
- **`cosine` (Default for Text Embeddings)**: Measures the angle between two vectors (ignoring length/magnitude). Returns 0 (identical) to 2 (opposite). Always pick `cosine` on the exam unless told otherwise.
- **`euclidean`**: Measures the straight-line physical distance between two points in space.
- **`dot` (Dot Product)**: Multiplies both the angle and the magnitude (length) of the vectors.

### 2. Exact Search (`VECTOR_DISTANCE`) vs. Approximate Search (`VECTOR_SEARCH` + DiskANN)

| Feature | Exact Nearest Neighbor (`VECTOR_DISTANCE`) | Approximate Nearest Neighbor (`VECTOR_SEARCH`) |
| --- | --- | --- |
| How It Works | Compares the query vector against every single row in the table (full scan). | Uses a graph-based DiskANN vector index (`CREATE VECTOR INDEX`) to jump directly to the closest neighborhood of vectors. |
| Best Dataset Size | Small datasets or heavily pre-filtered subsets (e.g., filtering by `CustomerID` first leaves only 500 rows). | Large datasets (millions/billions of rows) requiring millisecond latency. |
| Index Requirement | Does not use a vector index. | Requires a DiskANN vector index (`CREATE VECTOR INDEX`). |

**Critical Exam Trap: Post-Filtering vs. Pre-Filtering (`WHERE` Clause)**
- If you run an approximate `VECTOR_SEARCH` for `TOP 10` items and then apply a `WHERE InStock = 1` filter afterward, SQL grabs the top 10 vectors first and throws away the out-of-stock ones—leaving you with fewer than 10 results (or 0!).
- **Fix**: If you must filter heavily on scalar columns (like `InStock = 1` or `Category = 'Tools'`) and the filtered set is small, filter first and use exact `VECTOR_DISTANCE`, or request a larger `TOP_N` candidate pool before filtering.

### 3. Full-Text Search & Hybrid Search (Reciprocal Rank Fusion)
- **Full-Text Search (Keyword/Linguistic)**: Requires a Full-Text Index (`CREATE FULLTEXT INDEX`). Much faster than `LIKE '%word%'`.
  - `CONTAINS` / `CONTAINSTABLE`: Matches exact words, phrases, or prefixes (returns a `RANK` score from 0 to 1000 in `CONTAINSTABLE`).
  - `FREETEXT` / `FREETEXTTABLE`: Matches meaning and word inflections (e.g., searching "boot" matches "boots" and "booted", plus thesaurus synonyms).
- **Hybrid Search (Reciprocal Rank Fusion / RRF)**:
  - Semantic vector search can miss exact part numbers (e.g., `SKU-9942B`), while keyword search misses conceptual synonyms.
  - Hybrid Search runs both a Full-Text keyword search and a Vector semantic search in T-SQL and merges their rankings using Reciprocal Rank Fusion (RRF). Items that rank high in both lists float to the very top.

### Quick Exam Cheat Sheet
- Semantic search over 20 million rows with millisecond latency? → `VECTOR_SEARCH` with a `DISKANN` vector index.
- Exact similarity check on a small or pre-filtered dataset? → `VECTOR_DISTANCE('cosine', ...)`.
- Filtered vector query asking for 10 rows returns fewer than 10? → Because the `WHERE` filter ran after finding the top 10 nearest neighbors.
- Combine exact keyword matches with semantic meaning in T-SQL? → Hybrid Search with Reciprocal Rank Fusion (RRF).

---

## RAG & External REST Endpoints in T-SQL

Without Retrieval-Augmented Generation (RAG), a Large Language Model (LLM) only knows its public training data and will hallucinate answers about your private company products or policies. With SQL Server 2025, Azure SQL, and Fabric SQL Database, you can run the entire Retrieve → Augment → Generate workflow directly inside T-SQL—with no Python middleware and no data leaving the database except the grounded prompt itself.

### 1. Step 1: Chunking Long Documents (`AI_GENERATE_CHUNKS`)
- **Why Chunk?** Long manuals, PDFs, or policies exceed an LLM's context window or blur multiple topics into one blurry embedding.
- **`AI_GENERATE_CHUNKS`**: A table-valued T-SQL function (used with `CROSS APPLY`) that splits long text into smaller segments.
  - `chunk_size`: Number of characters per chunk.
  - `overlap`: Percentage of characters repeated from the previous chunk so sentences or ideas aren't cut in half mid-thought.
- **Chunk Sizing Trade-Offs (Exam Favorite)**:
  - **Too small**: Precise matches, but fragments lack enough surrounding context (plus more rows to index).
  - **Too large**: Rich context, but one embedding blends multiple topics together, reducing search accuracy and filling up prompt token limits.
  - **Balanced + Overlap**: Enough context to answer accurately while staying focused on one topic.

### 2. Step 2 & 3: Grounding the Prompt & Calling the LLM (`sp_invoke_external_rest_endpoint`)
- **Grounded Prompt Structure (3 Parts)**:
  1. `system` message: Strict instructions forcing the model to answer only from the provided context and to say "I don't know" if the answer isn't there (prevents hallucinations).
  2. **Retrieved Context**: Top matching chunks/rows formatted as clean JSON (`FOR JSON PATH`).
  3. `user` message: The user's original question combined with the retrieved JSON context.
- **Calling the LLM (`sp_invoke_external_rest_endpoint`)**:
  - Sends an HTTPS POST request directly from T-SQL to Azure OpenAI / Microsoft Foundry.
  - **Return Value (`@retval`)**: `0` means HTTP 2xx success; any non-zero value is the actual HTTP status code (e.g., `429` = throttled; `401`/`403` = credential or permission error).
  - **Parsing the Response**: The LLM's reply is wrapped inside `@response` JSON under `$.result.choices.message.content` (while the HTTP status sits under `$.response.status`).
  - **Retries & Timeouts**: Configure `@retry_count` for transient failures and `@timeout` (defaults to 30 seconds, up to 230 seconds total across all retry attempts).

### 3. Security & Production Scale Guardrails
- **Least-Privilege Permissions**:
  - Calling external endpoints requires `EXECUTE ANY EXTERNAL ENDPOINT`—grant it only to the specific executing role/principal.
  - Enabled by default in Azure SQL Database and Fabric SQL Database, but OFF by default in SQL Server 2025 (must be enabled via `sp_configure`).
  - Always authenticate with a Database Scoped Credential backed by Managed Identity (never hardcode API keys in T-SQL), and restrict outbound traffic using approved endpoints / Azure API Management (APIM).
- **Production Scale & Concurrency Caps**:
  - Never call an LLM row-by-row inside a large query—outbound HTTP calls hold a SQL worker thread while waiting.
  - SQL caps concurrent outbound REST calls at 10% of worker threads (up to 150 max); excess calls wait on the `HTTP_EXTERNAL_CONNECTION` wait type.
- **Integrating Azure Services (Exam Scenario Triggers)**:
  - React to new/updated rows immediately with no polling? → Azure Functions with Azure SQL Trigger.
  - Scheduled or low-code workflows with human approvals? → Azure Logic Apps (SQL connector).
  - Stream high-volume row changes to downstream AI pipelines? → Change Event Streaming + Azure Event Hubs.

### Quick Exam Cheat Sheet
- Split long text into overlapping segments in T-SQL? → `AI_GENERATE_CHUNKS` with `CROSS APPLY`.
- Call an LLM endpoint directly from T-SQL? → `sp_invoke_external_rest_endpoint` (`0` = success; `429` = throttled).
- JSON path to extract the model's text reply? → `$.result.choices.message.content`.
- Permission needed to run `sp_invoke_external_rest_endpoint`? → `EXECUTE ANY EXTERNAL ENDPOINT`.

---

## Data API Builder (DAB), SQL MCP Server & Exam Strategy

### 1. Data API Builder (DAB): Zero-Code APIs Over SQL
Applications and AI agents should never connect directly to a database with raw credentials. Data API Builder (DAB) is an open-source, cross-platform engine (often run as a container on Azure Container Apps, App Service, or AKS) that automatically exposes your SQL tables, views, and stored procedures through three endpoints from a single JSON configuration file (`dab-config.json`)—with zero custom API code:
- **REST Endpoint (`/api`)**: Best for simple CRUD operations (`GET`, `POST`, `PATCH`, `DELETE`), URL-based caching, and broad client support.
  - Shaping REST results in the URL (OData-style query parameters): `$select`, `$filter`, `$orderby`, `$first` & `$after` (continuation token pagination).
- **GraphQL Endpoint (`/graphql`)**: Best when clients need related data across multiple entities in a single request and want only the exact fields requested. Requires configuring relationships in `dab-config.json` (GraphQL only).
- **MCP Endpoint (`/mcp`)**: Exposes your entities as governed tools for AI agents.

**Database Objects & Security in DAB**
- **Views**: Views don't have a primary key in SQL, so you must manually specify `key-fields` in `dab-config.json` when exposing a view.
- **Stored Procedures**: Used for controlled writes/business logic; only allow the `execute` action.
- **Caching**: Enable long TTL caching for static reference data; disable caching (`enabled: false`) for live volatile data.
- **Unified Security Model**:
  - Roles: `anonymous`, `authenticated`, and custom Microsoft Entra ID roles.
  - **Exam Trap (DAB 2.0+)**: The default authentication provider is Unauthenticated. To use `authenticated` or custom roles, you must explicitly configure an auth provider (like `EntraID`) in `dab-config.json`.
  - Field rules & row-level `database-policy` filters (e.g., `@item.OwnerId eq @claims.sub`).
  - Disable GraphQL `allow-introspection` in production so outsiders cannot inspect your schema.

### 2. SQL MCP Server (Governed AI Agent Access)
Model Context Protocol (MCP) is the open standard ("USB port for AI") that lets AI agents connect to external tools and data. Built directly into DAB (1.7+ and GA in 2.0), the SQL MCP Server turns your configured DAB entities into governed MCP tools at `/mcp` using the exact same roles, field rules, and Managed Identity connection.
- **The 7 Built-In MCP Tools**: `describe-entities`, `read-records`, `create-record`, `update-record`, `delete-record`, `execute-entity`, `aggregate-records` (DAB 2.0).
- **2 Critical Security Guardrails**:
  1. **No Natural Language-to-SQL**: The AI agent calls structured entity tools—it never generates or runs raw SQL, eliminating SQL injection and rogue queries.
  2. **No DDL Operations**: Agents cannot `CREATE`, `ALTER`, or `DROP` tables.

### 3. DP-800 Exam Strategy & Final Cheat Sheet
- Passing Score: 700 (on a 1–1000 scaled score—not a raw 70% percentage).
- **5 Exam-Day Habits**: Read the last line first; spot constraint keywords ("minimum code", "least privilege", "no application code changes"); eliminate wrong choices first; flag wisely and never leave blanks; use Microsoft Learn only to verify exact syntax.
- **Master Keyword-to-Feature Cheat Sheet**:
  - "Expose SQL as REST & GraphQL with minimum code" → Data API Builder (DAB)
  - "Fetch related Order + Customer data in 1 API call" → DAB Relationships + GraphQL
  - "Governed AI agent access to SQL with no raw SQL" → SQL MCP Server (via DAB)
  - "Prevent AI agent from deleting rows" → Remove `delete` permission from the agent's DAB role
