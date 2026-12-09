# DP-800 AI, DevOps, and Integration


## Contents

- [CI/CD, DevOps & Change Tracking](#cicd-devops-change-tracking)
  - [1. Database CI/CD: SDK-Style SQL Projects & `.dacpac`](#1-database-cicd-sdk-style-sql-projects-dacpac)
  - [2. Tracking Data Changes: Change Tracking vs. CDC vs. Change Event Streaming](#2-tracking-data-changes-change-tracking-vs-cdc-vs-change-event-streaming)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Embeddings, VECTOR Data Type & External Models](#embeddings-vector-data-type-external-models)
  - [1. Registering an External AI Model in SQL](#1-registering-an-external-ai-model-in-sql)
  - [2. The Native VECTOR Data Type & Storage Sizing](#2-the-native-vector-data-type-storage-sizing)
  - [3. Vector Helper Functions & Keeping Vectors Fresh](#3-vector-helper-functions-keeping-vectors-fresh)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Vector Search, DiskANN Indexing & Hybrid Search](#vector-search-diskann-indexing-hybrid-search)
  - [1. Distance Metrics (Measuring Similarity)](#1-distance-metrics-measuring-similarity)
  - [2. Exact Search (VECTOR_DISTANCE) vs. Approximate Search (VECTOR_SEARCH + DiskANN)](#2-exact-search-vectordistance-vs-approximate-search-vectorsearch-diskann)
  - [3. Full-Text Search & Hybrid Search (Reciprocal Rank Fusion)](#3-full-text-search-hybrid-search-reciprocal-rank-fusion)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [RAG & External REST Endpoints in T-SQL](#rag-external-rest-endpoints-in-t-sql)
  - [1. Step 1: Chunking Long Documents (AI_GENERATE_CHUNKS)](#1-step-1-chunking-long-documents-aigeneratechunks)
  - [2. Step 2 & 3: Grounding the Prompt & Calling the LLM (sp_invoke_external_rest_endpoint)](#2-step-2-3-grounding-the-prompt-calling-the-llm-spinvokeexternalrestendpoint)
  - [3. Security & Production Scale Guardrails](#3-security-production-scale-guardrails)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Data API Builder (DAB), SQL MCP Server & Exam Strategy](#data-api-builder-dab-sql-mcp-server-exam-strategy)
  - [1. Data API Builder (DAB): Zero-Code APIs Over SQL](#1-data-api-builder-dab-zero-code-apis-over-sql)
  - [2. SQL MCP Server (Governed AI Agent Access)](#2-sql-mcp-server-governed-ai-agent-access)
  - [3. DP-800 Exam Strategy & Final Cheat Sheet](#3-dp-800-exam-strategy-final-cheat-sheet)

## CI/CD, DevOps & Change Tracking


### 1. Database CI/CD: SDK-Style SQL Projects & `.dacpac`


#### Theory

Instead of manually running scripts against production databases, treat your database schema like application code:
1. Commit (SDK-Style `.sqlproj`): A modern, lightweight project format storing every table, view, and procedure as `.sql` files in Git.
2. Build & Test: CI pipelines (like GitHub Actions) compile the project to catch broken dependencies (e.g., a view referencing a deleted column) and run unit tests using tSQLt (which tests stored procedures in isolation using fake tables).
3. Package (.dacpac): Compiling produces a Data-Tier Application Package (.dacpac)—a single deployable artifact representing your entire desired database schema.
4. Deploy (SqlPackage): Compares the `.dacpac` against the target database and generates the exact incremental update script.
    - Deploy Report: Previews every change before applying it to production.
    - Drift Report: Detects manual out-of-band changes ("schema drift") made directly in production outside the pipeline.
    - Static Reference/Lookup Data: Seeded using Post-Deployment MERGE scripts (e.g., country or currency codes).

State-Based vs. Migration-Based Deployments (Exam Comparison)

- State-Based (.dacpac / SQL Projects): You define the final desired state; the tool calculates the diff. Best for detecting and fixing schema drift.
- Migration-Based (Flyway / DbUp / Numbered Scripts): You write ordered scripts (V1__init.sql, V2__split_name.sql). Best for complex data transformations (like splitting FullName into FirstName and LastName without losing data), but cannot detect manual schema drift.

Passwordless CI/CD Pipelines (Zero Secrets)

- OpenID Connect (OIDC) + Workload Identity Federation: Never store SQL admin passwords in GitHub Secrets. GitHub Actions requests a short-lived token from Microsoft Entra ID, deploys using a temporary identity, and leaves zero credentials to leak or rotate.

#### Practical Code / CLI

```bash
# Example walkthrough:
# Purpose: Run the command from the project or SQL project directory.
# Input: The paths and connection/settings values supplied in the command.
# Before: Required tools and source files exist locally.
# After: The command builds an artifact, generates a report, or starts a service.
# Result: A zero exit code means success; the terminal also displays paths, logs, or command output.

# 1. Build the SDK-style SQL project into a .dacpac
dotnet build MyDatabase.sqlproj -c Release

# 2. Preview what will change before deploying (Deploy Report)
SqlPackage /Action:DeployReport \
  /SourceFile:bin/Release/MyDatabase.dacpac \
  /TargetConnectionString:"Server=myserver.database.windows.net;Database=ProdDB;Authentication=Active Directory Default;" \
  /OutputPath:DeployReport.xml

# 3. Publish the .dacpac to Azure SQL using passwordless Entra ID / OIDC auth
SqlPackage /Action:Publish \
  /SourceFile:bin/Release/MyDatabase.dacpac \
  /TargetConnectionString:"Server=myserver.database.windows.net;Database=ProdDB;Authentication=Active Directory Default;"
```
```sql
-- Example walkthrough:
-- Purpose: Change existing column values only for rows matching the WHERE predicate.
-- Before: Rows contain the original values.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Matching rows contain the SET values; non-matching rows remain unchanged.
-- Result: The statement reports the affected row count; no matching rows means nothing changes.

-- Post-Deployment Script: Maintain lookup/reference data idempotently
MERGE INTO dbo.Currencies AS Target
USING (VALUES ('USD', 'US Dollar'), ('AED', 'UAE Dirham'), ('EUR', 'Euro')) AS Source (Code, Name)
ON Target.Code = Source.Code
WHEN MATCHED THEN UPDATE SET Target.Name = Source.Name
WHEN NOT MATCHED THEN INSERT (Code, Name) VALUES (Source.Code, Source.Name);
```

### 2. Tracking Data Changes: Change Tracking vs. CDC vs. Change Event Streaming


#### Theory

AI pipelines and caches need to know when rows change without re-reading the entire table. Pick the right tool based on what details you need:

| Feature | What It Captures | Best Use Case |
| --- | --- | --- |
| Change Tracking (CT) | Which rows changed (primary keys + I/U/D operation), NOT the old values. Very lightweight. | Syncing caches, triggering Azure Functions SQL Triggers to re-generate embeddings for updated rows. |
| Change Data Capture (CDC) | Reads the transaction log to record full before-and-after column values in system change tables (sp_cdc_enable_db). | Compliance audit trails and ETL/ELT data pipelines that need historical before/after values. |
| Change Event Streaming (CES) | Pushes row changes immediately as JSON events directly to Azure Event Hubs. | Real-time event-driven architectures where downstream AI microservices react instantly without polling SQL. |


#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change an existing table structure or add a database policy.
-- Before: The table has its previous definition or policy state.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The table contains the new column, index, setting, mask, or policy.
-- Result: Future operations follow the updated table behavior.

-- 1. Enable lightweight Change Tracking (Used by Azure Functions SQL Triggers)
ALTER DATABASE SalesDB SET CHANGE_TRACKING = ON (CHANGE_RETENTION = 2 DAYS, AUTO_CLEANUP = ON);
ALTER TABLE dbo.Products ENABLE CHANGE_TRACKING WITH (TRACK_COLUMNS_UPDATED = ON);

-- Query which ProductIDs changed since version 10
SELECT ct.ProductID, ct.SYS_CHANGE_OPERATION
FROM CHANGETABLE(CHANGES dbo.Products, 10) AS ct;

-- 2. Enable Change Data Capture / CDC (Captures full before & after values)
EXEC sys.sp_cdc_enable_db;
EXEC sys.sp_cdc_enable_table
    @source_schema = N'dbo',
    @source_name = N'Products',
    @role_name = NULL;
```

### Quick Exam Cheat Sheet

- Detect and fix manual schema drift in production? → State-based deployment (.dacpac).
- Split a column or move data safely during schema updates? → Migration-based deployment.
- Passwordless GitHub Actions CI/CD to Azure SQL? → OpenID Connect (OIDC) + Workload Identity Federation (never GitHub Secrets).
- Know which rows changed (for Azure Functions trigger) with lowest overhead? → Change Tracking.
- Need before and after column values for auditing? → Change Data Capture (CDC).
- Stream real-time JSON changes to Azure Event Hubs? → Change Event Streaming.

## Embeddings, VECTOR Data Type & External Models

Traditional keyword search (LIKE '%kitchen remodel%') fails when a product is titled "Complete Guide to Cabinet Installation" because the exact words don't match. Embeddings solve this by turning text into lists of numbers (vectors) that capture semantic meaning, allowing SQL Server 2025, Azure SQL, and Fabric SQL Database to search by concept directly inside the database.

### 1. Registering an External AI Model in SQL


#### Theory

Instead of exporting SQL data to Python or an external vector database, SQL treats an AI embedding model (hosted in Azure OpenAI or Microsoft Foundry) like a native database object.
- Setup Flow:
1. Create a Database Master Key (encrypts credentials inside the database).
2. Create a Database Scoped Credential (ideally using Managed Identity so no API keys sit in your T-SQL code).
3. Run CREATE EXTERNAL MODEL pointing to your embedding model endpoint (e.g., text-embedding-3-small or text-embedding-3-large).
4. Use ALTER EXTERNAL MODEL to upgrade to a newer model version, or DROP EXTERNAL MODEL to remove it.
- Golden Rule: Always embed your stored rows and your incoming user search query using the exact same embedding model—vectors from two different models cannot be compared.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Create a database object from the supplied definition.
-- Before: The named database object may not exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The database object is available for later queries or operations.
-- Result: Success creates the object; duplicate or invalid definitions return an error.

-- 1. Create a Master Key in the database (one-time setup)
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Strong_Master_Key_Password_123!';

-- 2. Create a passwordless Database Scoped Credential using Managed Identity
CREATE DATABASE SCOPED CREDENTIAL [https://azure.com]
WITH IDENTITY = 'Managed Identity';

-- 3. Register the embedding model as a native SQL object
CREATE EXTERNAL MODEL MyEmbeddingModel
WITH (
    LOCATION = 'https://azure.com',
    API_FORMAT = 'Azure OpenAI',
    MODEL_TYPE = EMBEDDINGS,
    MODEL = 'text-embedding-3-small',
    CREDENTIAL = [https://azure.com]
);
```

### 2. The Native VECTOR Data Type & Storage Sizing


#### Theory

- VECTOR(dimensions): A native SQL data type built specifically to store arrays of floating-point numbers representing embeddings (e.g., VECTOR(1536) for text-embedding-3-small, or VECTOR(3072) for text-embedding-3-large).
- Storage Cost & FLOAT16 Optimization:
    - By default, each dimension is stored as a 4-byte FLOAT32 value. A VECTOR(1536) column takes 1536 × 4 bytes = 6 KB per row (~6 GB for 1 million rows).
    - In SQL Server 2025, you can specify FLOAT16 (VECTOR(1536, FLOAT16)), which uses 2 bytes per dimension—cutting vector storage space in half (50%) with virtually no loss in search accuracy.
- Pre-Computing Embeddings: Generating embeddings via an AI endpoint costs money and takes time (network latency). Always pre-compute and store embeddings in a table column in advance rather than generating them on the fly during user searches.
    - Tip: If a table has multiple useful columns (like ProductName, Category, and Description), concatenate them into one combined string before generating the embedding for richer search matches.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change existing column values only for rows matching the WHERE predicate.
-- Before: Rows contain the original values.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Matching rows contain the SET values; non-matching rows remain unchanged.
-- Result: The statement reports the affected row count; no matching rows means nothing changes.

-- 1. Create a table with a native VECTOR column
CREATE TABLE dbo.Products (
    ProductID INT PRIMARY KEY,
    ProductName NVARCHAR(100),
    Category NVARCHAR(50),
    Description NVARCHAR(MAX),
    DescriptionVector VECTOR(1536) -- Standard 4-byte FLOAT32 (or VECTOR(1536, FLOAT16) to save 50% space)
);

-- 2. Generate and store embeddings in advance using AI_GENERATE_EMBEDDINGS
UPDATE dbo.Products
SET DescriptionVector = AI_GENERATE_EMBEDDINGS(
    CONCAT(ProductName, ' - ', Category, ': ', Description) USE MODEL MyEmbeddingModel
)
WHERE DescriptionVector IS NULL;

-- 3. Generate an embedding for an incoming user search query at runtime
DECLARE @SearchVector VECTOR(1536);
SET @SearchVector = AI_GENERATE_EMBEDDINGS(N'kitchen remodel ideas' USE MODEL MyEmbeddingModel);
```

### 3. Vector Helper Functions & Keeping Vectors Fresh


#### Theory

- Helper Functions:
    - VECTOR_NORM(vector, norm_type): Returns the length/magnitude of a vector.
    - VECTOR_NORMALIZE(vector, norm_type): Scales a vector to unit length (1), which is useful when models output unnormalized vectors outside the -1 to +1 range.
- Maintenance (Keeping Embeddings Up to Date): When a product description is updated, its stored vector becomes stale and must be regenerated. Match the maintenance pattern to the latency requirement:
    - Near Real-Time (< seconds): Azure Functions with Azure SQL Trigger (requires Change Tracking enabled) or Change Event Streaming to Event Hubs.
    - Scheduled / Low-Code: Change Tracking + scheduled SQL job, Azure Logic Apps (using a ROWVERSION or ModifiedDate column), or Table Triggers that set DescriptionVector = NULL so a batch job re-embeds NULL rows.

### Quick Exam Cheat Sheet

- Register an Azure OpenAI / Foundry embedding model in SQL? → CREATE EXTERNAL MODEL... WITH (MODEL_TYPE = EMBEDDINGS).
- Generate an embedding vector inside a T-SQL query? → AI_GENERATE_EMBEDDINGS(text USE MODEL ModelName).
- Cut vector storage size by 50% in SQL Server 2025? → Use FLOAT16 (VECTOR(1536, FLOAT16)).
- Update embeddings automatically in near real-time with zero polling? → Change Tracking + Azure Functions SQL Trigger.

## Vector Search, DiskANN Indexing & Hybrid Search

Once embeddings are stored in a VECTOR column, you need to find the closest matches to a user's question. On the exam, you must choose between exact search, approximate indexed search, and hybrid search depending on table size, latency, and filtering needs.

### 1. Distance Metrics (Measuring Similarity)


#### Theory

- cosine (Default for Text Embeddings): Measures the angle between two vectors (ignoring length/magnitude). Think of two people pointing at the same mountain from different distances—their direction is identical. Returns 0 (identical) to 2 (opposite). Always pick cosine on the exam unless told otherwise.
- euclidean: Measures the straight-line physical distance between two points in space.
- dot (Dot Product): Multiplies both the angle and the magnitude (length) of the vectors.

### 2. Exact Search (VECTOR_DISTANCE) vs. Approximate Search (VECTOR_SEARCH + DiskANN)


#### Theory


| Feature | Exact Nearest Neighbor (VECTOR_DISTANCE) | Approximate Nearest Neighbor (VECTOR_SEARCH) |
| --- | --- | --- |
| How It Works | Compares the query vector against every single row in the table (full scan). | Uses a graph-based DiskANN vector index (CREATE VECTOR INDEX) to jump directly to the closest neighborhood of vectors. |
| Best Dataset Size | Small datasets or heavily pre-filtered subsets (e.g., filtering by CustomerID first leaves only 500 rows). | Large datasets (millions/billions of rows) requiring millisecond latency. |
| Index Requirement | Does not use a vector index. | Requires a DiskANN vector index (CREATE VECTOR INDEX). |


Critical Exam Trap: Post-Filtering vs. Pre-Filtering (WHERE Clause)

- If you run an approximate VECTOR_SEARCH for TOP 10 items and then apply a WHERE InStock = 1 filter afterward, SQL grabs the top 10 vectors first and throws away the out-of-stock ones—leaving you with fewer than 10 results (or 0!).
- Fix: If you must filter heavily on scalar columns (like InStock = 1 or Category = 'Tools') and the filtered set is small, filter first and use exact VECTOR_DISTANCE, or request a larger TOP_N candidate pool before filtering.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Create a database object from the supplied definition.
-- Before: The named database object may not exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The database object is available for later queries or operations.
-- Result: Success creates the object; duplicate or invalid definitions return an error.

DECLARE @QueryVector VECTOR(1536) = AI_GENERATE_EMBEDDINGS(N'waterproof hiking boots' USE MODEL MyEmbeddingModel);

-- 1. Exact Search (VECTOR_DISTANCE): Best for small or pre-filtered tables
SELECT TOP (5)
    ProductID,
    ProductName,
    VECTOR_DISTANCE('cosine', @QueryVector, DescriptionVector) AS Distance
FROM dbo.Products
WHERE Category = 'Footwear' -- Filters down to a small subset first
ORDER BY Distance ASC;      -- Smaller distance = closer semantic match

-- 2. Create a DiskANN Vector Index for large-scale approximate search (needs ~100+ non-null rows)
CREATE VECTOR INDEX VEC_IX_Products_Desc
ON dbo.Products (DescriptionVector)
WITH (METRIC = 'cosine', TYPE = 'DISKANN');

-- 3. Approximate Search (VECTOR_SEARCH): Millisecond latency over 20M+ rows
SELECT TOP (10)
    p.ProductID,
    p.ProductName,
    vs.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Products AS p,
    COLUMN = DescriptionVector,
    SIMILAR_TO = @QueryVector,
    METRIC = 'cosine',
    TOP_N = 10
) AS vs
ORDER BY vs.distance ASC;
```

### 3. Full-Text Search & Hybrid Search (Reciprocal Rank Fusion)


#### Theory

- Full-Text Search (Keyword/Linguistic): Requires a Full-Text Index (CREATE FULLTEXT INDEX). Much faster than LIKE '%word%'.
    - CONTAINS / CONTAINSTABLE: Matches exact words, phrases, or prefixes (returns a RANK score from 0 to 1000 in CONTAINSTABLE).
    - FREETEXT / FREETEXTTABLE: Matches meaning and word inflections (e.g., searching "boot" matches "boots" and "booted", plus thesaurus synonyms).
- Hybrid Search (Reciprocal Rank Fusion / RRF):
    - Semantic vector search can miss exact part numbers (e.g., "SKU-9942B"), while keyword search misses conceptual synonyms.
    - Hybrid Search runs both a Full-Text keyword search and a Vector semantic search in T-SQL and merges their rankings using Reciprocal Rank Fusion (RRF). Items that rank high in both lists float to the very top.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Create a database object from the supplied definition.
-- Before: The named database object may not exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The database object is available for later queries or operations.
-- Result: Success creates the object; duplicate or invalid definitions return an error.

-- 1. Create a Full-Text Index (requires a unique key index on the table)
CREATE FULLTEXT CATALOG ProductCatalog AS DEFAULT;
CREATE FULLTEXT INDEX ON dbo.Products (Description)
KEY INDEX PK_Products;

-- 2. Full-Text Search using FREETEXTTABLE (matches word forms & returns relevance RANK)
SELECT TOP (10) p.ProductID, p.ProductName, ft.[RANK]
FROM dbo.Products AS p
JOIN FREETEXTTABLE(dbo.Products, Description, 'waterproof boots') AS ft
    ON p.ProductID = ft.[KEY]
ORDER BY ft.[RANK] DESC;

-- 3. Hybrid Search Pattern: Combine Keyword Rank + Vector Rank via Reciprocal Rank Fusion (RRF)
WITH KeywordSearch AS (
    SELECT TOP (20)
        [KEY] AS ProductID,
        ROW_NUMBER() OVER (ORDER BY [RANK] DESC) AS KeywordRank
    FROM CONTAINSTABLE(dbo.Products, Description, 'waterproof AND boots')
),
SemanticSearch AS (
    SELECT TOP (20)
        p.ProductID,
        ROW_NUMBER() OVER (ORDER BY vs.distance ASC) AS VectorRank
    FROM VECTOR_SEARCH(
        TABLE = dbo.Products AS p,
        COLUMN = DescriptionVector,
        SIMILAR_TO = @QueryVector,
        METRIC = 'cosine',
        TOP_N = 20
    ) AS vs
)
SELECT TOP (10)
    COALESCE(k.ProductID, s.ProductID) AS ProductID,
    -- Reciprocal Rank Fusion (RRF) formula (k = 60 is standard)
    COALESCE(1.0 / (60 + k.KeywordRank), 0.0) + COALESCE(1.0 / (60 + s.VectorRank), 0.0) AS RRF_Score
FROM KeywordSearch AS k
FULL OUTER JOIN SemanticSearch AS s ON k.ProductID = s.ProductID
ORDER BY RRF_Score DESC;
```

### Quick Exam Cheat Sheet

- Semantic search over 20 million rows with millisecond latency? → VECTOR_SEARCH with a DISKANN vector index.
- Exact similarity check on a small or pre-filtered dataset? → VECTOR_DISTANCE('cosine',...).
- Filtered vector query asking for 10 rows returns fewer than 10? → Because the WHERE filter ran after finding the top 10 nearest neighbors.
- Combine exact keyword matches with semantic meaning in T-SQL? → Hybrid Search with Reciprocal Rank Fusion (RRF).

## RAG & External REST Endpoints in T-SQL

Without Retrieval-Augmented Generation (RAG), a Large Language Model (LLM) only knows its public training data and will hallucinate answers about your private company products or policies. With SQL Server 2025, Azure SQL, and Fabric SQL Database, you can run the entire Retrieve → Augment → Generate workflow directly inside T-SQL—with no Python middleware and no data leaving the database except the grounded prompt itself.

### 1. Step 1: Chunking Long Documents (AI_GENERATE_CHUNKS)


#### Theory

- Why Chunk? Long manuals, PDFs, or policies exceed an LLM's context window or blur multiple topics into one blurry embedding.
- AI_GENERATE_CHUNKS: A table-valued T-SQL function (used with CROSS APPLY) that splits long text into smaller segments.
    - chunk_size: Number of characters per chunk.
    - overlap: Percentage of characters repeated from the previous chunk so sentences or ideas aren't cut in half mid-thought.
- Chunk Sizing Trade-Offs (Exam Favorite):
    - Too small: Precise matches, but fragments lack enough surrounding context (plus more rows to index).
    - Too large: Rich context, but one embedding blends multiple topics together, reducing search accuracy and filling up prompt token limits.
    - Balanced + Overlap: Enough context to answer accurately while staying focused on one topic.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Insert a new row using the values shown in the VALUES or SELECT input.
-- Before: The target table exists and the row key is not already present.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: One new row is added; generated columns such as IDENTITY values are populated by SQL.
-- Result: Success adds the row; constraint or key violations return an error and no row is inserted.

-- Split long policy documents into 1,000-character chunks with 15% overlap, then embed them
INSERT INTO dbo.DocumentChunks (DocID, ChunkIndex, ChunkText, ChunkVector)
SELECT
    d.DocID,
    c.chunk_order,
    c.chunk,
    AI_GENERATE_EMBEDDINGS(c.chunk USE MODEL MyEmbeddingModel)
FROM dbo.Documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(
    SOURCE = d.FullText,
    CHUNK_TYPE = FIXED,
    CHUNK_SIZE = 1000,
    OVERLAP = 15
) AS c;
```

### 2. Step 2 & 3: Grounding the Prompt & Calling the LLM (sp_invoke_external_rest_endpoint)


#### Theory

- Grounded Prompt Structure (3 Parts):
1. system message: Strict instructions forcing the model to answer only from the provided context and to say "I don't know" if the answer isn't there (prevents hallucinations).
2. Retrieved Context: Top matching chunks/rows formatted as clean JSON (FOR JSON PATH).
3. user message: The user's original question combined with the retrieved JSON context.
- Calling the LLM (sp_invoke_external_rest_endpoint):
    - Sends an HTTPS POST request directly from T-SQL to Azure OpenAI / Microsoft Foundry.
    - Return Value (@retval): 0 means HTTP 2xx success; any non-zero value is the actual HTTP status code (e.g., 429 = throttled / too many requests; 401/403 = credential or permission error).
    - Parsing the Response: The LLM's reply is wrapped inside the @response JSON output under the path $.result.choices.message.content (while the HTTP status sits under $.response.status).
    - Retries & Timeouts: Configure @retry_count for transient failures and @timeout (defaults to 30 seconds, up to 230 seconds total across all retry attempts).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Run a system or stored procedure with the supplied parameters.
-- Before: The target database procedure and required settings exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The procedure performs its configured database change or read.
-- Result: Output is a result set or status messages; execution errors are returned by SQL Server.

DECLARE @Question NVARCHAR(500) = N'Which pedals are compatible with the Mountain 500 bike?';
DECLARE @QueryVector VECTOR(1536) = AI_GENERATE_EMBEDDINGS(@Question USE MODEL MyEmbeddingModel);

-- 1. RETRIEVE: Grab top 5 matching chunks and format as JSON
DECLARE @Context NVARCHAR(MAX) = (
    SELECT TOP (5) ChunkText
    FROM dbo.DocumentChunks
    ORDER BY VECTOR_DISTANCE('cosine', @QueryVector, ChunkVector) ASC
    FOR JSON PATH
);

-- 2. AUGMENT: Build the grounded OpenAI Chat Completions JSON payload
DECLARE @Payload NVARCHAR(MAX) = JSON_OBJECT(
    'messages': JSON_ARRAY(
        JSON_OBJECT(
            'role': 'system',
            'content': 'Answer using ONLY the provided product context. If the answer is not in the context, say "I do not know."'
        ),
        JSON_OBJECT(
            'role': 'user',
            'content': CONCAT('Context: ', @Context, CHAR(10), 'Question: ', @Question)
        )
    ),
    'temperature': 0.1
);

-- 3. GENERATE: Invoke the Azure OpenAI / Foundry endpoint from T-SQL
DECLARE @RetVal INT;
DECLARE @Response NVARCHAR(MAX);

EXEC @RetVal = sp_invoke_external_rest_endpoint
    @url = N'https://azure.com',
    @method = 'POST',
    @credential = [https://azure.com],
    @payload = @Payload,
    @retry_count = 2,
    @timeout = 60,
    @response = @Response OUTPUT;

-- 4. EXTRACT: Check return status and parse the model's answer
IF @RetVal = 0
    SELECT JSON_VALUE(@Response, '$.result.choices.message.content') AS AssistantAnswer;
ELSE
    SELECT @RetVal AS HttpErrorCode, JSON_QUERY(@Response, '$.response.status') AS ErrorDetails;
```

### 3. Security & Production Scale Guardrails


#### Theory

- Least-Privilege Permissions:
    - Calling external endpoints requires the EXECUTE ANY EXTERNAL ENDPOINT database permission—grant it only to the specific executing role/principal.
    - Enabled by default in Azure SQL Database and Fabric SQL Database, but OFF by default in SQL Server 2025 (must be enabled via sp_configure).
    - Always authenticate with a Database Scoped Credential backed by Managed Identity (never hardcode API keys in T-SQL), and restrict outbound traffic using approved endpoints / Azure API Management (APIM).
- Production Scale & Concurrency Caps:
    - Never call an LLM row-by-row inside a large query—outbound HTTP calls hold a SQL worker thread while waiting.
    - SQL caps concurrent outbound REST calls at 10% of worker threads (up to 150 max); excess calls wait on the HTTP_EXTERNAL_CONNECTION wait type.
- Integrating Azure Services (Exam Scenario Triggers):
    - React to new/updated rows immediately with no polling? → Azure Functions with Azure SQL Trigger.
    - Scheduled or low-code workflows with human approvals? → Azure Logic Apps (SQL connector).
    - Stream high-volume row changes to downstream AI pipelines? → Change Event Streaming + Azure Event Hubs.

### Quick Exam Cheat Sheet

- Split long text into overlapping segments in T-SQL? → AI_GENERATE_CHUNKS with CROSS APPLY.
- Call an LLM endpoint directly from T-SQL? → sp_invoke_external_rest_endpoint (0 = success; 429 = throttled).
- JSON path to extract the model's text reply? → $.result.choices.message.content.
- Permission needed to run sp_invoke_external_rest_endpoint? → EXECUTE ANY EXTERNAL ENDPOINT.

## Data API Builder (DAB), SQL MCP Server & Exam Strategy


### 1. Data API Builder (DAB): Zero-Code APIs Over SQL


#### Theory

Applications and AI agents should never connect directly to a database with raw credentials. Data API Builder (DAB) is an open-source, cross-platform engine (often run as a container on Azure Container Apps, App Service, or AKS) that automatically exposes your SQL tables, views, and stored procedures through three endpoints from a single JSON configuration file (dab-config.json)—with zero custom API code:
- REST Endpoint (/api): Best for simple CRUD operations (GET, POST, PATCH, DELETE), URL-based caching, and broad client support.
    - Shaping REST results in the URL (OData-style query parameters):
        - $select: Pick specific columns (reduces payload size).
        - $filter: Filter rows (e.g., $filter=Price gt 50 and InStock eq true).
        - $orderby: Sort results.
        - $first & $after: Pagination—$first sets the page size, and $after passes the continuation token bookmark for the next page.
- GraphQL Endpoint (/graphql): Best when clients need related data across multiple entities in a single request (e.g., fetching an Order, its OrderLines, and Customer details in one call) and want only the exact fields requested. Requires configuring relationships in dab-config.json (GraphQL only).
- MCP Endpoint (/mcp): Exposes your entities as governed tools for AI agents.

Database Objects & Security in DAB

- Views: Views don't have a primary key in SQL, so you must manually specify key-fields in dab-config.json when exposing a view.
- Stored Procedures: Used for controlled writes/business logic; only allow the execute action.
- Caching: Enable long TTL caching for static reference data (categories); disable caching (enabled: false) for live volatile data (stock counts).
- Unified Security Model (Applies equally to REST, GraphQL, and MCP):
    - Roles: anonymous (unauthenticated), authenticated (signed-in), and custom Microsoft Entra ID roles (e.g., Manager, HR).
    - Exam Trap (DAB 2.0+): The default authentication provider is Unauthenticated. To use authenticated or custom roles, you must explicitly configure an auth provider (like EntraID) in dab-config.json.
    - Field Rules & Database Policies: Include/exclude specific columns per role (e.g., hide Salary from non-HR roles), and add row-level database-policy filters (e.g., @item.OwnerId eq @claims.sub).
    - Production Hardening: Runs in Production mode by default (disables Swagger/Nitro UI pages); disable GraphQL allow-introspection in production so outsiders cannot inspect your schema.

#### Practical CLI and Configuration

```bash
# Example walkthrough:
# Purpose: Run the command from the project or SQL project directory.
# Input: The paths and connection/settings values supplied in the command.
# Before: Required tools and source files exist locally.
# After: The command builds an artifact, generates a report, or starts a service.
# Result: A zero exit code means success; the terminal also displays paths, logs, or command output.

# 1. Initialize dab-config.json (reads connection string from environment variable—never hardcode secrets!)
dab init --database-type mssql --connection-string "@env('SQL_CONN_STRING')" --host-mode Production

# 2. Expose a table (Product) with role-based permissions
dab add Product --source dbo.Products --permissions "anonymous:read" "Manager:create,read,update"

# 3. Expose a view (MUST specify --source.key-fields because views lack primary keys)
dab add ActiveCatalog --source dbo.vw_ActiveProducts --source.type view --source.key-fields "ProductID" --permissions "anonymous:read"

# 4. Start DAB (launches /api, /graphql, and /mcp simultaneously)
dab start
```

> **Before:** DAB has no entity definitions or application-facing SQL configuration.  
> **Input:** The JSON entity name, source table, role, allowed actions, field exclusions, and row policy.  
> **After:** DAB maps the entity to the SQL table and applies role-based authorization.  
> **Result:** Authenticated callers receive only permitted fields and rows selected by their claims.

```json
{
  "entities": {
    "Order": {
      "source": { "object": "dbo.Orders", "type": "table" },
      "permissions": [
        {
          "role": "authenticated",
          "actions": [
            {
              "action": "read",
              "fields": { "exclude": ["InternalMargin"] },
              "policy": { "database": "@item.CustomerId eq @claims.sub" }
            }
          ]
        }
      ],
      "relationships": {
        "customer": {
          "cardinality": "one",
          "target.entity": "Customer",
          "source.fields": ["CustomerID"],
          "target.fields": ["CustomerID"]
        }
      }
    }
  }
}
```

### 2. SQL MCP Server (Governed AI Agent Access)


#### Theory

Model Context Protocol (MCP) is the open standard ("USB port for AI") that lets AI agents (GitHub Copilot, Microsoft Foundry agents) connect to external tools and data. Built directly into DAB (1.7+ and GA in 2.0), the SQL MCP Server turns your configured DAB entities into governed MCP tools at /mcp using the exact same roles, field rules, and Managed Identity connection.
- The 7 Built-In MCP Tools:
1. describe-entities (inspects available entities/descriptions)
2. read-records
3. create-record
4. update-record
5. delete-record
6. execute-entity (runs stored procedures)
7. aggregate-records (added in DAB 2.0 for COUNT, SUM, AVG, etc.)
- 2 Critical Security Guardrails (Exam Must-Know):
1. No Natural Language-to-SQL: The AI agent calls structured entity tools—it never generates or runs raw SQL, eliminating SQL injection and rogue queries.
2. No DDL Operations: Agents cannot CREATE, ALTER, or DROP tables.

    - Governance Tip: If an agent must read and update orders but never delete them, simply remove the delete action from the agent's role in dab-config.json (and write clear entity description metadata so the agent picks the right entity).

### 3. DP-800 Exam Strategy & Final Cheat Sheet

- Passing Score: 700 (on a 1–1000 scaled score—not a raw 70% percentage).
- 5 Exam-Day Habits:
1. Read the last line first in long case studies to see what is actually being asked.
2. Spot constraint keywords: "minimum code", "least privilege", "no application code changes", "lowest cost"—these eliminate technically valid but over-engineered options.
3. Eliminate wrong choices first before picking the best answer.
4. Manage your time & flag wisely: Remember you can only revisit questions you explicitly marked for review, and never leave a question blank (no penalty for guessing).
5. Use Microsoft Learn strategically only to double-check exact T-SQL syntax or parameters so you don't burn exam time.

Master Keyword-to-Feature Cheat Sheet

- "Expose SQL as REST & GraphQL with minimum code" → Data API Builder (DAB)
- "Fetch related Order + Customer data in 1 API call" → DAB Relationships + GraphQL
- "Governed AI agent access to SQL with no raw SQL" → SQL MCP Server (via DAB)
- "Prevent AI agent from deleting rows" → Remove delete permission from the agent's DAB role
