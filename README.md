DP-800 Study Notes: Specialized Table Types

In Azure SQL Database, SQL Server 2025, and Microsoft Fabric SQL Database, standard tables store current data on disk. When a workload has special requirements—like tracking history, proving security, or mapping networks—you use Specialized Tables.

1. Temporal Tables (System-Versioned)

• What it is: A pair of tables—a current table (holds active data) and a history table (automatically stores old versions of rows whenever they are updated or deleted) [0.1.320–0.1.321] (36:39).
• How it works: You add two datetime2 columns (ValidFrom and ValidTo) and turn on SYSTEM_VERSIONING = ON [0.1.321–0.1.323]. The database engine manages these timestamps automatically without custom triggers or code [0.1.322–0.1.324].
• When to use it: Point-in-time reporting (e.g., "What was a product's price last month?"), auditing data changes, or recovering from accidental data updates/deletes [0.1.318–0.1.321] (34:55).
• Key T-SQL: FOR SYSTEM_TIME AS OF '2026-10-01' [0.1.325–0.1.326]

2. Ledger Tables

• What it is: A tamper-evident table that uses blockchain-style cryptography to prove data has not been secretly altered (35:13).
• How it works: Every transaction is hashed and linked together, generating a cryptographic fingerprint called a database digest (44:54). You store this digest outside the database (e.g., in Azure Blob Storage) (44:54). Later, you can run a verification check against the digest to prove that no one—not even a high-level Database Administrator (DBA)—tampered with the data [0.1.338–0.1.339] (36:58).
• Two Types:
	• Append-Only: Only allows INSERTs [0.1.335–0.1.336]. UPDATE and DELETE are completely blocked (great for payment logs) [0.1.335–0.1.336].
	• Updatable: Allows UPDATE and DELETE, while saving all older versions in a cryptographically protected history table (44:40).
• When to use it: Strict financial compliance, external audits, and multi-party trust scenarios where you must prove data integrity (36:58).

3. Graph Tables

• What it is: A table structure designed to model complex, many-to-many relationships (networks) [0.1.277–0.1.278].
• How it works: Instead of writing dozens of complex JOINs, you split your data into two table types:
	• Node Tables: Represent entities/nouns (e.g., Person, Product, City) (45:24).
	• Edge Tables: Represent relationships/verbs connecting two nodes (e.g., Knows, Purchased, LocatedIn) [0.1.341–0.1.342].
• When to use it: Social networks, recommendation engines, fraud detection rings, and hierarchical data [0.1.277–0.1.278].
• Key T-SQL: Uses ASCII-arrow syntax inside a MATCH clause: WHERE MATCH(Person1-(Knows)->Person2) [0.1.342–0.1.343].

4. In-Memory Tables (Memory-Optimized)

• What it is: Tables that live completely in the server's RAM instead of sitting on a traditional hard drive [0.1.279–0.1.280].
• How it works: Traditional disk tables use "locks" and "latches" so two users don't overwrite the same data at the exact same millisecond, which slows down massive traffic. In-Memory tables use lock-free structures and optimistic concurrency, eliminating bottlenecks.
• When to use it: High-frequency trading, extreme e-commerce checkout spikes, IoT data ingestion, and high-throughput session state (35:42).

5. External Tables

• What it is: A virtual table inside SQL that points to data files sitting outside the database [0.1.280–0.1.281] (37:41).
• How it works: You define an External Data Source (pointing to Azure Data Lake or Blob Storage) and an External File Format (like Parquet or CSV) [0.1.280–0.1.281] (37:41). You can run standard SELECT queries against those files without ever copying or importing the data into your SQL database [0.1.280–0.1.281] (37:41).
• When to use it: Data virtualization—querying cold/historical data lakes directly from SQL without paying for duplicate storage or building ETL import pipelines [0.1.280–0.1.281] (37:41).

Quick Summary Comparison

• Temporal: Tracks when data changed (Time travel) (36:48).
• Ledger: Proves nobody cheated (Tamper-evidence) (36:58).
• Graph: Maps who/what is connected (Networks) [0.1.341–0.1.342] (35:24).
• In-Memory: Eliminates traffic jams (Ultra-fast RAM speed) (35:42).
• External: Queries outside files without moving them (Data Lake access) [0.1.280–0.1.281] (37:41).




=>Constraints & Numbering

Instead of relying on application code to keep data clean, you enforce business rules directly inside the database engine using Constraints [0.1.296–0.1.298]. This guarantees that every app or AI agent touching the database follows the exact same rules [0.1.297–0.1.298].

1. Data Integrity Constraints


Theory

• PRIMARY KEY: Uniquely identifies every row in a table [0.1.299–0.1.300]. It automatically blocks duplicate values and NULL (empty) values. A table can only have one primary key.
• UNIQUE: Prevents duplicate values in a column that is not the primary key (e.g., ensuring two users don't register with the same email or external reference ID) [0.1.300–0.1.302]. Unlike a primary key, a UNIQUE column allows one NULL value.
• FOREIGN KEY: Links two tables together by ensuring a value in a child table (like CustomerID in Orders) points to an existing record in a parent table (Customers) [0.1.302–0.1.303].
	• Cascading Deletes (ON DELETE CASCADE): If you delete a parent record, the database automatically deletes all matching child records [0.1.303–0.1.304].
• CHECK: Validates that incoming data meets a custom logical rule (e.g., Quantity > 0) [0.1.305–0.1.306].
	• Trap: CHECK does not block NULL values because NULL > 0 evaluates to Unknown, not False [0.1.307–0.1.308]. Always pair CHECK with NOT NULL if the field is required [0.1.306–0.1.307].
• DEFAULT: Automatically supplies a fallback value when an INSERT statement omits that column [0.1.309–0.1.310].
	• Trap: If an INSERT explicitly passes NULL, DEFAULT will not override it [0.1.310–0.1.311].

Practical Code

sql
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
Use code with caution.



2. Auto-Numbering: IDENTITY vs. SEQUENCE

Theory

Both IDENTITY and SEQUENCE generate automatic incremental numbers, and both can leave gaps if a transaction fails or rolls back [0.1.315–0.1.317].
• IDENTITY: A column property tied strictly to one single table (40:58). It cannot be shared.
• SEQUENCE: An independent database object created outside of any table [0.1.313–0.1.314]. Multiple tables can pull numbers from the same sequence to share a single continuous numbering series [0.1.313–0.1.315].

Practical Code

A. Using IDENTITY (Single Table Only)
sql
CREATE TABLE SupportTickets (
    TicketID INT IDENTITY(1, 1) PRIMARY KEY, -- Starts at 1, increments by 1
    Issue NVARCHAR(200) NOT NULL
);

-- TicketID is generated automatically; do not include it in the INSERT
INSERT INTO SupportTickets (Issue) 
VALUES ('Login timeout error');
Use code with caution.

B. Using SEQUENCE (Shared Across Multiple Tables)
sql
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
Use code with caution.

Quick Exam Cheat Sheet

• Require a positive number and block NULL? → Combine NOT NULL + CHECK (Col > 0) [0.1.306–0.1.307].
• Auto-number a single table? → IDENTITY(1,1).
• Share one number series across multiple tables? → CREATE SEQUENCE + NEXT VALUE FOR [0.1.312–0.1.315].
• Need guaranteed gap-free consecutive numbers? → Neither IDENTITY nor SEQUENCE prevents gaps on rolled-back transactions [0.1.316–0.1.317].




DP-800 Study Notes: Server-Side Logic & Advanced T-SQL

1. Server-Side Programmability Objects

Theory

• Views: Saved SELECT queries that simplify complex joins and provide a consistent interface for reports [0.1.348–0.1.350].
	• WITH SCHEMABINDING: Locks the underlying tables so nobody can drop or alter columns that would break the view [0.1.350–0.1.351].
	• Indexed Views: Physically store the view's results on disk to speed up reads, at the cost of extra overhead during writes (47:11).
	• Best Practice: Keep views shallow (avoid nesting views more than 2 levels deep) so developers can easily troubleshoot performance [0.1.366–0.1.367].
• Stored Procedures: Packaged multi-step operations (e.g., placing an order, updating stock, logging an audit) [0.1.352–0.1.354]. They accept input/output parameters and can modify data (47:33).
• Functions (UDFs): Reusable logic that returns either a single value (Scalar Function) or a table (Table-Valued Function / TVF) [0.1.358–0.1.361].
	• Exam Rule: Inline Table-Valued Functions (iTVFs) perform much better than scalar functions because the query optimizer can merge their logic directly into the outer query [0.1.360–0.1.361].
• Triggers: Code that fires automatically when an INSERT, UPDATE, or DELETE happens on a table [0.1.361–0.1.365].
	• Best Practice: Keep triggers lightweight and ensure they handle multi-row operations (using the virtual inserted and deleted tables), not just single-row updates (48:52).

Practical Code

sql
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
Use code with caution.


2. CTEs & Window Functions

Theory

• Common Table Expression (CTE): A temporary named result set (WITH Name AS (...)) that exists only for the duration of a single query [0.1.371–0.1.372]. It makes code readable and modular, not faster (it does not store data in memory/disk) [0.1.372–0.1.374].
• Window Functions (OVER (...)): Perform calculations across a set of rows while keeping every individual row intact (unlike GROUP BY, which collapses rows into summary groups) [0.1.390–0.1.391].
	• Ranking Ties (Example values: 100, 100, 80): (51:03)
		• ROW_NUMBER(): Assigns unique sequential numbers (1, 2, 3) [0.1.379–0.1.380].
		• RANK(): Gives ties the same rank and skips the next number (1, 1, 3) [0.1.380–0.1.383].
		• DENSE_RANK(): Gives ties the same rank with no gaps (1, 1, 2) [0.1.380–0.1.381].
	• Running Totals: Use SUM(...) OVER (PARTITION BY ... ORDER BY ... ROWS UNBOUNDED PRECEDING) with a unique tie-breaker (like OrderID) so rows with the same date advance one row at a time [0.1.385–0.1.389].

Practical Code

sql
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
Use code with caution.


3. Error Handling, Transactions & Correlated Subqueries

Theory

• Transactions + TRY...CATCH: Multi-step changes must be "all-or-nothing" [0.1.392–0.1.395].
	• SET XACT_ABORT ON: Ensures that runtime errors automatically abort and roll back the entire transaction [0.1.398–0.1.399].
	• XACT_STATE(): Inside CATCH, check IF @@TRANCOUNT > 0 (or XACT_STATE() <> 0) before calling ROLLBACK TRANSACTION [0.1.396–0.1.397].
	• THROW;: Re-raises the exact original error back to the caller without hiding it [0.1.397–0.1.398].
• Correlated Subqueries (EXISTS): An inner query that references a column from the outer query [0.1.401–0.1.402]. EXISTS is ideal for checking presence/absence because it stops scanning as soon as it finds the first match (54:47).

Practical Code

sql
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
Use code with caution.

Quick Exam Cheat Sheet

• Prevent table changes from breaking a view? → WITH SCHEMABINDING [0.1.350–0.1.351].
• Fastest type of user-defined function? → Inline Table-Valued Function (iTVF) [0.1.360–0.1.361].
• Ranking with ties and NO gaps (1, 1, 2)? → DENSE_RANK() [0.1.380–0.1.381].
• Ensure runtime errors abort a transaction and pass the error up? → SET XACT_ABORT ON + TRY...CATCH + ROLLBACK + THROW; [0.1.396–0.1.399].





DP-800 Study Notes: Native JSON Handling

Because APIs and AI models exchange data in JSON, the DP-800 exam heavily tests your ability to read JSON into SQL tables, build JSON payloads from SQL queries, and index JSON efficiently [0.1.409–0.1.411] (15:52).

1. Reading & Shredding JSON (JSON → SQL)


Theory

• JSON_VALUE(json, path): Extracts one single scalar value (like a string, number, or boolean) [0.1.413–0.1.414]. Returns NULL if you point it at an object or array.
• JSON_QUERY(json, path): Extracts an entire JSON object {} or array [] (56:53).
• OPENJSON(json, path): "Shreds" a JSON array or object into relational rows and columns so you can join, filter, or aggregate it in SQL [0.1.415–0.1.417] (1:00:35). Usually paired with CROSS APPLY (1:00:02).
• ISJSON(text): Validates whether a string is properly formatted JSON (returns 1 for valid, 0 for invalid) [0.1.417–0.1.418].
• Path Syntax: $ represents the root of the JSON document ($.customer = top-level customer property; $.items = items array) [0.1.434–0.1.435].

Practical Code

sql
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
Use code with caution.

2. Building & Modifying JSON (SQL → JSON)


Theory

• JSON_OBJECT('key': value, ...): Builds a single JSON object {} from key-value pairs (57:34).
• JSON_ARRAY(val1, val2, ...): Builds a JSON array [] from supplied values [0.1.420–0.1.422].
• JSON_ARRAYAGG(column): Aggregates values from multiple rows into a single JSON array [] [0.1.422–0.1.423].
• FOR JSON PATH vs. FOR JSON AUTO:
	• FOR JSON AUTO: Automatically formats query results as JSON based on table joins (quick, minimal control) [0.1.424–0.1.426].
	• FOR JSON PATH: Gives full control over nesting and property names using column aliases (e.g., AS 'Customer.Name') [0.1.423–0.1.424, 0.1.427–0.1.428].
	• WITHOUT_ARRAY_WRAPPER: Removes the outer [ ... ] brackets when returning a single JSON object [0.1.429–0.1.430].
• JSON_MODIFY(json, path, newValue): Updates, inserts, or deletes a property inside a JSON document and returns the updated JSON [0.1.428–0.1.429].

Practical Code

sql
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
Use code with caution.

3. Storing, Querying & Indexing JSON


Theory

• Native JSON Data Type: Stores JSON in an optimized binary format (instead of plain NVARCHAR text), automatically validating syntax on insert and speeding up reads [0.1.426–0.1.427].
• Searching JSON:
	• JSON_PATH_EXISTS(json, path): Checks if a property/path exists at all (even if its value is different) [0.1.453–0.1.455].
	• JSON_CONTAINS(json, value, path): Checks if a specific value exists at that path [0.1.451–0.1.455].
• Indexing Strategies:
	• Computed Column + Standard Index: Extract a frequently filtered property with JSON_VALUE, cast it to a fixed size/type, and index that column [0.1.447–0.1.449].
	• Native JSON Index (CREATE JSON INDEX): Indexes paths directly inside a native JSON column (requires a clustered primary key on the table) [0.1.449–0.1.451].

Practical Code

sql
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
Use code with caution.

Quick Exam Cheat Sheet

• Extract 1 single value (string/number)? → JSON_VALUE() [0.1.413–0.1.414].
• Extract an object {} or array []? → JSON_QUERY() (56:53).
• Turn a JSON array into SQL rows and columns? → OPENJSON() with CROSS APPLY [0.1.415–0.1.417] (1:00:02).
• Check if a key exists vs. check if a specific value matches? → JSON_PATH_EXISTS() vs. JSON_CONTAINS() [0.1.451–0.1.455].






DP-800 Study Notes: Pattern Matching, Fuzzy Matching & AI Authoring


1. Choosing the Lightest Search Tool


Theory

On the DP-800 exam, always pick the simplest, lightest search method that solves the business requirement [0.1.457–0.1.467, 0.1.567–0.1.569]:
• Exact Match (=): Best for unique IDs or codes (CustomerID = 105) (1:03:59).
• Wildcards (LIKE) / Full-Text Search: Best for simple substring matching or finding word variations (e.g., run, running, ran) [0.1.460–0.1.461].
• Regular Expressions (Regex): Best for validating or cleaning strict structural patterns (like email addresses, phone numbers, or SKUs) [0.1.482–0.1.494] (1:04:24).
• Fuzzy Matching: Best for typo-tolerant matching and deduplicating messy text (like "Jonathon" vs. "Jonathan") [0.1.465–0.1.466, 0.1.494–0.1.499].
• Vector Search: Best for semantic meaning when the exact words don't match at all (covered in Domain 3) [0.1.466–0.1.467].

2. Regular Expressions (Regex) in T-SQL


Theory

SQL Server 2025 and Azure SQL include native Regex functions to validate, clean, extract, and count text patterns:
• REGEXP_LIKE(text, pattern): Returns true if the text matches the pattern (used in WHERE or CHECK constraints) [0.1.482–0.1.483].
• REGEXP_REPLACE(text, pattern, replacement): Strips out unwanted characters or reformats messy strings [0.1.483–0.1.485].
• REGEXP_SUBSTR(text, pattern): Extracts the matching substring from inside a larger text [0.1.485–0.1.486].
• REGEXP_INSTR(text, pattern): Finds the starting character position where a pattern matches [0.1.486–0.1.487].
• REGEXP_COUNT(text, pattern): Counts how many times a pattern appears in the string (1:07:45).

Practical Code

sql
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
    REGEXP_SUBSTR(Notes, 'ORD-[0-9]{5}') AS ExtractedOrderCode
FROM dbo.SupportTickets;
Use code with caution.

3. Fuzzy Matching (Typo-Tolerant Resolution)


Theory

When customer names or addresses come from multiple systems with spelling errors, use T-SQL's native fuzzy matching functions [0.1.494–0.1.499]:
• EDIT_DISTANCE(str1, str2): Returns an integer count of how many single-character edits (insertions, deletions, or substitutions) are needed to turn one string into the other [0.1.501–0.1.503]. Lower number = closer match (0 = identical).
• EDIT_DISTANCE_SIMILARITY(str1, str2): Converts edit distance into a 0 to 100 similarity score (higher = closer match) [0.1.503–0.1.504].
• JARO_WINKLER_SIMILARITY(str1, str2): Returns a 0 to 100 score that gives extra weight to matching prefixes (the beginning of words) [0.1.505–0.1.506]. Ideal for short strings and people's names (1:10:25). (Note: JARO_WINKLER_DISTANCE is its inverse).

Practical Code

sql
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
Use code with caution.

4. AI-Assisted T-SQL Authoring (GitHub Copilot & MCP)


Theory

• Where it runs: GitHub Copilot integrates directly into SQL Server Management Studio (SSMS), VS Code (MSSQL extension), and Microsoft Fabric to write, explain, and tune T-SQL [0.1.509–0.1.510] (1:13:08).
• Grounding with Context: Copilot generates accurate queries only when grounded in real schema metadata via an active database connection and a .github/copilot-instructions.md file (which defines team naming conventions, schema rules, and coding standards) [0.1.513–0.1.518, 0.1.528–0.1.530].
• Model Context Protocol (MCP): Configured in VS Code via .vscode/mcp.json pointing to an /mcp endpoint so AI assistants can securely inspect database objects and run governed queries [0.1.531–0.1.535].
• Security & Governance:
	• Copilot respects your database login's existing permissions—it cannot bypass RBAC to read restricted tables [0.1.518–0.1.521].
	• Prompts and schema metadata leave your local machine to reach the model—never paste passwords, API keys, or production secrets into prompts, always connect with a least-privilege login, and review AI-generated SQL before deploying to production [0.1.521–0.1.523, 0.1.535–0.1.541].

Practical Config Example (.vscode/mcp.json)

json
{
  "servers": {
    "sql-mcp-server": {
      "type": "http",
      "url": "https://azurecontainerapps.io"
    }
  }
}
Use code with caution.

Quick Exam Cheat Sheet

• Validate an email or strip unwanted characters? → REGEXP_LIKE / REGEXP_REPLACE [0.1.482–0.1.484].
• Count exact character edits between two strings? → EDIT_DISTANCE() [0.1.501–0.1.502].
• Score name similarity while weighting matching prefixes? → JARO_WINKLER_SIMILARITY() [0.1.505–0.1.506].
• Enforce team T-SQL conventions for Copilot? → .github/copilot-instructions.md [0.1.528–0.1.530].




DP-800 Study Notes: Data Protection & Least Privilege Security

An AI application is only as secure as the database underneath it [0.1.634–0.1.636]. On the exam, the fastest way to pick the right security feature is to ask: "Who am I trying to hide data from?" [0.1.658–0.1.660]

1. Choosing the Right Data Protection Feature


Theory


Feature	Who It Protects From	How It Works
Always Encrypted	Privileged Insiders (DBAs, Cloud Admins) [0.1.660–0.1.664] (1:31:14).	The client app driver encrypts sensitive PII (like SSNs or card numbers) before sending it to SQL [0.1.664–0.1.666, 0.1.688–0.1.689]. The database only stores scrambled ciphertext and never holds the encryption keys (keys stay in Azure Key Vault or a client certificate store) [0.1.663–0.1.664, 0.1.689–0.1.692].
Dynamic Data Masking (DDM)	Application Users / AI Agents (e.g., support agents seeing jXXX@XXXX.com) [0.1.667–0.1.669, 0.1.676–0.1.677, 0.1.716–0.1.718].	Data is stored normally in plain text on disk, but SQL masks the output in query results [0.1.721–0.1.722]. Users with the UNMASK permission (like Finance) still see real values [0.1.719–0.1.721]. Not true encryption—does not hide data from DBAs [0.1.675–0.1.676, 0.1.680–0.1.683].
Row-Level Security (RLS)	Other Tenants / Unauthorized Users [0.1.670–0.1.672].	Silently filters out entire rows based on who is logged in (using SESSION_CONTEXT or USER_NAME()), without requiring app code changes [0.1.672–0.1.674, 0.1.706–0.1.711].


Always Encrypted Types (Exam Must-Know):

• Deterministic: Always produces the same encrypted output for the same input [0.1.692–0.1.693]. Allows equality lookups (WHERE SSN = @ssn), joins, and grouping, but is slightly less secure against pattern guessing [0.1.693–0.1.694].
• Randomized: Produces a different encrypted output every time (maximum security) (1:33:18). Cannot be searched or filtered unless you enable Always Encrypted with Secure Enclaves (a protected memory region where rich range/pattern searches run safely) [0.1.695–0.1.700].

Practical Code

sql
-- 1. Dynamic Data Masking (Hide full email from support agents; Finance sees real data)
ALTER TABLE dbo.Customers
ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');

GRANT UNMASK TO FinanceRole; -- Allows FinanceRole to view unmasked values

-- 2. Row-Level Security (Multi-tenant isolation: Tenant A never sees Tenant B's rows)
-- Step A: Create an inline table-valued filter function with SCHEMABINDING
CREATE FUNCTION dbo.fn_TenantFilter(@TenantID INT)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN SELECT 1 AS fn_Result
WHERE @TenantID = CAST(SESSION_CONTEXT(N'TenantID') AS INT);
GO

-- Step B: Attach the function to the Orders table via a Security Policy
CREATE SECURITY POLICY dbo.TenantSecurityPolicy
ADD FILTER PREDICATE dbo.fn_TenantFilter(TenantID) ON dbo.Orders
WITH (STATE = ON);
Use code with caution.

2. Least Privilege Permissions & Passwordless Identity


Theory

• Permission Rules (GRANT, DENY, REVOKE):
	• GRANT gives permission; REVOKE removes a prior grant/deny; DENY explicitly blocks permission [0.1.732–0.1.733].
	• Golden Rule: DENY always overrides GRANT (1:37:44). Even if a user belongs to a role granted SELECT on an entire schema, denying them on one table blocks access to that table [0.1.734–0.1.736].
	• Stored Procedure Pattern: If an app should run business logic without reading or writing tables directly, grant EXECUTE only on the stored procedure—do not grant SELECT/INSERT on the underlying tables [0.1.739–0.1.741, 0.1.747–0.1.749].
• Passwordless Authentication (Zero Secrets in Code):
	• Managed Identity (Entra ID): Always the #1 choice when Azure apps or services connect to Azure SQL [0.1.755–0.1.757] (1:41:02). Azure handles short-lived tokens automatically—no passwords exist to leak or rotate (1:40:20).
	• Azure Key Vault: Store third-party API keys or secrets that cannot use Managed Identity here, and let the app read them via Managed Identity [0.1.758–0.1.760].
	• Database Scoped Credential: Used when the SQL database itself calls out to an external endpoint (like Azure OpenAI) so API keys never appear in T-SQL scripts [0.1.760–0.1.762] (1:41:08).

Practical Code

sql
-- 1. Least Privilege: App can run a stored procedure, but cannot touch the underlying table
GRANT EXECUTE ON dbo.usp_PlaceOrder TO WebAppRole;
DENY SELECT, INSERT, UPDATE, DELETE ON dbo.Orders TO WebAppRole;

-- 2. Database Scoped Credential (Allows SQL to call Azure OpenAI without hardcoded keys)
CREATE DATABASE SCOPED CREDENTIAL [https://azure.com]
WITH IDENTITY = 'Managed Identity';
Use code with caution.

Quick Exam Cheat Sheet

• Hide sensitive data from DBAs / Cloud Admins? → Always Encrypted (Deterministic = equality searches; Randomized + Secure Enclave = range/pattern searches) [0.1.698–0.1.700] (1:31:14).
• Partially hide data from app users (e.g., XXXX-1234)? → Dynamic Data Masking + GRANT UNMASK [0.1.676–0.1.677, 0.1.725–0.1.727].
• Filter rows per user/tenant automatically? → Row-Level Security (RLS) (Filter Function + Security Policy) [0.1.671–0.1.672, 0.1.723–0.1.725].
• User has GRANT via one role and DENY via another? → DENY wins [0.1.734–0.1.735] (1:39:10).
• App needs to modify data via a stored procedure without table access? → GRANT EXECUTE only (1:38:16).



DP-800 Study Notes: Performance Diagnostics & Concurrency

When an AI app or database slows down, the DP-800 exam tests whether you can pick the right diagnostic tool based on when the problem happened, read execution plan warnings, and fix locking/parameter sniffing issues [0.1.767–0.1.784, 0.1.817–0.1.830].

1. Choosing the Right Diagnostic Tool


Theory

• Query Store (The Flight Recorder — Past History): Captures query execution plans and runtime metrics over time [0.1.770–0.1.773]. Use it when a query used to be fast and suddenly slowed down after a deployment or update [0.1.769–0.1.770, 0.1.782–0.1.783]. It lets you force the last known good plan without changing application code [0.1.811–0.1.812] (1:42:08).
• Dynamic Management Views / DMVs (Live Radar — Right Now): Show what is actively running or blocked at this exact second (sys.dm_exec_requests, sys.dm_os_waiting_tasks) [0.1.774–0.1.776].
	• Exam Trap: DMVs do not keep history (1:43:12). If a query slowed down yesterday, DMVs cannot explain why—use Query Store [0.1.782–0.1.783].
• Execution Plans (One Specific Query): A step-by-step map of how SQL retrieved data [0.1.776–0.1.778]. Look for 4 Red Flags:
	1. Table/Index Scans instead of Seeks: Reading every single row instead of jumping straight to matching rows [0.1.786–0.1.787].
	2. Thick Arrows: Massive row counts flowing into expensive operators like Sort or Hash Match [0.1.788–0.1.790].
	3. Yellow Warning Triangles (CONVERT_IMPLICIT): Usually caused by a data type mismatch (e.g., passing an NVARCHAR Unicode parameter against an indexed VARCHAR or INT column), forcing SQL to scan every row instead of using the index [0.1.791–0.1.793, 0.1.797–0.1.798]. Fix the data type mismatch in the query/app—do not add another index [0.1.800–0.1.802].
	4. Estimated vs. Actual Row Gaps: The optimizer guessed 10 rows but got 2 million (caused by stale statistics or parameter sniffing) [0.1.793–0.1.796].

Practical Code

sql
-- 1. Live Radar (DMV): Find active queries and see who is blocking whom right now
SELECT 
    session_id,
    blocking_session_id,
    status,
    wait_type,
    wait_time,
    DB_NAME(database_id) AS DatabaseName
FROM sys.dm_exec_requests
WHERE session_id > 50;

-- 2. Flight Recorder (Query Store): Force a known good plan without changing app code
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 108;

-- 3. Fix Implicit Conversion Warning: Match parameter data type to the indexed column type
-- BAD (Causes CONVERT_IMPLICIT scan if CustomerCode is VARCHAR):
-- SELECT * FROM dbo.Customers WHERE CustomerCode = N'CUST100';

-- GOOD (Uses fast Index Seek):
SELECT CustomerID, FullName FROM dbo.Customers WHERE CustomerCode = 'CUST100';
Use code with caution.

2. Parameter Sniffing


Theory

When a stored procedure runs for the first time, SQL builds and caches an execution plan tailored to that first parameter value [0.1.804–0.1.805]. If your data is lopsided (e.g., a small shop with 10 orders runs first, caching a lightweight "bicycle" plan, and then a massive distributor with 10 million orders runs next), the huge query gets stuck using the slow "bicycle" plan [0.1.806–0.1.810].
• 4 Ways to Fix Parameter Sniffing:
	1. OPTION (RECOMPILE): Builds a fresh plan on every call [0.1.810–0.1.811]. Trade-off: Most accurate, but burns extra CPU compile time on every execution [0.1.810–0.1.811] (1:47:06).
	2. OPTION (OPTIMIZE FOR UNKNOWN) / OPTIMIZE FOR (@param = val): Tells SQL to build a steady, middle-ground plan based on average statistics [0.1.811–0.1.812].
	3. Query Store Plan Forcing: Pin a stable plan in Query Store when no code changes are allowed [0.1.811–0.1.812] (1:47:13).
	4. Parameter Sensitive Plan (PSP) Optimization: Modern engine feature (SQL Server 2022+/2025 & Azure SQL) that automatically caches multiple plans for different data sizes [0.1.812–0.1.813].

Practical Code

sql
-- Option A: Force a fresh plan every time (best for infrequent, heavy reporting queries)
SELECT OrderID, TotalAmount
FROM dbo.Orders
WHERE CustomerID = @CustomerID
OPTION (RECOMPILE);

-- Option B: Use average statistics instead of sniffing the first parameter value
SELECT OrderID, TotalAmount
FROM dbo.Orders
WHERE CustomerID = @CustomerID
OPTION (OPTIMIZE FOR UNKNOWN);
Use code with caution.

3. Concurrency, Isolation Levels & Deadlocks


Theory

• Read Committed Snapshot Isolation (RCSI): Enabled by default in Azure SQL Database [0.1.818–0.1.819, 0.1.827–0.1.828]. Readers see the last committed version of a row using row versioning instead of waiting on locks—meaning readers do not block writers, and writers do not block readers [0.1.819–0.1.820] (1:48:43).
• Stricter Isolation Levels (REPEATABLE READ, SERIALIZABLE): Hold locks longer to prevent phantom/non-repeatable reads, which increases blocking [0.1.821–0.1.822] (1:48:58).
• Deadlocks (Error 1205): A circular lock dependency where Session A holds Orders and waits for Inventory, while Session B holds Inventory and waits for Orders [0.1.823–0.1.825] (1:48:52). SQL automatically kills one session ("deadlock victim") and throws Error 1205 [0.1.824–0.1.825].
	• How to Prevent Deadlocks: Keep transactions short and always access tables in the exact same order across all procedures (1:48:24).
• Recommended Database Defaults: Keep Query Store ON, Automatic Tuning ON, Latest Compatibility Level, and a sensible MAXDOP (Maximum Degree of Parallelism—caps how many CPU cores one query can grab) [0.1.742–0.1.745, 0.1.749–0.1.750].

Practical Code

sql
-- Preventing Deadlocks: Always touch tables in the same consistent order (Orders -> Inventory)
-- Procedure 1:
BEGIN TRANSACTION;
    UPDATE dbo.Orders SET Status = 'Processing' WHERE OrderID = 101;
    UPDATE dbo.Inventory SET Stock = Stock - 1 WHERE ProductID = 55;
COMMIT TRANSACTION;

-- Procedure 2 (Follows the exact same table order to prevent Error 1205 deadlocks):
BEGIN TRANSACTION;
    UPDATE dbo.Orders SET Notes = 'Priority' WHERE OrderID = 101;
    UPDATE dbo.Inventory SET Reserved = Reserved + 1 WHERE ProductID = 55;
COMMIT TRANSACTION;
Use code with caution.

Quick Exam Cheat Sheet

• Query slowed down after Tuesday's release, no code changes allowed? → Force the last good plan in Query Store [0.1.980–0.1.982].
• Database is blocked right now—who is the head blocker? → Query sys.dm_exec_requests (blocking_session_id) [0.1.774–0.1.776, 0.1.822–0.1.823].
• Yellow triangle (CONVERT_IMPLICIT) in execution plan? → Fix the data type mismatch (do not add an index) [0.1.791–0.1.793, 0.1.800–0.1.802].
• Readers blocking writers in Azure SQL? → Azure SQL defaults to RCSI so readers don't block writers [0.1.827–0.1.828].
• Error 1205? → Deadlock; fix with short transactions and consistent table access order [0.1.829–0.1.830].









DP-800 Study Notes: Storage Indexes & Table Partitioning

When tables grow to hundreds of millions or billions of rows, how data is physically stored and divided on disk determines whether queries finish in milliseconds or time out [0.1.833–0.1.834] (1:49:06).

1. Rowstore vs. Columnstore Indexes


Theory


Feature	Rowstore Index (B-Tree)	Columnstore Index
How Data is Stored	Stores all columns of a single row together on a page.	Stores each column separately in highly compressed segments [0.1.834–0.1.836].
Best Workload	OLTP (Transactional): Looking up, inserting, or updating a few specific rows at a time (e.g., "Find Order #5042").	OLAP (Analytics): Scanning millions/billions of rows to compute sums, averages, or counts across a few columns (e.g., "Total sales by country over 3 years") [0.1.833–0.1.834] (1:50:28).
Key Advantage	Ultra-fast single-row seeks (Index Seek).	Extreme compression (repeating values like country names shrink dramatically) + Batch Mode execution (processes ~900–1,000 rows per CPU cycle instead of 1 row at a time) [0.1.834–0.1.838].
Exam Trap	Slow for full-table analytical aggregations.	Never pick Columnstore for single-row point lookups (WHERE OrderID = 123) [0.1.844–0.1.845].


Practical Code

sql
-- 1. Rowstore Index: Best for fast single-row transactional lookups (OLTP)
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID
ON dbo.Orders (CustomerID)
INCLUDE (OrderDate, TotalAmount);

-- 2. Clustered Columnstore Index: Best for large analytical scans & aggregations (OLAP)
CREATE CLUSTERED COLUMNSTORE INDEX CCI_SalesHistory
ON dbo.SalesHistory;

-- 3. Nonclustered Columnstore Index: Add real-time analytics on top of an OLTP rowstore table
CREATE NONCLUSTERED COLUMNSTORE INDEX NCCI_Orders_Analytics
ON dbo.Orders (OrderDate, Region, TotalAmount);
Use code with caution.

2. Table Partitioning (Partition Elimination & Sliding Window)


Theory

• What it is: Splitting one massive table into smaller physical chunks (partitions)—most commonly by date/month—while keeping it looking like a single logical table to your queries [0.1.838–0.1.839].
• Partition Elimination: When a query filters on the partition key (e.g., WHERE OrderDate >= '2026-03-01' AND OrderDate < '2026-04-01'), SQL completely skips reading all other months and reads only the March partition [0.1.838–0.1.839].
• Partition Switching (Sliding Window Pattern): The fastest way to archive or delete old data [0.1.839–0.1.841] (1:50:35). Instead of running a slow DELETE FROM Orders WHERE Year = 2020 (which locks rows and fills the transaction log), ALTER TABLE ... SWITCH PARTITION moves an entire month's partition into an archive table in milliseconds as a pure metadata-only operation [0.1.839–0.1.841].

Practical Code

sql
-- 1. Create a Partition Function (Defines the boundary dates)
CREATE PARTITION FUNCTION pf_OrderDateMonthly (DATE)
AS RANGE RIGHT FOR VALUES ('2026-01-01', '2026-02-01', '2026-03-01');

-- 2. Create a Partition Scheme (Maps partitions to storage filegroups)
CREATE PARTITION SCHEME ps_OrderDateMonthly
AS PARTITION pf_OrderDateMonthly
ALL TO ([PRIMARY]);

-- 3. Create the Partitioned Table on the scheme
CREATE TABLE dbo.OrdersPartitioned (
    OrderID INT NOT NULL,
    OrderDate DATE NOT NULL,
    TotalAmount DECIMAL(10, 2),
    CONSTRAINT PK_OrdersPartitioned PRIMARY KEY (OrderID, OrderDate)
) ON ps_OrderDateMonthly(OrderDate);

-- 4. Partition Elimination in Action (SQL reads ONLY the March partition)
SELECT SUM(TotalAmount)
FROM dbo.OrdersPartitioned
WHERE OrderDate >= '2026-03-01' AND OrderDate < '2026-04-01';

-- 5. Partition Switching: Instantly archive Partition 1 into an identical staging table
-- (OrdersArchive must have the exact same schema, indexes, and filegroup)
ALTER TABLE dbo.OrdersPartitioned
SWITCH PARTITION 1 TO dbo.OrdersArchive PARTITION 1;
Use code with caution.

Quick Exam Cheat Sheet

• Single-row lookups (WHERE ID = 5)? → Rowstore Index (1:50:20).
• Summing billions of rows for a report? → Columnstore Index (compression + batch mode) [0.1.833–0.1.837] (1:50:28).
• Query only reads the relevant month/year partition? → Partition Elimination [0.1.838–0.1.839].
• Archive or purge old monthly data in seconds without locking? → Partition Switching (Sliding Window) [0.1.839–0.1.841] (1:50:35).





DP-800 Study Notes: CI/CD, DevOps & Change Tracking


1. Database CI/CD: SDK-Style SQL Projects & .dacpac


Theory

Instead of manually running scripts against production databases, treat your database schema like application code [0.1.847–0.1.851]:
1. Commit (SDK-Style .sqlproj): A modern, lightweight project format storing every table, view, and procedure as .sql files in Git [0.1.851–0.1.854].
2. Build & Test: CI pipelines (like GitHub Actions) compile the project to catch broken dependencies (e.g., a view referencing a deleted column) and run unit tests using tSQLt (which tests stored procedures in isolation using fake tables) [0.1.854–0.1.855, 0.1.877–0.1.878].
3. Package (.dacpac): Compiling produces a Data-Tier Application Package (.dacpac)—a single deployable artifact representing your entire desired database schema [0.1.856–0.1.857] (1:52:26).
4. Deploy (SqlPackage): Compares the .dacpac against the target database and generates the exact incremental update script [0.1.857–0.1.859].
	• Deploy Report: Previews every change before applying it to production [0.1.885–0.1.886] (1:55:59).
	• Drift Report: Detects manual out-of-band changes ("schema drift") made directly in production outside the pipeline [0.1.866–0.1.867, 0.1.890–0.1.891] (1:55:32).
	• Static Reference/Lookup Data: Seeded using Post-Deployment MERGE scripts (e.g., country or currency codes) [0.1.880–0.1.882, 0.1.891–0.1.892].

State-Based vs. Migration-Based Deployments (Exam Comparison)

• State-Based (.dacpac / SQL Projects): You define the final desired state; the tool calculates the diff [0.1.863–0.1.865]. Best for detecting and fixing schema drift [0.1.865–0.1.867] (1:53:48).
• Migration-Based (Flyway / DbUp / Numbered Scripts): You write ordered scripts (V1__init.sql, V2__split_name.sql) [0.1.867–0.1.868]. Best for complex data transformations (like splitting FullName into FirstName and LastName without losing data), but cannot detect manual schema drift [0.1.868–0.1.871] (1:53:54).

Passwordless CI/CD Pipelines (Zero Secrets)

• OpenID Connect (OIDC) + Workload Identity Federation: Never store SQL admin passwords in GitHub Secrets [0.1.897–0.1.898, 0.1.906–0.1.907, 0.1.912–0.1.916]. GitHub Actions requests a short-lived token from Microsoft Entra ID, deploys using a temporary identity, and leaves zero credentials to leak or rotate [0.1.907–0.1.912].

Practical Code / CLI

bash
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
Use code with caution.
sql
-- Post-Deployment Script: Maintain lookup/reference data idempotently
MERGE INTO dbo.Currencies AS Target
USING (VALUES ('USD', 'US Dollar'), ('AED', 'UAE Dirham'), ('EUR', 'Euro')) AS Source (Code, Name)
ON Target.Code = Source.Code
WHEN MATCHED THEN UPDATE SET Target.Name = Source.Name
WHEN NOT MATCHED THEN INSERT (Code, Name) VALUES (Source.Code, Source.Name);
Use code with caution.

2. Tracking Data Changes: Change Tracking vs. CDC vs. Change Event Streaming


Theory

AI pipelines and caches need to know when rows change without re-reading the entire table [0.1.918–0.1.920]. Pick the right tool based on what details you need [0.1.928–0.1.930] (1:59:28):

Feature	What It Captures	Best Use Case
Change Tracking (CT)	Which rows changed (primary keys + I/U/D operation), NOT the old values [0.1.920–0.1.922]. Very lightweight (1:59:28).	Syncing caches, triggering Azure Functions SQL Triggers to re-generate embeddings for updated rows [0.1.935–0.1.939] (2:02:18).
Change Data Capture (CDC)	Reads the transaction log to record full before-and-after column values in system change tables (sp_cdc_enable_db) [0.1.922–0.1.925, 0.1.1196–0.1.1197].	Compliance audit trails and ETL/ELT data pipelines that need historical before/after values [0.1.924–0.1.925].
Change Event Streaming (CES)	Pushes row changes immediately as JSON events directly to Azure Event Hubs [0.1.925–0.1.927].	Real-time event-driven architectures where downstream AI microservices react instantly without polling SQL [0.1.926–0.1.927, 0.1.929–0.1.930].


Practical Code

sql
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
Use code with caution.

Quick Exam Cheat Sheet

• Detect and fix manual schema drift in production? → State-based deployment (.dacpac) [0.1.865–0.1.867] (1:53:48).
• Split a column or move data safely during schema updates? → Migration-based deployment [0.1.868–0.1.870] (1:53:54).
• Passwordless GitHub Actions CI/CD to Azure SQL? → OpenID Connect (OIDC) + Workload Identity Federation (never GitHub Secrets) [0.1.906–0.1.916].
• Know which rows changed (for Azure Functions trigger) with lowest overhead? → Change Tracking [0.1.920–0.1.921, 0.1.935–0.1.936].
• Need before and after column values for auditing? → Change Data Capture (CDC) [0.1.922–0.1.925].
• Stream real-time JSON changes to Azure Event Hubs? → Change Event Streaming [0.1.925–0.1.927, 0.1.929–0.1.930].









DP-800 Study Notes: Embeddings, VECTOR Data Type & External Models

Traditional keyword search (LIKE '%kitchen remodel%') fails when a product is titled "Complete Guide to Cabinet Installation" because the exact words don't match [0.1.1082–0.1.1085]. Embeddings solve this by turning text into lists of numbers (vectors) that capture semantic meaning, allowing SQL Server 2025, Azure SQL, and Fabric SQL Database to search by concept directly inside the database [0.1.1085–0.1.1091] (2:16:05).

1. Registering an External AI Model in SQL


Theory

Instead of exporting SQL data to Python or an external vector database, SQL treats an AI embedding model (hosted in Azure OpenAI or Microsoft Foundry) like a native database object [0.1.1086–0.1.1095].
• Setup Flow:
	1. Create a Database Master Key (encrypts credentials inside the database).
	2. Create a Database Scoped Credential (ideally using Managed Identity so no API keys sit in your T-SQL code) [0.1.1098–0.1.1103].
	3. Run CREATE EXTERNAL MODEL pointing to your embedding model endpoint (e.g., text-embedding-3-small or text-embedding-3-large) [0.1.1096–0.1.1098] (2:22:04).
	4. Use ALTER EXTERNAL MODEL to upgrade to a newer model version, or DROP EXTERNAL MODEL to remove it [0.1.1124–0.1.1126].
• Golden Rule: Always embed your stored rows and your incoming user search query using the exact same embedding model—vectors from two different models cannot be compared [0.1.1118–0.1.1119].

Practical Code

sql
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
Use code with caution.

2. The Native VECTOR Data Type & Storage Sizing


Theory

• VECTOR(dimensions): A native SQL data type built specifically to store arrays of floating-point numbers representing embeddings (e.g., VECTOR(1536) for text-embedding-3-small, or VECTOR(3072) for text-embedding-3-large) [0.1.1139–0.1.1143] (2:24:56).
• Storage Cost & FLOAT16 Optimization:
	• By default, each dimension is stored as a 4-byte FLOAT32 value (2:28:19). A VECTOR(1536) column takes 1536 × 4 bytes = 6 KB per row (~6 GB for 1 million rows) [0.1.1147–0.1.1148].
	• In SQL Server 2025, you can specify FLOAT16 (VECTOR(1536, FLOAT16)), which uses 2 bytes per dimension—cutting vector storage space in half (50%) with virtually no loss in search accuracy [0.1.1149–0.1.1152].
• Pre-Computing Embeddings: Generating embeddings via an AI endpoint costs money and takes time (network latency) [0.1.1113–0.1.1114]. Always pre-compute and store embeddings in a table column in advance rather than generating them on the fly during user searches [0.1.1063–0.1.1064, 0.1.1110–0.1.1115].
	• Tip: If a table has multiple useful columns (like ProductName, Category, and Description), concatenate them into one combined string before generating the embedding for richer search matches [0.1.1136–0.1.1137].

Practical Code

sql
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
Use code with caution.

3. Vector Helper Functions & Keeping Vectors Fresh


Theory

• Helper Functions:
	• VECTOR_NORM(vector, norm_type): Returns the length/magnitude of a vector [0.1.1170–0.1.1171].
	• VECTOR_NORMALIZE(vector, norm_type): Scales a vector to unit length (1), which is useful when models output unnormalized vectors outside the -1 to +1 range [0.1.1167–0.1.1170].
• Maintenance (Keeping Embeddings Up to Date): When a product description is updated, its stored vector becomes stale and must be regenerated [0.1.1072–0.1.1074, 0.1.1172–0.1.1173]. Match the maintenance pattern to the latency requirement:
	• Near Real-Time (< seconds): Azure Functions with Azure SQL Trigger (requires Change Tracking enabled) or Change Event Streaming to Event Hubs [0.1.1188–0.1.1189] (2:35:46).
	• Scheduled / Low-Code: Change Tracking + scheduled SQL job, Azure Logic Apps (using a ROWVERSION or ModifiedDate column), or Table Triggers that set DescriptionVector = NULL so a batch job re-embeds NULL rows [0.1.1179–0.1.1184, 0.1.1190–0.1.1194, 0.1.1201–0.1.1203].

Quick Exam Cheat Sheet

• Register an Azure OpenAI / Foundry embedding model in SQL? → CREATE EXTERNAL MODEL ... WITH (MODEL_TYPE = EMBEDDINGS) [0.1.1095–0.1.1097] (2:22:04).
• Generate an embedding vector inside a T-SQL query? → AI_GENERATE_EMBEDDINGS(text USE MODEL ModelName) [0.1.1107–0.1.1109].
• Cut vector storage size by 50% in SQL Server 2025? → Use FLOAT16 (VECTOR(1536, FLOAT16)) [0.1.1149–0.1.1151].
• Update embeddings automatically in near real-time with zero polling? → Change Tracking + Azure Functions SQL Trigger [0.1.1188–0.1.1189, 0.1.1494–0.1.1495] (2:35:46).







DP-800 Study Notes: Vector Search, DiskANN Indexing & Hybrid Search

Once embeddings are stored in a VECTOR column, you need to find the closest matches to a user's question (2:29:13). On the exam, you must choose between exact search, approximate indexed search, and hybrid search depending on table size, latency, and filtering needs [0.1.1204–0.1.1214, 0.1.1232–0.1.1236, 0.1.1255–0.1.1259].

1. Distance Metrics (Measuring Similarity)


Theory

• cosine (Default for Text Embeddings): Measures the angle between two vectors (ignoring length/magnitude) [0.1.1160–0.1.1162] (2:30:59). Think of two people pointing at the same mountain from different distances—their direction is identical [0.1.1157–0.1.1161]. Returns 0 (identical) to 2 (opposite). Always pick cosine on the exam unless told otherwise (2:30:59).
• euclidean: Measures the straight-line physical distance between two points in space [0.1.1161–0.1.1162].
• dot (Dot Product): Multiplies both the angle and the magnitude (length) of the vectors (2:30:44).

2. Exact Search (VECTOR_DISTANCE) vs. Approximate Search (VECTOR_SEARCH + DiskANN)


Theory


Feature	Exact Nearest Neighbor (VECTOR_DISTANCE)	Approximate Nearest Neighbor (VECTOR_SEARCH)
How It Works	Compares the query vector against every single row in the table (full scan) [0.1.1207–0.1.1208].	Uses a graph-based DiskANN vector index (CREATE VECTOR INDEX) to jump directly to the closest neighborhood of vectors [0.1.1209–0.1.1210, 0.1.1221–0.1.1222].
Best Dataset Size	Small datasets or heavily pre-filtered subsets (e.g., filtering by CustomerID first leaves only 500 rows) [0.1.1212–0.1.1214] (2:48:00).	Large datasets (millions/billions of rows) requiring millisecond latency [0.1.1207–0.1.1212] (2:46:42).
Index Requirement	Does not use a vector index.	Requires a DiskANN vector index (CREATE VECTOR INDEX) [0.1.1222–0.1.1226].


Critical Exam Trap: Post-Filtering vs. Pre-Filtering (WHERE Clause)

• If you run an approximate VECTOR_SEARCH for TOP 10 items and then apply a WHERE InStock = 1 filter afterward, SQL grabs the top 10 vectors first and throws away the out-of-stock ones—leaving you with fewer than 10 results (or 0!) [0.1.1228–0.1.1234, 0.1.1278–0.1.1284].
• Fix: If you must filter heavily on scalar columns (like InStock = 1 or Category = 'Tools') and the filtered set is small, filter first and use exact VECTOR_DISTANCE, or request a larger TOP_N candidate pool before filtering [0.1.1235–0.1.1236, 0.1.1286–0.1.1288].

Practical Code

sql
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
Use code with caution.

3. Full-Text Search & Hybrid Search (Reciprocal Rank Fusion)


Theory

• Full-Text Search (Keyword/Linguistic): Requires a Full-Text Index (CREATE FULLTEXT INDEX) [0.1.1243–0.1.1244] (2:40:58). Much faster than LIKE '%word%' [0.1.1239–0.1.1243].
	• CONTAINS / CONTAINSTABLE: Matches exact words, phrases, or prefixes (returns a RANK score from 0 to 1000 in CONTAINSTABLE) [0.1.1246–0.1.1250].
	• FREETEXT / FREETEXTTABLE: Matches meaning and word inflections (e.g., searching "boot" matches "boots" and "booted", plus thesaurus synonyms) [0.1.1250–0.1.1253].
• Hybrid Search (Reciprocal Rank Fusion / RRF):
	• Semantic vector search can miss exact part numbers (e.g., "SKU-9942B"), while keyword search misses conceptual synonyms.
	• Hybrid Search runs both a Full-Text keyword search and a Vector semantic search in T-SQL and merges their rankings using Reciprocal Rank Fusion (RRF) [0.1.1255–0.1.1257]. Items that rank high in both lists float to the very top [0.1.1257–0.1.1260].

Practical Code

sql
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
Use code with caution.

Quick Exam Cheat Sheet

• Semantic search over 20 million rows with millisecond latency? → VECTOR_SEARCH with a DISKANN vector index (2:46:42).
• Exact similarity check on a small or pre-filtered dataset? → VECTOR_DISTANCE('cosine', ...) [0.1.1212–0.1.1214] (2:30:59).
• Filtered vector query asking for 10 rows returns fewer than 10? → Because the WHERE filter ran after finding the top 10 nearest neighbors [0.1.1232–0.1.1234, 0.1.1278–0.1.1284].
• Combine exact keyword matches with semantic meaning in T-SQL? → Hybrid Search with Reciprocal Rank Fusion (RRF) [0.1.1255–0.1.1257].





DP-800 Study Notes: RAG & External REST Endpoints in T-SQL

Without Retrieval-Augmented Generation (RAG), a Large Language Model (LLM) only knows its public training data and will hallucinate answers about your private company products or policies [0.1.1347–0.1.1352]. With SQL Server 2025, Azure SQL, and Fabric SQL Database, you can run the entire Retrieve → Augment → Generate workflow directly inside T-SQL—with no Python middleware and no data leaving the database except the grounded prompt itself [0.1.1362–0.1.1368].

1. Step 1: Chunking Long Documents (AI_GENERATE_CHUNKS)


Theory

• Why Chunk? Long manuals, PDFs, or policies exceed an LLM's context window or blur multiple topics into one blurry embedding [0.1.1389–0.1.1390] (2:57:42).
• AI_GENERATE_CHUNKS: A table-valued T-SQL function (used with CROSS APPLY) that splits long text into smaller segments [0.1.1371–0.1.1372, 0.1.1385–0.1.1386].
	• chunk_size: Number of characters per chunk (2:58:49).
	• overlap: Percentage of characters repeated from the previous chunk so sentences or ideas aren't cut in half mid-thought (2:58:49).
• Chunk Sizing Trade-Offs (Exam Favorite):
	• Too small: Precise matches, but fragments lack enough surrounding context (plus more rows to index) [0.1.1387–0.1.1388].
	• Too large: Rich context, but one embedding blends multiple topics together, reducing search accuracy and filling up prompt token limits [0.1.1389–0.1.1390].
	• Balanced + Overlap: Enough context to answer accurately while staying focused on one topic [0.1.1388–0.1.1389].

Practical Code

sql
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
Use code with caution.

2. Step 2 & 3: Grounding the Prompt & Calling the LLM (sp_invoke_external_rest_endpoint)


Theory

• Grounded Prompt Structure (3 Parts):
	1. system message: Strict instructions forcing the model to answer only from the provided context and to say "I don't know" if the answer isn't there (prevents hallucinations) [0.1.1404–0.1.1408, 0.1.1409–0.1.1410].
	2. Retrieved Context: Top matching chunks/rows formatted as clean JSON (FOR JSON PATH) (3:01:56).
	3. user message: The user's original question combined with the retrieved JSON context [0.1.1408–0.1.1409] (3:03:10).
• Calling the LLM (sp_invoke_external_rest_endpoint):
	• Sends an HTTPS POST request directly from T-SQL to Azure OpenAI / Microsoft Foundry [0.1.1434–0.1.1436] (3:14:49).
	• Return Value (@retval): 0 means HTTP 2xx success; any non-zero value is the actual HTTP status code (e.g., 429 = throttled / too many requests; 401/403 = credential or permission error) [0.1.1445–0.1.1446, 0.1.1534–0.1.1535].
	• Parsing the Response: The LLM's reply is wrapped inside the @response JSON output under the path $.result.choices[0].message.content (while the HTTP status sits under $.response.status) [0.1.1438–0.1.1439, 0.1.1535–0.1.1537].
	• Retries & Timeouts: Configure @retry_count for transient failures and @timeout (defaults to 30 seconds, up to 230 seconds total across all retry attempts) [0.1.1447–0.1.1449].

Practical Code

sql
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
    SELECT JSON_VALUE(@Response, '$.result.choices[0].message.content') AS AssistantAnswer;
ELSE
    SELECT @RetVal AS HttpErrorCode, JSON_QUERY(@Response, '$.response.status') AS ErrorDetails;
Use code with caution.

3. Security & Production Scale Guardrails


Theory

• Least-Privilege Permissions:
	• Calling external endpoints requires the EXECUTE ANY EXTERNAL ENDPOINT database permission—grant it only to the specific executing role/principal [0.1.1450–0.1.1452].
	• Enabled by default in Azure SQL Database and Fabric SQL Database, but OFF by default in SQL Server 2025 (must be enabled via sp_configure) [0.1.1453–0.1.1454].
	• Always authenticate with a Database Scoped Credential backed by Managed Identity (never hardcode API keys in T-SQL), and restrict outbound traffic using approved endpoints / Azure API Management (APIM) [0.1.1455–0.1.1456].
• Production Scale & Concurrency Caps:
	• Never call an LLM row-by-row inside a large query—outbound HTTP calls hold a SQL worker thread while waiting [0.1.1473–0.1.1474].
	• SQL caps concurrent outbound REST calls at 10% of worker threads (up to 150 max); excess calls wait on the HTTP_EXTERNAL_CONNECTION wait type [0.1.1474–0.1.1476].
• Integrating Azure Services (Exam Scenario Triggers):
	• React to new/updated rows immediately with no polling? → Azure Functions with Azure SQL Trigger [0.1.1481–0.1.1482, 0.1.1494–0.1.1495].
	• Scheduled or low-code workflows with human approvals? → Azure Logic Apps (SQL connector) [0.1.1482–0.1.1483].
	• Stream high-volume row changes to downstream AI pipelines? → Change Event Streaming + Azure Event Hubs (3:13:22).

Quick Exam Cheat Sheet

• Split long text into overlapping segments in T-SQL? → AI_GENERATE_CHUNKS with CROSS APPLY [0.1.1371–0.1.1372] (2:58:42).
• Call an LLM endpoint directly from T-SQL? → sp_invoke_external_rest_endpoint (0 = success; 429 = throttled) [0.1.1445–0.1.1446] (3:14:49).
• JSON path to extract the model's text reply? → $.result.choices[0].message.content [0.1.1535–0.1.1536].
• Permission needed to run sp_invoke_external_rest_endpoint? → EXECUTE ANY EXTERNAL ENDPOINT [0.1.1450–0.1.1451].






DP-800 Study Notes: Data API Builder (DAB), SQL MCP Server & Exam Strategy


1. Data API Builder (DAB): Zero-Code APIs Over SQL


Theory

Applications and AI agents should never connect directly to a database with raw credentials [0.1.1580–0.1.1582]. Data API Builder (DAB) is an open-source, cross-platform engine (often run as a container on Azure Container Apps, App Service, or AKS) that automatically exposes your SQL tables, views, and stored procedures through three endpoints from a single JSON configuration file (dab-config.json)—with zero custom API code [0.1.1584–0.1.1591, 0.1.1642–0.1.1645] (3:27:36):
• REST Endpoint (/api): Best for simple CRUD operations (GET, POST, PATCH, DELETE), URL-based caching, and broad client support [0.1.1625–0.1.1626] (3:31:15).
	• Shaping REST results in the URL (OData-style query parameters):
		• $select: Pick specific columns (reduces payload size) [0.1.1618–0.1.1619] (3:33:43).
		• $filter: Filter rows (e.g., $filter=Price gt 50 and InStock eq true) [0.1.1616–0.1.1617] (3:33:43).
		• $orderby: Sort results (3:33:43).
		• $first & $after: Pagination—$first sets the page size, and $after passes the continuation token bookmark for the next page [0.1.1614–0.1.1616] (3:34:28).
• GraphQL Endpoint (/graphql): Best when clients need related data across multiple entities in a single request (e.g., fetching an Order, its OrderLines, and Customer details in one call) and want only the exact fields requested [0.1.1611–0.1.1612, 0.1.1627–0.1.1629, 0.1.1712–0.1.1715]. Requires configuring relationships in dab-config.json (GraphQL only) [0.1.1610–0.1.1612] (3:35:16).
• MCP Endpoint (/mcp): Exposes your entities as governed tools for AI agents [0.1.1600–0.1.1601, 0.1.1656–0.1.1660].

Database Objects & Security in DAB

• Views: Views don't have a primary key in SQL, so you must manually specify key-fields in dab-config.json when exposing a view [0.1.1620–0.1.1622].
• Stored Procedures: Used for controlled writes/business logic; only allow the execute action [0.1.1622–0.1.1624].
• Caching: Enable long TTL caching for static reference data (categories); disable caching (enabled: false) for live volatile data (stock counts) [0.1.1607–0.1.1610].
• Unified Security Model (Applies equally to REST, GraphQL, and MCP):
	• Roles: anonymous (unauthenticated), authenticated (signed-in), and custom Microsoft Entra ID roles (e.g., Manager, HR) [0.1.1633–0.1.1635].
	• Exam Trap (DAB 2.0+): The default authentication provider is Unauthenticated. To use authenticated or custom roles, you must explicitly configure an auth provider (like EntraID) in dab-config.json [0.1.1601–0.1.1603, 0.1.1640–0.1.1641].
	• Field Rules & Database Policies: Include/exclude specific columns per role (e.g., hide Salary from non-HR roles), and add row-level database-policy filters (e.g., @item.OwnerId eq @claims.sub) [0.1.1636–0.1.1639].
	• Production Hardening: Runs in Production mode by default (disables Swagger/Nitro UI pages); disable GraphQL allow-introspection in production so outsiders cannot inspect your schema [0.1.1648–0.1.1651].

Practical CLI & dab-config.json Example

bash
# 1. Initialize dab-config.json (reads connection string from environment variable—never hardcode secrets!)
dab init --database-type mssql --connection-string "@env('SQL_CONN_STRING')" --host-mode Production

# 2. Expose a table (Product) with role-based permissions
dab add Product --source dbo.Products --permissions "anonymous:read" "Manager:create,read,update"

# 3. Expose a view (MUST specify --source.key-fields because views lack primary keys)
dab add ActiveCatalog --source dbo.vw_ActiveProducts --source.type view --source.key-fields "ProductID" --permissions "anonymous:read"

# 4. Start DAB (launches /api, /graphql, and /mcp simultaneously)
dab start
Use code with caution.
json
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
Use code with caution.

2. SQL MCP Server (Governed AI Agent Access)


Theory

Model Context Protocol (MCP) is the open standard ("USB port for AI") that lets AI agents (GitHub Copilot, Microsoft Foundry agents) connect to external tools and data [0.1.1652–0.1.1654] (3:43:17). Built directly into DAB (1.7+ and GA in 2.0), the SQL MCP Server turns your configured DAB entities into governed MCP tools at /mcp using the exact same roles, field rules, and Managed Identity connection [0.1.1654–0.1.1658, 0.1.1672–0.1.1673].
• The 7 Built-In MCP Tools:
	1. describe-entities (inspects available entities/descriptions) [0.1.1661–0.1.1662]
	2. read-records (3:41:42)
	3. create-record (3:41:42)
	4. update-record (3:41:42)
	5. delete-record (3:41:42)
	6. execute-entity (runs stored procedures) [0.1.1662–0.1.1663]
	7. aggregate-records (added in DAB 2.0 for COUNT, SUM, AVG, etc.) [0.1.1663–0.1.1664]
• 2 Critical Security Guardrails (Exam Must-Know):
	1. No Natural Language-to-SQL: The AI agent calls structured entity tools—it never generates or runs raw SQL, eliminating SQL injection and rogue queries [0.1.1664–0.1.1665, 0.1.1674–0.1.1675].
	2. No DDL Operations: Agents cannot CREATE, ALTER, or DROP tables [0.1.1665–0.1.1666].

	• Governance Tip: If an agent must read and update orders but never delete them, simply remove the delete action from the agent's role in dab-config.json (and write clear entity description metadata so the agent picks the right entity) [0.1.1666–0.1.1669, 0.1.1717–0.1.1718].

3. DP-800 Exam Strategy & Final Cheat Sheet

• Passing Score: 700 (on a 1–1000 scaled score—not a raw 70% percentage) [0.1.1677–0.1.1678].
• 5 Exam-Day Habits:
	1. Read the last line first in long case studies to see what is actually being asked [0.1.1683–0.1.1684].
	2. Spot constraint keywords: "minimum code", "least privilege", "no application code changes", "lowest cost"—these eliminate technically valid but over-engineered options [0.1.1684–0.1.1687].
	3. Eliminate wrong choices first before picking the best answer [0.1.1686–0.1.1687].
	4. Manage your time & flag wisely: Remember you can only revisit questions you explicitly marked for review, and never leave a question blank (no penalty for guessing) [0.1.104–0.1.107, 0.1.1688–0.1.1690].
	5. Use Microsoft Learn strategically only to double-check exact T-SQL syntax or parameters so you don't burn exam time [0.1.99–0.1.103].

Master Keyword-to-Feature Cheat Sheet

• "Expose SQL as REST & GraphQL with minimum code" → Data API Builder (DAB) [0.1.1591–0.1.1592]
• "Fetch related Order + Customer data in 1 API call" → DAB Relationships + GraphQL [0.1.1713–0.1.1715] (3:35:46)
• "Governed AI agent access to SQL with no raw SQL" → SQL MCP Server (via DAB) [0.1.1659–0.1.1660, 0.1.1664–0.1.1665]
• "Prevent AI agent from deleting rows" → Remove delete permission from the agent's DAB role [0.1.1717–0.1.1718]
