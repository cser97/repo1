# DP-800 Core T-SQL


## Contents

- [Specialized Table Types](#specialized-table-types)
  - [1. Temporal Tables (System-Versioned)](#1-temporal-tables-system-versioned)
  - [2. Ledger Tables](#2-ledger-tables)
  - [3. Graph Tables](#3-graph-tables)
  - [4. In-Memory Tables (Memory-Optimized)](#4-in-memory-tables-memory-optimized)
  - [5. External Tables](#5-external-tables)
  - [Quick Summary Comparison](#quick-summary-comparison)
- [Constraints & Numbering](#constraints-numbering)
  - [1. Data Integrity Constraints](#1-data-integrity-constraints)
  - [2. Auto-Numbering: IDENTITY vs. SEQUENCE](#2-auto-numbering-identity-vs-sequence)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Server-Side Logic & Advanced T-SQL](#server-side-logic-advanced-t-sql)
  - [1. Server-Side Programmability Objects](#1-server-side-programmability-objects)
  - [2. CTEs & Window Functions](#2-ctes-window-functions)
  - [3. Error Handling, Transactions & Correlated Subqueries](#3-error-handling-transactions-correlated-subqueries)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Native JSON Handling](#native-json-handling)
  - [1. Reading & Shredding JSON (JSON → SQL)](#1-reading-shredding-json-json-sql)
  - [2. Building & Modifying JSON (SQL → JSON)](#2-building-modifying-json-sql-json)
  - [3. Storing, Querying & Indexing JSON](#3-storing-querying-indexing-json)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Pattern Matching, Fuzzy Matching & AI Authoring](#pattern-matching-fuzzy-matching-ai-authoring)
  - [1. Choosing the Lightest Search Tool](#1-choosing-the-lightest-search-tool)
  - [2. Regular Expressions (Regex) in T-SQL](#2-regular-expressions-regex-in-t-sql)
  - [3. Fuzzy Matching (Typo-Tolerant Resolution)](#3-fuzzy-matching-typo-tolerant-resolution)
  - [4. AI-Assisted T-SQL Authoring (GitHub Copilot & MCP)](#4-ai-assisted-t-sql-authoring-github-copilot-mcp)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)

## Specialized Table Types

In Azure SQL Database, SQL Server 2025, and Microsoft Fabric SQL Database, standard tables store current data on disk. When a workload has special requirements—like tracking history, proving security, or mapping networks—you use Specialized Tables.

### 1. Temporal Tables (System-Versioned)

- What it is: A pair of tables—a current table (holds active data) and a history table (automatically stores old versions of rows whenever they are updated or deleted).
- How it works: You add two datetime2 columns (ValidFrom and ValidTo) and turn on SYSTEM_VERSIONING = ON. The database engine manages these timestamps automatically without custom triggers or code.
- When to use it: Point-in-time reporting (e.g., "What was a product's price last month?"), auditing data changes, or recovering from accidental data updates/deletes.
- Key T-SQL: FOR SYSTEM_TIME AS OF '2026-10-01'

### 2. Ledger Tables

- What it is: A tamper-evident table that uses blockchain-style cryptography to prove data has not been secretly altered.
- How it works: Every transaction is hashed and linked together, generating a cryptographic fingerprint called a database digest. You store this digest outside the database (e.g., in Azure Blob Storage). Later, you can run a verification check against the digest to prove that no one—not even a high-level Database Administrator (DBA)—tampered with the data.
- Two Types:
    - Append-Only: Only allows INSERTs. UPDATE and DELETE are completely blocked (great for payment logs).
    - Updatable: Allows UPDATE and DELETE, while saving all older versions in a cryptographically protected history table.
- When to use it: Strict financial compliance, external audits, and multi-party trust scenarios where you must prove data integrity.

### 3. Graph Tables

- What it is: A table structure designed to model complex, many-to-many relationships (networks).
- How it works: Instead of writing dozens of complex JOINs, you split your data into two table types:
    - Node Tables: Represent entities/nouns (e.g., Person, Product, City).
    - Edge Tables: Represent relationships/verbs connecting two nodes (e.g., Knows, Purchased, LocatedIn).
- When to use it: Social networks, recommendation engines, fraud detection rings, and hierarchical data.
- Key T-SQL: Uses ASCII-arrow syntax inside a MATCH clause: WHERE MATCH(Person1-(Knows)->Person2).

### 4. In-Memory Tables (Memory-Optimized)

- What it is: Tables that live completely in the server's RAM instead of sitting on a traditional hard drive.
- How it works: Traditional disk tables use "locks" and "latches" so two users don't overwrite the same data at the exact same millisecond, which slows down massive traffic. In-Memory tables use lock-free structures and optimistic concurrency, eliminating bottlenecks.
- When to use it: High-frequency trading, extreme e-commerce checkout spikes, IoT data ingestion, and high-throughput session state.

### 5. External Tables

- What it is: A virtual table inside SQL that points to data files sitting outside the database.
- How it works: You define an External Data Source (pointing to Azure Data Lake or Blob Storage) and an External File Format (like Parquet or CSV). You can run standard SELECT queries against those files without ever copying or importing the data into your SQL database.
- When to use it: Data virtualization—querying cold/historical data lakes directly from SQL without paying for duplicate storage or building ETL import pipelines.

### Quick Summary Comparison

- Temporal: Tracks when data changed (Time travel).
- Ledger: Proves nobody cheated (Tamper-evidence).
- Graph: Maps who/what is connected (Networks).
- In-Memory: Eliminates traffic jams (Ultra-fast RAM speed).
- External: Queries outside files without moving them (Data Lake access).

## Constraints & Numbering

Instead of relying on application code to keep data clean, you enforce business rules directly inside the database engine using Constraints. This guarantees that every app or AI agent touching the database follows the exact same rules.

### 1. Data Integrity Constraints


#### Theory

- PRIMARY KEY: Uniquely identifies every row in a table. It automatically blocks duplicate values and NULL (empty) values. A table can only have one primary key.
- UNIQUE: Prevents duplicate values in a column that is not the primary key (e.g., ensuring two users don't register with the same email or external reference ID). Unlike a primary key, a UNIQUE column allows one NULL value.
- FOREIGN KEY: Links two tables together by ensuring a value in a child table (like CustomerID in Orders) points to an existing record in a parent table (Customers).
    - Cascading Deletes (ON DELETE CASCADE): If you delete a parent record, the database automatically deletes all matching child records.
- CHECK: Validates that incoming data meets a custom logical rule (e.g., Quantity > 0).
    - Trap: CHECK does not block NULL values because NULL > 0 evaluates to Unknown, not False. Always pair CHECK with NOT NULL if the field is required.
- DEFAULT: Automatically supplies a fallback value when an INSERT statement omits that column.
    - Trap: If an INSERT explicitly passes NULL, DEFAULT will not override it.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Create constrained table structures, then demonstrate successful and rejected inserts.
-- Before: The Customers and Orders tables do not yet exist.
-- Input: Table definitions plus OrderID, CustomerID, Quantity, and optional CreatedAt values.
-- After: The tables exist, constraints are active, and valid example orders are stored.
-- Result: Valid inserts succeed; CHECK and NOT NULL violations reject the row and return an error.

-- Parent Table
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,                -- Blocks duplicates and NULLs
    Email NVARCHAR(255) UNIQUE NOT NULL        -- Prevents duplicate emails
);

-- Child Table demonstrating all constraints
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT NOT NULL,
    ExternalRef NVARCHAR(50) UNIQUE,           -- Allows one NULL, blocks duplicate strings
    Quantity INT NOT NULL                      -- Both NOT NULL and CHECK are required together
        CHECK (Quantity > 0),                  -- Rejects 0 and negative numbers
    CreatedAt DATETIME2 NOT NULL
        DEFAULT GETUTCDATE(),                  -- Fills current UTC time if column is omitted

    CONSTRAINT FK_Orders_Customers
        FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE CASCADE                      -- Deleting a customer deletes their orders
);

-- Example 1: Triggers DEFAULT (CreatedAt gets current UTC timestamp)
INSERT INTO Orders (OrderID, CustomerID, Quantity)
VALUES (101, 1, 5);

-- Example 2: Fails CHECK constraint (Quantity is 0)
INSERT INTO Orders (OrderID, CustomerID, Quantity)
VALUES (102, 1, 0);

-- Example 3: Fails NOT NULL (DEFAULT does NOT replace an explicit NULL)
INSERT INTO Orders (OrderID, CustomerID, Quantity, CreatedAt)
VALUES (103, 1, 5, NULL);
```


### 2. Auto-Numbering: IDENTITY vs. SEQUENCE

#### Theory

Both IDENTITY and SEQUENCE generate automatic incremental numbers, and both can leave gaps if a transaction fails or rolls back.
- IDENTITY: A column property tied strictly to one single table. It cannot be shared.
- SEQUENCE: An independent database object created outside of any table. Multiple tables can pull numbers from the same sequence to share a single continuous numbering series.

#### Practical Code

A. Using IDENTITY (Single Table Only)
```sql
-- Example walkthrough:
-- Purpose: Insert a new row using the values shown in the VALUES or SELECT input.
-- Before: The target table exists and the row key is not already present.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: One new row is added; generated columns such as IDENTITY values are populated by SQL.
-- Result: Success adds the row; constraint or key violations return an error and no row is inserted.

CREATE TABLE SupportTickets (
    TicketID INT IDENTITY(1, 1) PRIMARY KEY, -- Starts at 1, increments by 1
    Issue NVARCHAR(200) NOT NULL
);

-- TicketID is generated automatically; do not include it in the INSERT
INSERT INTO SupportTickets (Issue)
VALUES ('Login timeout error');
```

B. Using SEQUENCE (Shared Across Multiple Tables)
```sql
-- Example walkthrough:
-- Purpose: Insert a new row using the values shown in the VALUES or SELECT input.
-- Before: The target table exists and the row key is not already present.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: One new row is added; generated columns such as IDENTITY values are populated by SQL.
-- Result: Success adds the row; constraint or key violations return an error and no row is inserted.

-- 1. Create the standalone sequence object
CREATE SEQUENCE GlobalOrderSeq
    AS INT
    START WITH 1000
    INCREMENT BY 1;

-- 2. Attach the same sequence to two separate tables
CREATE TABLE OnlineOrders (
    OrderID INT PRIMARY KEY DEFAULT (NEXT VALUE FOR GlobalOrderSeq),
    Amount DECIMAL(10, 2)
);

CREATE TABLE InStoreOrders (
    OrderID INT PRIMARY KEY DEFAULT (NEXT VALUE FOR GlobalOrderSeq),
    Amount DECIMAL(10, 2)
);

-- OnlineOrders receives OrderID 1000; InStoreOrders receives OrderID 1001
INSERT INTO OnlineOrders (Amount) VALUES (49.99);
INSERT INTO InStoreOrders (Amount) VALUES (19.99);
```

### Quick Exam Cheat Sheet

- Require a positive number and block NULL? → Combine NOT NULL + CHECK (Col > 0).
- Auto-number a single table? → IDENTITY(1,1).
- Share one number series across multiple tables? → CREATE SEQUENCE + NEXT VALUE FOR.
- Need guaranteed gap-free consecutive numbers? → Neither IDENTITY nor SEQUENCE prevents gaps on rolled-back transactions.

## Server-Side Logic & Advanced T-SQL

### 1. Server-Side Programmability Objects

#### Theory

- Views: Saved SELECT queries that simplify complex joins and provide a consistent interface for reports.
    - WITH SCHEMABINDING: Locks the underlying tables so nobody can drop or alter columns that would break the view.
    - Indexed Views: Physically store the view's results on disk to speed up reads, at the cost of extra overhead during writes.
    - Best Practice: Keep views shallow (avoid nesting views more than 2 levels deep) so developers can easily troubleshoot performance.
- Stored Procedures: Packaged multi-step operations (e.g., placing an order, updating stock, logging an audit). They accept input/output parameters and can modify data.
- Functions (UDFs): Reusable logic that returns either a single value (Scalar Function) or a table (Table-Valued Function / TVF).
    - Exam Rule: Inline Table-Valued Functions (iTVFs) perform much better than scalar functions because the query optimizer can merge their logic directly into the outer query.
- Triggers: Code that fires automatically when an INSERT, UPDATE, or DELETE happens on a table.
    - Best Practice: Keep triggers lightweight and ensure they handle multi-row operations (using the virtual inserted and deleted tables), not just single-row updates.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Insert a new row using the values shown in the VALUES or SELECT input.
-- Before: The target table exists and the row key is not already present.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: One new row is added; generated columns such as IDENTITY values are populated by SQL.
-- Result: Success adds the row; constraint or key violations return an error and no row is inserted.

-- 1. View with SCHEMABINDING (prevents breaking changes to Customers table)
CREATE VIEW dbo.vw_ActiveCustomers
WITH SCHEMABINDING
AS
    SELECT CustomerID, FullName, Email
    FROM dbo.Customers
    WHERE IsActive = 1;
GO

-- 2. Inline Table-Valued Function (Preferred over scalar functions for performance)
CREATE FUNCTION dbo.fn_GetCustomerOrders (@CustomerID INT)
RETURNS TABLE
AS
RETURN (
    SELECT OrderID, OrderDate, TotalAmount
    FROM dbo.Orders
    WHERE CustomerID = @CustomerID
);
GO

-- 3. Stored Procedure (Packages multiple steps)
CREATE PROCEDURE dbo.usp_PlaceOrder
    @CustomerID INT,
    @ProductID INT,
    @Qty INT
AS
BEGIN
    UPDATE dbo.Products SET Stock = Stock - @Qty WHERE ProductID = @ProductID;
    INSERT INTO dbo.Orders (CustomerID, ProductID, Quantity) VALUES (@CustomerID, @ProductID, @Qty);
END;
GO
```


### 2. CTEs & Window Functions

#### Theory

- Common Table Expression (CTE): A temporary named result set (WITH Name AS (...)) that exists only for the duration of a single query. It makes code readable and modular, not faster (it does not store data in memory/disk).
- Window Functions (OVER (...)): Perform calculations across a set of rows while keeping every individual row intact (unlike GROUP BY, which collapses rows into summary groups).
    - Ranking Ties (Example values: 100, 100, 80):
        - ROW_NUMBER(): Assigns unique sequential numbers (1, 2, 3).
        - RANK(): Gives ties the same rank and skips the next number (1, 1, 3).
        - DENSE_RANK(): Gives ties the same rank with no gaps (1, 1, 2).
    - Running Totals: Use SUM(...) OVER (PARTITION BY... ORDER BY... ROWS UNBOUNDED PRECEDING) with a unique tie-breaker (like OrderID) so rows with the same date advance one row at a time.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Read data, transform it, and return only the columns requested.
-- Before: The source tables contain data and the WHERE or JOIN inputs are available.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Source data remains unchanged unless the statement also updates or modifies it.
-- Result: SQL returns a tabular result set; JSON or scalar functions may return a single transformed value.

-- Find the top 3 largest orders per customer + a running total of their spending
WITH RankedOrders AS (
    SELECT
        CustomerID,
        OrderID,
        OrderDate,
        TotalAmount,
        -- Rank orders per customer from highest to lowest
        ROW_NUMBER() OVER (
            PARTITION BY CustomerID
            ORDER BY TotalAmount DESC, OrderID ASC
        ) AS RowNum,
        -- Calculate running total chronologically (OrderID breaks date ties)
        SUM(TotalAmount) OVER (
            PARTITION BY CustomerID
            ORDER BY OrderDate ASC, OrderID ASC
            ROWS UNBOUNDED PRECEDING
        ) AS RunningTotal
    FROM dbo.Orders
)
SELECT CustomerID, OrderID, TotalAmount, RunningTotal
FROM RankedOrders
WHERE RowNum <= 3;
```


### 3. Error Handling, Transactions & Correlated Subqueries

#### Theory

- Transactions + TRY...CATCH: Multi-step changes must be "all-or-nothing".
    - SET XACT_ABORT ON: Ensures that runtime errors automatically abort and roll back the entire transaction.
    - XACT_STATE(): Inside CATCH, check IF @@TRANCOUNT > 0 (or XACT_STATE() <> 0) before calling ROLLBACK TRANSACTION.
    - THROW;: Re-raises the exact original error back to the caller without hiding it.
- Correlated Subqueries (EXISTS): An inner query that references a column from the outer query. EXISTS is ideal for checking presence/absence because it stops scanning as soon as it finds the first match.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Insert a new row using the values shown in the VALUES or SELECT input.
-- Before: The target table exists and the row key is not already present.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: One new row is added; generated columns such as IDENTITY values are populated by SQL.
-- Result: Success adds the row; constraint or key violations return an error and no row is inserted.

-- Safe Transaction with Error Handling
CREATE PROCEDURE dbo.usp_SafeTransferStock
    @ProductID INT,
    @Qty INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON; -- Automatically aborts transaction on runtime errors

    BEGIN TRY
        BEGIN TRANSACTION;

        UPDATE dbo.Inventory
        SET Stock = Stock - @Qty
        WHERE ProductID = @ProductID AND Stock >= @Qty;

        -- Business check: ensure a row was actually updated
        IF @@ROWCOUNT = 0
            THROW 50001, 'Insufficient stock or invalid ProductID.', 1;

        INSERT INTO dbo.StockLog (ProductID, ChangeQty, LoggedAt)
        VALUES (@ProductID, -@Qty, GETUTCDATE());

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;
        THROW; -- Passes the exact error back to the calling application
    END CATCH
END;
GO

-- Correlated Subquery using EXISTS: Find customers who have placed at least one order
SELECT c.CustomerID, c.FullName
FROM dbo.Customers AS c
WHERE EXISTS (
    SELECT 1
    FROM dbo.Orders AS o
    WHERE o.CustomerID = c.CustomerID -- References outer table 'c'
);
```

### Quick Exam Cheat Sheet

- Prevent table changes from breaking a view? → WITH SCHEMABINDING.
- Fastest type of user-defined function? → Inline Table-Valued Function (iTVF).
- Ranking with ties and NO gaps (1, 1, 2)? → DENSE_RANK().
- Ensure runtime errors abort a transaction and pass the error up? → SET XACT_ABORT ON + TRY...CATCH + ROLLBACK + THROW;.

## Native JSON Handling

Because APIs and AI models exchange data in JSON, the DP-800 exam heavily tests your ability to read JSON into SQL tables, build JSON payloads from SQL queries, and index JSON efficiently.

### 1. Reading & Shredding JSON (JSON → SQL)


#### Theory

- JSON_VALUE(json, path): Extracts one single scalar value (like a string, number, or boolean). Returns NULL if you point it at an object or array.
- JSON_QUERY(json, path): Extracts an entire JSON object {} or array [].
- OPENJSON(json, path): "Shreds" a JSON array or object into relational rows and columns so you can join, filter, or aggregate it in SQL. Usually paired with CROSS APPLY.
- ISJSON(text): Validates whether a string is properly formatted JSON (returns 1 for valid, 0 for invalid).
- Path Syntax: $ represents the root of the JSON document ($.customer = top-level customer property; $.items = items array).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Read data, transform it, and return only the columns requested.
-- Before: The source tables contain data and the WHERE or JOIN inputs are available.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Source data remains unchanged unless the statement also updates or modifies it.
-- Result: SQL returns a tabular result set; JSON or scalar functions may return a single transformed value.

-- Sample JSON stored in an Orders table (OrderID INT, OrderJson JSON)
-- OrderJson = '{"customer": "Alice", "channel": "web", "items": [{"sku": "A1", "qty": 2}, {"sku": "B2", "qty": 1}]}'

SELECT
    o.OrderID,
    JSON_VALUE(o.OrderJson, '$.customer') AS CustomerName, -- Extracts single string: 'Alice'
    JSON_QUERY(o.OrderJson, '$.items') AS RawItemsArray,   -- Extracts JSON array: '[{"sku":...}]'
    item.SKU,
    item.Quantity
FROM dbo.Orders AS o
CROSS APPLY OPENJSON(o.OrderJson, '$.items')               -- Shreds the 'items' array into rows
WITH (
    SKU NVARCHAR(20) '$.sku',
    Quantity INT '$.qty'
) AS item
WHERE ISJSON(CAST(o.OrderJson AS NVARCHAR(MAX))) = 1;
```

### 2. Building & Modifying JSON (SQL → JSON)


#### Theory

- JSON_OBJECT('key': value,...): Builds a single JSON object {} from key-value pairs.
- JSON_ARRAY(val1, val2,...): Builds a JSON array [] from supplied values.
- JSON_ARRAYAGG(column): Aggregates values from multiple rows into a single JSON array [].
- FOR JSON PATH vs. FOR JSON AUTO:
    - FOR JSON AUTO: Automatically formats query results as JSON based on table joins (quick, minimal control).
    - FOR JSON PATH: Gives full control over nesting and property names using column aliases (e.g., AS 'Customer.Name').
    - WITHOUT_ARRAY_WRAPPER: Removes the outer [... ] brackets when returning a single JSON object.
- JSON_MODIFY(json, path, newValue): Updates, inserts, or deletes a property inside a JSON document and returns the updated JSON.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change existing column values only for rows matching the WHERE predicate.
-- Before: Rows contain the original values.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Matching rows contain the SET values; non-matching rows remain unchanged.
-- Result: The statement reports the affected row count; no matching rows means nothing changes.

-- 1. Build a JSON object per customer containing an array of their Order IDs
SELECT
    c.CustomerID,
    JSON_OBJECT(
        'customer': c.FullName,
        'orderIds': JSON_ARRAYAGG(o.OrderID)
    ) AS CustomerPayload
FROM dbo.Customers AS c
JOIN dbo.Orders AS o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID, c.FullName;

-- 2. Shape a query into nested JSON without outer array brackets
SELECT
    OrderID AS 'order.id',
    TotalAmount AS 'order.total'
FROM dbo.Orders
WHERE OrderID = 101
FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;
-- Output: {"order":{"id":101,"total":49.99}}

-- 3. Update a value inside an existing JSON column
UPDATE dbo.Orders
SET OrderJson = JSON_MODIFY(OrderJson, '$.channel', 'mobile')
WHERE OrderID = 101;
```

### 3. Storing, Querying & Indexing JSON


#### Theory

- Native JSON Data Type: Stores JSON in an optimized binary format (instead of plain NVARCHAR text), automatically validating syntax on insert and speeding up reads.
- Searching JSON:
    - JSON_PATH_EXISTS(json, path): Checks if a property/path exists at all (even if its value is different).
    - JSON_CONTAINS(json, value, path): Checks if a specific value exists at that path.
- Indexing Strategies:
    - Computed Column + Standard Index: Extract a frequently filtered property with JSON_VALUE, cast it to a fixed size/type, and index that column.
    - Native JSON Index (CREATE JSON INDEX): Indexes paths directly inside a native JSON column (requires a clustered primary key on the table).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change an existing table structure or add a database policy.
-- Before: The table has its previous definition or policy state.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The table contains the new column, index, setting, mask, or policy.
-- Result: Future operations follow the updated table behavior.

-- Strategy A: Computed Column + Standard Index (Great for targeted equality searches)
ALTER TABLE dbo.Orders
ADD SalesChannel AS CAST(JSON_VALUE(OrderJson, '$.channel') AS NVARCHAR(20));

CREATE INDEX IX_Orders_SalesChannel ON dbo.Orders(SalesChannel);

-- Strategy B: Native JSON Index (Requires a Clustered Primary Key on the table)
CREATE JSON INDEX IX_Orders_OrderJson ON dbo.Orders(OrderJson);

-- Querying using JSON_PATH_EXISTS and JSON_CONTAINS
SELECT OrderID
FROM dbo.Orders
WHERE JSON_PATH_EXISTS(OrderJson, '$.channel') = 1       -- Checks if 'channel' key exists
  AND JSON_CONTAINS(OrderJson, 'web', '$.channel') = 1;  -- Checks if value equals 'web'
```

### Quick Exam Cheat Sheet

- Extract 1 single value (string/number)? → JSON_VALUE().
- Extract an object {} or array []? → JSON_QUERY().
- Turn a JSON array into SQL rows and columns? → OPENJSON() with CROSS APPLY.
- Check if a key exists vs. check if a specific value matches? → JSON_PATH_EXISTS() vs. JSON_CONTAINS().

## Pattern Matching, Fuzzy Matching & AI Authoring


### 1. Choosing the Lightest Search Tool


#### Theory

On the DP-800 exam, always pick the simplest, lightest search method that solves the business requirement:
- Exact Match (=): Best for unique IDs or codes (CustomerID = 105).
- Wildcards (LIKE) / Full-Text Search: Best for simple substring matching or finding word variations (e.g., run, running, ran).
- Regular Expressions (Regex): Best for validating or cleaning strict structural patterns (like email addresses, phone numbers, or SKUs).
- Fuzzy Matching: Best for typo-tolerant matching and deduplicating messy text (like "Jonathon" vs. "Jonathan").
- Vector Search: Best for semantic meaning when the exact words don't match at all (covered in Domain 3).

### 2. Regular Expressions (Regex) in T-SQL


#### Theory

SQL Server 2025 and Azure SQL include native Regex functions to validate, clean, extract, and count text patterns:
- REGEXP_LIKE(text, pattern): Returns true if the text matches the pattern (used in WHERE or CHECK constraints).
- REGEXP_REPLACE(text, pattern, replacement): Strips out unwanted characters or reformats messy strings.
- REGEXP_SUBSTR(text, pattern): Extracts the matching substring from inside a larger text.
- REGEXP_INSTR(text, pattern): Finds the starting character position where a pattern matches.
- REGEXP_COUNT(text, pattern): Counts how many times a pattern appears in the string.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Read data, transform it, and return only the columns requested.
-- Before: The source tables contain data and the WHERE or JOIN inputs are available.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Source data remains unchanged unless the statement also updates or modifies it.
-- Result: SQL returns a tabular result set; JSON or scalar functions may return a single transformed value.

-- 1. Validate email formats (find badly formatted emails)
SELECT CustomerID, Email
FROM dbo.Customers
WHERE NOT REGEXP_LIKE(Email, '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');

-- 2. Clean phone numbers by stripping out dashes, spaces, and parentheses (keep digits only)
SELECT
    RawPhone,
    REGEXP_REPLACE(RawPhone, '[^0-9]', '') AS CleanDigits
FROM dbo.Contacts;

-- 3. Extract an order code pattern (e.g., 'ORD-12345') from a messy support note
SELECT
    TicketID,
    REGEXP_SUBSTR(Notes, 'ORD-{5}') AS ExtractedOrderCode
FROM dbo.SupportTickets;
```

### 3. Fuzzy Matching (Typo-Tolerant Resolution)


#### Theory

When customer names or addresses come from multiple systems with spelling errors, use T-SQL's native fuzzy matching functions:
- EDIT_DISTANCE(str1, str2): Returns an integer count of how many single-character edits (insertions, deletions, or substitutions) are needed to turn one string into the other. Lower number = closer match (0 = identical).
- EDIT_DISTANCE_SIMILARITY(str1, str2): Converts edit distance into a 0 to 100 similarity score (higher = closer match).
- JARO_WINKLER_SIMILARITY(str1, str2): Returns a 0 to 100 score that gives extra weight to matching prefixes (the beginning of words). Ideal for short strings and people's names. (Note: JARO_WINKLER_DISTANCE is its inverse).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Read data, transform it, and return only the columns requested.
-- Before: The source tables contain data and the WHERE or JOIN inputs are available.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Source data remains unchanged unless the statement also updates or modifies it.
-- Result: SQL returns a tabular result set; JSON or scalar functions may return a single transformed value.

-- Compare two similar names: 'Jonathon' vs 'Jonathan' (1 character difference)
SELECT
    EDIT_DISTANCE('Jonathon', 'Jonathan') AS CharEdits,               -- Returns: 1
    EDIT_DISTANCE_SIMILARITY('Jonathon', 'Jonathan') AS EditScore,    -- Returns: ~88 (0-100 scale)
    JARO_WINKLER_SIMILARITY('Jonathon', 'Jonathan') AS JaroScore;     -- Returns: ~96 (favors matching 'Jonath-' prefix)

-- Find potential duplicate customers in a table
SELECT a.CustomerName AS Name1, b.CustomerName AS Name2
FROM dbo.Customers AS a
JOIN dbo.Customers AS b
    ON a.CustomerID < b.CustomerID
WHERE JARO_WINKLER_SIMILARITY(a.CustomerName, b.CustomerName) >= 90;
```

### 4. AI-Assisted T-SQL Authoring (GitHub Copilot & MCP)


#### Theory

- Where it runs: GitHub Copilot integrates directly into SQL Server Management Studio (SSMS), VS Code (MSSQL extension), and Microsoft Fabric to write, explain, and tune T-SQL.
- Grounding with Context: Copilot generates accurate queries only when grounded in real schema metadata via an active database connection and a.github/copilot-instructions.md file (which defines team naming conventions, schema rules, and coding standards).
- Model Context Protocol (MCP): Configured in VS Code via.vscode/mcp.json pointing to an /mcp endpoint so AI assistants can securely inspect database objects and run governed queries.
- Security & Governance:
    - Copilot respects your database login's existing permissions—it cannot bypass RBAC to read restricted tables.
    - Prompts and schema metadata leave your local machine to reach the model—never paste passwords, API keys, or production secrets into prompts, always connect with a least-privilege login, and review AI-generated SQL before deploying to production.

#### Practical Config Example

> **Before:** VS Code has no SQL MCP server entry.  
> **Input:** The server name, transport type, and MCP endpoint URL.  
> **After:** VS Code can register the SQL MCP server.  
> **Result:** Copilot and MCP-capable tools can send governed requests through the configured endpoint.

```json
{
  "servers": {
    "sql-mcp-server": {
      "type": "http",
      "url": "https://azurecontainerapps.io"
    }
  }
}
```

### Quick Exam Cheat Sheet

- Validate an email or strip unwanted characters? → REGEXP_LIKE / REGEXP_REPLACE.
- Count exact character edits between two strings? → EDIT_DISTANCE().
- Score name similarity while weighting matching prefixes? → JARO_WINKLER_SIMILARITY().
- Enforce team T-SQL conventions for Copilot? →.github/copilot-instructions.md.
