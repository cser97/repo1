# DP-800 Security and Performance


## Contents

- [Data Protection & Least Privilege Security](#data-protection-least-privilege-security)
  - [1. Choosing the Right Data Protection Feature](#1-choosing-the-right-data-protection-feature)
  - [2. Least Privilege Permissions & Passwordless Identity](#2-least-privilege-permissions-passwordless-identity)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Performance Diagnostics & Concurrency](#performance-diagnostics-concurrency)
  - [1. Choosing the Right Diagnostic Tool](#1-choosing-the-right-diagnostic-tool)
  - [2. Parameter Sniffing](#2-parameter-sniffing)
  - [3. Concurrency, Isolation Levels & Deadlocks](#3-concurrency-isolation-levels-deadlocks)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)
- [Storage Indexes & Table Partitioning](#storage-indexes-table-partitioning)
  - [1. Rowstore vs. Columnstore Indexes](#1-rowstore-vs-columnstore-indexes)
  - [2. Table Partitioning (Partition Elimination & Sliding Window)](#2-table-partitioning-partition-elimination-sliding-window)
  - [Quick Exam Cheat Sheet](#quick-exam-cheat-sheet)

## Data Protection & Least Privilege Security

An AI application is only as secure as the database underneath it. On the exam, the fastest way to pick the right security feature is to ask: "Who am I trying to hide data from?"

### 1. Choosing the Right Data Protection Feature


#### Theory


| Feature | Who It Protects From | How It Works |
| --- | --- | --- |
| Always Encrypted | Privileged Insiders (DBAs, Cloud Admins). | The client app driver encrypts sensitive PII (like SSNs or card numbers) before sending it to SQL. The database only stores scrambled ciphertext and never holds the encryption keys (keys stay in Azure Key Vault or a client certificate store). |
| Dynamic Data Masking (DDM) | Application Users / AI Agents (e.g., support agents seeing jXXX@XXXX.com). | Data is stored normally in plain text on disk, but SQL masks the output in query results. Users with the UNMASK permission (like Finance) still see real values. Not true encryption—does not hide data from DBAs. |
| Row-Level Security (RLS) | Other Tenants / Unauthorized Users. | Silently filters out entire rows based on who is logged in (using SESSION_CONTEXT or USER_NAME()), without requiring app code changes. |


Always Encrypted Types (Exam Must-Know):

- Deterministic: Always produces the same encrypted output for the same input. Allows equality lookups (WHERE SSN = @ssn), joins, and grouping, but is slightly less secure against pattern guessing.
- Randomized: Produces a different encrypted output every time (maximum security). Cannot be searched or filtered unless you enable Always Encrypted with Secure Enclaves (a protected memory region where rich range/pattern searches run safely).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change an existing table structure or add a database policy.
-- Before: The table has its previous definition or policy state.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The table contains the new column, index, setting, mask, or policy.
-- Result: Future operations follow the updated table behavior.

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
```

### 2. Least Privilege Permissions & Passwordless Identity


#### Theory

- Permission Rules (GRANT, DENY, REVOKE):
    - GRANT gives permission; REVOKE removes a prior grant/deny; DENY explicitly blocks permission.
    - Golden Rule: DENY always overrides GRANT. Even if a user belongs to a role granted SELECT on an entire schema, denying them on one table blocks access to that table.
    - Stored Procedure Pattern: If an app should run business logic without reading or writing tables directly, grant EXECUTE only on the stored procedure—do not grant SELECT/INSERT on the underlying tables.
- Passwordless Authentication (Zero Secrets in Code):
    - Managed Identity (Entra ID): Always the #1 choice when Azure apps or services connect to Azure SQL. Azure handles short-lived tokens automatically—no passwords exist to leak or rotate.
    - Azure Key Vault: Store third-party API keys or secrets that cannot use Managed Identity here, and let the app read them via Managed Identity.
    - Database Scoped Credential: Used when the SQL database itself calls out to an external endpoint (like Azure OpenAI) so API keys never appear in T-SQL scripts.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change the named principal role permissions; no table rows are read or removed.
-- Before: The principal has the previous GRANT, DENY, or REVOKE state.
-- Input: Use the role, procedure/table names, and permissions shown below.
-- After: Allowed actions are granted and explicitly denied actions are blocked.
-- Result: Later authorization checks use the updated database permission state.

-- 1. Least Privilege: App can run a stored procedure, but cannot touch the underlying table
GRANT EXECUTE ON dbo.usp_PlaceOrder TO WebAppRole;
DENY SELECT, INSERT, UPDATE, DELETE ON dbo.Orders TO WebAppRole;

-- 2. Database Scoped Credential (Allows SQL to call Azure OpenAI without hardcoded keys)
CREATE DATABASE SCOPED CREDENTIAL [https://azure.com]
WITH IDENTITY = 'Managed Identity';
```

### Quick Exam Cheat Sheet

- Hide sensitive data from DBAs / Cloud Admins? → Always Encrypted (Deterministic = equality searches; Randomized + Secure Enclave = range/pattern searches).
- Partially hide data from app users (e.g., XXXX-1234)? → Dynamic Data Masking + GRANT UNMASK.
- Filter rows per user/tenant automatically? → Row-Level Security (RLS) (Filter Function + Security Policy).
- User has GRANT via one role and DENY via another? → DENY wins.
- App needs to modify data via a stored procedure without table access? → GRANT EXECUTE only.

## Performance Diagnostics & Concurrency

When an AI app or database slows down, the DP-800 exam tests whether you can pick the right diagnostic tool based on when the problem happened, read execution plan warnings, and fix locking/parameter sniffing issues.

### 1. Choosing the Right Diagnostic Tool


#### Theory

- Query Store (The Flight Recorder — Past History): Captures query execution plans and runtime metrics over time. Use it when a query used to be fast and suddenly slowed down after a deployment or update. It lets you force the last known good plan without changing application code.
- Dynamic Management Views / DMVs (Live Radar — Right Now): Show what is actively running or blocked at this exact second (sys.dm_exec_requests, sys.dm_os_waiting_tasks).
    - Exam Trap: DMVs do not keep history. If a query slowed down yesterday, DMVs cannot explain why—use Query Store.
- Execution Plans (One Specific Query): A step-by-step map of how SQL retrieved data. Look for 4 Red Flags:
1. Table/Index Scans instead of Seeks: Reading every single row instead of jumping straight to matching rows.
2. Thick Arrows: Massive row counts flowing into expensive operators like Sort or Hash Match.
3. Yellow Warning Triangles (CONVERT_IMPLICIT): Usually caused by a data type mismatch (e.g., passing an NVARCHAR Unicode parameter against an indexed VARCHAR or INT column), forcing SQL to scan every row instead of using the index. Fix the data type mismatch in the query/app—do not add another index.
4. Estimated vs. Actual Row Gaps: The optimizer guessed 10 rows but got 2 million (caused by stale statistics or parameter sniffing).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Run a system or stored procedure with the supplied parameters.
-- Before: The target database procedure and required settings exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The procedure performs its configured database change or read.
-- Result: Output is a result set or status messages; execution errors are returned by SQL Server.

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
```

### 2. Parameter Sniffing


#### Theory

When a stored procedure runs for the first time, SQL builds and caches an execution plan tailored to that first parameter value. If your data is lopsided (e.g., a small shop with 10 orders runs first, caching a lightweight "bicycle" plan, and then a massive distributor with 10 million orders runs next), the huge query gets stuck using the slow "bicycle" plan.
- 4 Ways to Fix Parameter Sniffing:
1. OPTION (RECOMPILE): Builds a fresh plan on every call. Trade-off: Most accurate, but burns extra CPU compile time on every execution.
2. OPTION (OPTIMIZE FOR UNKNOWN) / OPTIMIZE FOR (@param = val): Tells SQL to build a steady, middle-ground plan based on average statistics.
3. Query Store Plan Forcing: Pin a stable plan in Query Store when no code changes are allowed.
4. Parameter Sensitive Plan (PSP) Optimization: Modern engine feature (SQL Server 2022+/2025 & Azure SQL) that automatically caches multiple plans for different data sizes.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Read data, transform it, and return only the columns requested.
-- Before: The source tables contain data and the WHERE or JOIN inputs are available.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Source data remains unchanged unless the statement also updates or modifies it.
-- Result: SQL returns a tabular result set; JSON or scalar functions may return a single transformed value.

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
```

### 3. Concurrency, Isolation Levels & Deadlocks


#### Theory

- Read Committed Snapshot Isolation (RCSI): Enabled by default in Azure SQL Database. Readers see the last committed version of a row using row versioning instead of waiting on locks—meaning readers do not block writers, and writers do not block readers.
- Stricter Isolation Levels (REPEATABLE READ, SERIALIZABLE): Hold locks longer to prevent phantom/non-repeatable reads, which increases blocking.
- Deadlocks (Error 1205): A circular lock dependency where Session A holds Orders and waits for Inventory, while Session B holds Inventory and waits for Orders. SQL automatically kills one session ("deadlock victim") and throws Error 1205.
    - How to Prevent Deadlocks: Keep transactions short and always access tables in the exact same order across all procedures.
- Recommended Database Defaults: Keep Query Store ON, Automatic Tuning ON, Latest Compatibility Level, and a sensible MAXDOP (Maximum Degree of Parallelism—caps how many CPU cores one query can grab).

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Change existing column values only for rows matching the WHERE predicate.
-- Before: Rows contain the original values.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: Matching rows contain the SET values; non-matching rows remain unchanged.
-- Result: The statement reports the affected row count; no matching rows means nothing changes.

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
```

### Quick Exam Cheat Sheet

- Query slowed down after Tuesday's release, no code changes allowed? → Force the last good plan in Query Store.
- Database is blocked right now—who is the head blocker? → Query sys.dm_exec_requests (blocking_session_id).
- Yellow triangle (CONVERT_IMPLICIT) in execution plan? → Fix the data type mismatch (do not add an index).
- Readers blocking writers in Azure SQL? → Azure SQL defaults to RCSI so readers don't block writers.
- Error 1205? → Deadlock; fix with short transactions and consistent table access order.

## Storage Indexes & Table Partitioning

When tables grow to hundreds of millions or billions of rows, how data is physically stored and divided on disk determines whether queries finish in milliseconds or time out.

### 1. Rowstore vs. Columnstore Indexes


#### Theory


| Feature | Rowstore Index (B-Tree) | Columnstore Index |
| --- | --- | --- |
| How Data is Stored | Stores all columns of a single row together on a page. | Stores each column separately in highly compressed segments. |
| Best Workload | OLTP (Transactional): Looking up, inserting, or updating a few specific rows at a time (e.g., "Find Order #5042"). | OLAP (Analytics): Scanning millions/billions of rows to compute sums, averages, or counts across a few columns (e.g., "Total sales by country over 3 years"). |
| Key Advantage | Ultra-fast single-row seeks (Index Seek). | Extreme compression (repeating values like country names shrink dramatically) + Batch Mode execution (processes ~900–1,000 rows per CPU cycle instead of 1 row at a time). |
| Exam Trap | Slow for full-table analytical aggregations. | Never pick Columnstore for single-row point lookups (WHERE OrderID = 123). |


#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Create a database object from the supplied definition.
-- Before: The named database object may not exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The database object is available for later queries or operations.
-- Result: Success creates the object; duplicate or invalid definitions return an error.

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
```

### 2. Table Partitioning (Partition Elimination & Sliding Window)


#### Theory

- What it is: Splitting one massive table into smaller physical chunks (partitions)—most commonly by date/month—while keeping it looking like a single logical table to your queries.
- Partition Elimination: When a query filters on the partition key (e.g., WHERE OrderDate >= '2026-03-01' AND OrderDate < '2026-04-01'), SQL completely skips reading all other months and reads only the March partition.
- Partition Switching (Sliding Window Pattern): The fastest way to archive or delete old data. Instead of running a slow DELETE FROM Orders WHERE Year = 2020 (which locks rows and fills the transaction log), ALTER TABLE... SWITCH PARTITION moves an entire month's partition into an archive table in milliseconds as a pure metadata-only operation.

#### Practical Code

```sql
-- Example walkthrough:
-- Purpose: Create a table definition with the listed columns, types, keys, and constraints.
-- Before: The target table name does not exist.
-- Input: Use the names, parameters, or WHERE/SET values shown below.
-- After: The table and its structure are available for reads and writes.
-- Result: Success creates an empty table; duplicate names or incompatible options return an error.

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
```

### Quick Exam Cheat Sheet

- Single-row lookups (WHERE ID = 5)? → Rowstore Index.
- Summing billions of rows for a report? → Columnstore Index (compression + batch mode).
- Query only reads the relevant month/year partition? → Partition Elimination.
- Archive or purge old monthly data in seconds without locking? → Partition Switching (Sliding Window).
