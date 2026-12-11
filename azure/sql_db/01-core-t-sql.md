# DP-800 Core T-SQL — Theory & Concepts

## Specialized Table Types

In Azure SQL Database, SQL Server 2025, and Microsoft Fabric SQL Database, standard tables store current data on disk. When a workload has special requirements—like tracking history, proving security, or mapping networks—you use Specialized Tables.

### 1. Temporal Tables (System-Versioned)
- **What it is**: A pair of tables—a current table (holds active data) and a history table (automatically stores old versions of rows whenever they are updated or deleted).
- **How it works**: You add two `datetime2` columns (`ValidFrom` and `ValidTo`) and turn on `SYSTEM_VERSIONING = ON`. The database engine manages these timestamps automatically without custom triggers or code.
- **When to use it**: Point-in-time reporting (e.g., "What was a product's price last month?"), auditing data changes, or recovering from accidental data updates/deletes.
- **Key T-SQL**: `FOR SYSTEM_TIME AS OF '2026-10-01'`

### 2. Ledger Tables
- **What it is**: A tamper-evident table that uses blockchain-style cryptography to prove data has not been secretly altered.
- **How it works**: Every transaction is hashed and linked together, generating a cryptographic fingerprint called a database digest. You store this digest outside the database (e.g., in Azure Blob Storage). Later, you can run a verification check against the digest to prove that no one—not even a high-level DBA—tampered with the data.
- **Two Types**:
  - **Append-Only**: Only allows `INSERT`s. `UPDATE` and `DELETE` are completely blocked (great for payment logs).
  - **Updatable**: Allows `UPDATE` and `DELETE`, while saving all older versions in a cryptographically protected history table.
- **When to use it**: Strict financial compliance, external audits, and multi-party trust scenarios where you must prove data integrity.

### 3. Graph Tables
- **What it is**: A table structure designed to model complex, many-to-many relationships (networks).
- **How it works**: Instead of writing dozens of complex `JOIN`s, you split your data into two table types:
  - **Node Tables**: Represent entities/nouns (e.g., `Person`, `Product`, `City`).
  - **Edge Tables**: Represent relationships/verbs connecting two nodes (e.g., `Knows`, `Purchased`, `LocatedIn`).
- **When to use it**: Social networks, recommendation engines, fraud detection rings, and hierarchical data.
- **Key T-SQL**: Uses ASCII-arrow syntax inside a `MATCH` clause: `WHERE MATCH(Person1-(Knows)->Person2)`.

### 4. In-Memory Tables (Memory-Optimized)
- **What it is**: Tables that live completely in the server's RAM instead of sitting on a traditional hard drive.
- **How it works**: Traditional disk tables use "locks" and "latches" so two users don't overwrite the same data at the exact same millisecond, which slows down massive traffic. In-Memory tables use lock-free structures and optimistic concurrency, eliminating bottlenecks.
- **When to use it**: High-frequency trading, extreme e-commerce checkout spikes, IoT data ingestion, and high-throughput session state.

### 5. External Tables
- **What it is**: A virtual table inside SQL that points to data files sitting outside the database.
- **How it works**: You define an External Data Source (pointing to Azure Data Lake or Blob Storage) and an External File Format (like Parquet or CSV). You can run standard `SELECT` queries against those files without ever copying or importing the data into your SQL database.
- **When to use it**: Data virtualization—querying cold/historical data lakes directly from SQL without paying for duplicate storage or building ETL import pipelines.

### Quick Summary Comparison
- **Temporal**: Tracks when data changed (Time travel).
- **Ledger**: Proves nobody cheated (Tamper-evidence).
- **Graph**: Maps who/what is connected (Networks).
- **In-Memory**: Eliminates traffic jams (Ultra-fast RAM speed).
- **External**: Queries outside files without moving them (Data Lake access).

---

## Constraints & Numbering

Instead of relying on application code to keep data clean, you enforce business rules directly inside the database engine using Constraints. This guarantees that every app or AI agent touching the database follows the exact same rules.

### 1. Data Integrity Constraints
- **`PRIMARY KEY`**: Uniquely identifies every row in a table. It automatically blocks duplicate values and `NULL` values. A table can only have one primary key.
- **`UNIQUE`**: Prevents duplicate values in a column that is not the primary key (e.g., ensuring two users don't register with the same email). Unlike a primary key, a `UNIQUE` column allows one `NULL` value.
- **`FOREIGN KEY`**: Links two tables together by ensuring a value in a child table (like `CustomerID` in `Orders`) points to an existing record in a parent table (`Customers`).
  - **Cascading Deletes (`ON DELETE CASCADE`)**: If you delete a parent record, the database automatically deletes all matching child records.
- **`CHECK`**: Validates that incoming data meets a custom logical rule (e.g., `Quantity > 0`).
  - **Trap**: `CHECK` does not block `NULL` values because `NULL > 0` evaluates to Unknown, not False. Always pair `CHECK` with `NOT NULL` if the field is required.
- **`DEFAULT`**: Automatically supplies a fallback value when an `INSERT` statement omits that column.
  - **Trap**: If an `INSERT` explicitly passes `NULL`, `DEFAULT` will not override it.

### 2. Auto-Numbering: `IDENTITY` vs. `SEQUENCE`
Both `IDENTITY` and `SEQUENCE` generate automatic incremental numbers, and both can leave gaps if a transaction fails or rolls back.
- **`IDENTITY`**: A column property tied strictly to one single table. It cannot be shared.
- **`SEQUENCE`**: An independent database object created outside of any table. Multiple tables can pull numbers from the same sequence to share a single continuous numbering series.

### Quick Exam Cheat Sheet
- Require a positive number and block `NULL`? → Combine `NOT NULL + CHECK (Col > 0)`.
- Auto-number a single table? → `IDENTITY(1,1)`.
- Share one number series across multiple tables? → `CREATE SEQUENCE + NEXT VALUE FOR`.
- Need guaranteed gap-free consecutive numbers? → Neither `IDENTITY` nor `SEQUENCE` prevents gaps on rolled-back transactions.

---

## Server-Side Logic & Advanced T-SQL

### 1. Server-Side Programmability Objects
- **Views**: Saved `SELECT` queries that simplify complex joins and provide a consistent interface for reports.
  - **`WITH SCHEMABINDING`**: Locks the underlying tables so nobody can drop or alter columns that would break the view.
  - **Indexed Views**: Physically store the view's results on disk to speed up reads, at the cost of extra overhead during writes.
  - **Best Practice**: Keep views shallow (avoid nesting views more than 2 levels deep) so developers can easily troubleshoot performance.
- **Stored Procedures**: Packaged multi-step operations (e.g., placing an order, updating stock, logging an audit). They accept input/output parameters and can modify data.
- **Functions (UDFs)**: Reusable logic that returns either a single value (Scalar Function) or a table (Table-Valued Function / TVF).
  - **Exam Rule**: Inline Table-Valued Functions (iTVFs) perform much better than scalar functions because the query optimizer can merge their logic directly into the outer query.
- **Triggers**: Code that fires automatically when an `INSERT`, `UPDATE`, or `DELETE` happens on a table.
  - **Best Practice**: Keep triggers lightweight and ensure they handle multi-row operations (using the virtual `inserted` and `deleted` tables), not just single-row updates.

### 2. CTEs & Window Functions
- **Common Table Expression (CTE)**: A temporary named result set (`WITH Name AS (...)`) that exists only for the duration of a single query. It makes code readable and modular, not faster (it does not store data in memory/disk).
- **Window Functions (`OVER (...)`)**: Perform calculations across a set of rows while keeping every individual row intact (unlike `GROUP BY`, which collapses rows into summary groups).
  - **Ranking Ties** (Example values: 100, 100, 80):
    - `ROW_NUMBER()`: Assigns unique sequential numbers (1, 2, 3).
    - `RANK()`: Gives ties the same rank and skips the next number (1, 1, 3).
    - `DENSE_RANK()`: Gives ties the same rank with no gaps (1, 1, 2).
  - **Running Totals**: Use `SUM(...) OVER (PARTITION BY... ORDER BY... ROWS UNBOUNDED PRECEDING)` with a unique tie-breaker (like `OrderID`) so rows with the same date advance one row at a time.

### 3. Error Handling, Transactions & Correlated Subqueries
- **Transactions + `TRY...CATCH`**: Multi-step changes must be "all-or-nothing".
  - `SET XACT_ABORT ON`: Ensures that runtime errors automatically abort and roll back the entire transaction.
  - `XACT_STATE()`: Inside `CATCH`, check `IF @@TRANCOUNT > 0` (or `XACT_STATE() <> 0`) before calling `ROLLBACK TRANSACTION`.
  - `THROW;`: Re-raises the exact original error back to the caller without hiding it.
- **Correlated Subqueries (`EXISTS`)**: An inner query that references a column from the outer query. `EXISTS` is ideal for checking presence/absence because it stops scanning as soon as it finds the first match.

### Quick Exam Cheat Sheet
- Prevent table changes from breaking a view? → `WITH SCHEMABINDING`.
- Fastest type of user-defined function? → Inline Table-Valued Function (iTVF).
- Ranking with ties and NO gaps (1, 1, 2)? → `DENSE_RANK()`.
- Ensure runtime errors abort a transaction and pass the error up? → `SET XACT_ABORT ON + TRY...CATCH + ROLLBACK + THROW;`.

---

## Native JSON Handling

Because APIs and AI models exchange data in JSON, the DP-800 exam heavily tests your ability to read JSON into SQL tables, build JSON payloads from SQL queries, and index JSON efficiently.

### 1. Reading & Shredding JSON (JSON → SQL)
- `JSON_VALUE(json, path)`: Extracts one single scalar value (like a string, number, or boolean). Returns `NULL` if you point it at an object or array.
- `JSON_QUERY(json, path)`: Extracts an entire JSON object `{}` or array `[]`.
- `OPENJSON(json, path)`: "Shreds" a JSON array or object into relational rows and columns so you can join, filter, or aggregate it in SQL. Usually paired with `CROSS APPLY`.
- `ISJSON(text)`: Validates whether a string is properly formatted JSON (returns 1 for valid, 0 for invalid).
- **Path Syntax**: `$` represents the root of the JSON document (`$.customer` = top-level customer property; `$.items` = items array).

### 2. Building & Modifying JSON (SQL → JSON)
- `JSON_OBJECT('key': value, ...)`: Builds a single JSON object `{}` from key-value pairs.
- `JSON_ARRAY(val1, val2, ...)`: Builds a JSON array `[]` from supplied values.
- `JSON_ARRAYAGG(column)`: Aggregates values from multiple rows into a single JSON array `[]`.
- **`FOR JSON PATH` vs. `FOR JSON AUTO`**:
  - `FOR JSON AUTO`: Automatically formats query results as JSON based on table joins (quick, minimal control).
  - `FOR JSON PATH`: Gives full control over nesting and property names using column aliases (e.g., `AS 'Customer.Name'`).
  - `WITHOUT_ARRAY_WRAPPER`: Removes the outer `[...]` brackets when returning a single JSON object.
- `JSON_MODIFY(json, path, newValue)`: Updates, inserts, or deletes a property inside a JSON document and returns the updated JSON.

### 3. Storing, Querying & Indexing JSON
- **Native `JSON` Data Type**: Stores JSON in an optimized binary format (instead of plain `NVARCHAR` text), automatically validating syntax on insert and speeding up reads.
- **Searching JSON**:
  - `JSON_PATH_EXISTS(json, path)`: Checks if a property/path exists at all (even if its value is different).
  - `JSON_CONTAINS(json, value, path)`: Checks if a specific value exists at that path.
- **Indexing Strategies**:
  - **Computed Column + Standard Index**: Extract a frequently filtered property with `JSON_VALUE`, cast it to a fixed size/type, and index that column.
  - **Native JSON Index (`CREATE JSON INDEX`)**: Indexes paths directly inside a native `JSON` column (requires a clustered primary key on the table).

### Quick Exam Cheat Sheet
- Extract 1 single value (string/number)? → `JSON_VALUE()`.
- Extract an object `{}` or array `[]`? → `JSON_QUERY()`.
- Turn a JSON array into SQL rows and columns? → `OPENJSON()` with `CROSS APPLY`.
- Check if a key exists vs. check if a specific value matches? → `JSON_PATH_EXISTS()` vs. `JSON_CONTAINS()`.

---

## Pattern Matching, Fuzzy Matching & AI Authoring

### 1. Choosing the Lightest Search Tool
On the DP-800 exam, always pick the simplest, lightest search method that solves the business requirement:
- **Exact Match (`=`)**: Best for unique IDs or codes (`CustomerID = 105`).
- **Wildcards (`LIKE`) / Full-Text Search**: Best for simple substring matching or finding word variations (e.g., run, running, ran).
- **Regular Expressions (Regex)**: Best for validating or cleaning strict structural patterns (like email addresses, phone numbers, or SKUs).
- **Fuzzy Matching**: Best for typo-tolerant matching and deduplicating messy text (like "Jonathon" vs. "Jonathan").
- **Vector Search**: Best for semantic meaning when the exact words don't match at all (covered in Domain 3).

### 2. Regular Expressions (Regex) in T-SQL
SQL Server 2025 and Azure SQL include native Regex functions to validate, clean, extract, and count text patterns:
- `REGEXP_LIKE(text, pattern)`: Returns true if the text matches the pattern (used in `WHERE` or `CHECK` constraints).
- `REGEXP_REPLACE(text, pattern, replacement)`: Strips out unwanted characters or reformats messy strings.
- `REGEXP_SUBSTR(text, pattern)`: Extracts the matching substring from inside a larger text.
- `REGEXP_INSTR(text, pattern)`: Finds the starting character position where a pattern matches.
- `REGEXP_COUNT(text, pattern)`: Counts how many times a pattern appears in the string.

### 3. Fuzzy Matching (Typo-Tolerant Resolution)
When customer names or addresses come from multiple systems with spelling errors, use T-SQL's native fuzzy matching functions:
- `EDIT_DISTANCE(str1, str2)`: Returns an integer count of how many single-character edits (insertions, deletions, or substitutions) are needed to turn one string into the other. Lower number = closer match (0 = identical).
- `EDIT_DISTANCE_SIMILARITY(str1, str2)`: Converts edit distance into a 0 to 100 similarity score (higher = closer match).
- `JARO_WINKLER_SIMILARITY(str1, str2)`: Returns a 0 to 100 score that gives extra weight to matching prefixes (the beginning of words). Ideal for short strings and people's names. (Note: `JARO_WINKLER_DISTANCE` is its inverse).

### 4. AI-Assisted T-SQL Authoring (GitHub Copilot & MCP)
- **Where it runs**: GitHub Copilot integrates directly into SQL Server Management Studio (SSMS), VS Code (MSSQL extension), and Microsoft Fabric to write, explain, and tune T-SQL.
- **Grounding with Context**: Copilot generates accurate queries only when grounded in real schema metadata via an active database connection and a `.github/copilot-instructions.md` file (which defines team naming conventions, schema rules, and coding standards).
- **Model Context Protocol (MCP)**: Configured in VS Code via `.vscode/mcp.json` pointing to an `/mcp` endpoint so AI assistants can securely inspect database objects and run governed queries.
- **Security & Governance**:
  - Copilot respects your database login's existing permissions—it cannot bypass RBAC to read restricted tables.
  - Prompts and schema metadata leave your local machine to reach the model—never paste passwords, API keys, or production secrets into prompts, always connect with a least-privilege login, and review AI-generated SQL before deploying to production.

### Quick Exam Cheat Sheet
- Validate an email or strip unwanted characters? → `REGEXP_LIKE` / `REGEXP_REPLACE`.
- Count exact character edits between two strings? → `EDIT_DISTANCE()`.
- Score name similarity while weighting matching prefixes? → `JARO_WINKLER_SIMILARITY()`.
- Enforce team T-SQL conventions for Copilot? → `.github/copilot-instructions.md`.
