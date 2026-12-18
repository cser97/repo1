# DP-800 Core T-SQL — Visual Guide

Visual-first architecture and exam concepts for Azure SQL / SQL Server 2025 / Fabric SQL DB. Copy-pasteable syntax lives in [`repo2/azure_sql/01-core-t-sql.md`](https://github.com/cser97/repo2/blob/main/azure_sql/01-core-t-sql.md).

---

## 1. Specialized Table Types (Pick by Need)

A standard disk table handles everyday reads and writes well, but breaks down fast when auditors ask what a row looked like last Tuesday, demand proof nobody tampered with it, or ask you to query graph relationships. Instead of hand-rolling fragile triggers or shadow audit tables, pick the built-in table type designed for that job.

```mermaid
flowchart TD
    Q(["Need more than a standard disk table?"])
    Q -->|"Time travel / audit"| T[("Temporal Table<br/>Current + History")]
    Q -->|"Tamper-evidence"| L[("Ledger Table<br/>Hash Digest in Blob")]
    Q -->|"Many-to-many links"| G[("Graph Table<br/>Node + Edge / MATCH")]
    Q -->|"Ultra-fast OLTP"| M[("In-Memory Table<br/>Lock-free RAM")]
    Q -->|"Query lake files"| E[("External Table<br/>ADLS Parquet / CSV")]
```

**Catch:** Teams often mix up **Temporal** and **Ledger** — Temporal tracks *history* so you can run `FOR SYSTEM_TIME AS OF`, but a DBA could still alter rows without leaving proof, whereas Ledger writes a **cryptographic hash digest** to immutable storage to prove tamper-evidence. Also reserve **In-Memory** tables for real latch/lock contention, because RAM capacity is far more expensive and rigid than disk.

---

## 2. Constraints & Auto-Numbering (`IDENTITY` vs `SEQUENCE`)

Trusting application code or AI agents to validate every insert is a losing bet — the moment a batch script or hotfix bypasses the app, bad rows sneak straight into production. Engine-level constraints enforce your business rules at the database door no matter who writes the query.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "FOREIGN KEY (ON DELETE CASCADE)"
    CUSTOMERS {
        int CustomerID PK "UNIQUE + NOT NULL"
        string Email UK "1 NULL allowed"
    }
    ORDERS {
        int OrderID PK "IDENTITY (1 table)"
        int SharedNo "SEQUENCE (multi-table)"
        int Qty "NOT NULL + CHECK (> 0)"
        string Status "DEFAULT 'New' (skipped if NULL)"
    }
```

**Why this matters in production:** SQL's three-valued logic creates two classic exam traps: `CHECK (Qty > 0)` silently allows `NULL` unless paired with `NOT NULL` (because `NULL > 0` evaluates to Unknown), and `DEFAULT` is skipped if a caller explicitly passes `NULL`. Also never promise gap-free invoice numbers from **`IDENTITY`** or **`SEQUENCE`** — rolled-back transactions always burn a number for concurrency speed.

---

## 3. Server-Side Logic, Ranking & Safe Transactions

Putting reusable logic in the wrong SQL object can quietly tank query plans — or leave half-finished money transfers committed when step three throws an error. This map shows which programmable object fits each job and how to wrap multi-step writes so failures roll back cleanly.

```mermaid
flowchart TD
    REQ(["Query / Write Request"]) --> OBJ{{"Choose Object"}}
    OBJ -->|"Saved read"| V["View (WITH SCHEMABINDING)"]
    OBJ -->|"Reusable query"| TVF["Inline TVF (fastest UDF)"]
    OBJ -->|"Multi-step write"| SP[["Stored Proc + TRY...CATCH"]]
    SP -->|"Runtime error"| TX["SET XACT_ABORT ON + ROLLBACK + THROW"]
    V --> W["Window OVER() keeps all rows<br/>ROW_NUMBER (1,2,3) | RANK (1,1,3) | DENSE_RANK (1,1,2)"]
```

**Catch:** Always prefer an **Inline TVF** over a scalar or multi-statement UDF — the optimizer merges it directly into the outer query like a macro instead of invoking it row by row. For writes, `TRY...CATCH` alone does **not** automatically roll back every error class; pairing it with **`SET XACT_ABORT ON`**, checking `XACT_STATE() <> 0`, and re-raising via **`THROW;`** prevents orphaned open transactions that freeze other users.

---

## 4. Native JSON Flow (Shred, Build & Index)

Modern APIs send nested JSON payloads that do not fit neatly into flat tables, yet flattening everything into `NVARCHAR(MAX)` and searching with `LIKE '%key%'` forces painful full-table scans. This flow shows which built-in SQL function parses, emits, and indexes JSON depending on the shape you need back.

```mermaid
flowchart TD
    JSON[/"JSON Payload ($ root)"/] -->|"Single value"| JV["JSON_VALUE()"]
    JSON -->|"Object {} or Array []"| JQ["JSON_QUERY()"]
    JSON -->|"Array -> rows"| OJ[["OPENJSON() + CROSS APPLY"]]
    JSON -->|"Filter & index"| IDX{{"JSON_PATH_EXISTS vs JSON_CONTAINS<br/>Computed Col Index / CREATE JSON INDEX"}}
```

```mermaid
flowchart TD
    SQL[("SQL Tables")] -->|"Key:Val / Array"| BLD["JSON_OBJECT() / JSON_ARRAY()"]
    SQL -->|"Nested JSON"| FJ["FOR JSON PATH (WITHOUT_ARRAY_WRAPPER)"]
```

**Catch:** The most common bug is returning `NULL` silently because you used **`JSON_VALUE()`** on an object or array — it only returns scalars, while **`JSON_QUERY()`** returns `{}` or `[]`. In production, avoid parsing JSON blobs in `WHERE` clauses unindexed: either promote hot keys to indexed computed columns or use the native binary **`JSON` type** with **`CREATE JSON INDEX`** (requires a clustered primary key).

---

## 5. Choosing the Lightest Text Search & AI Authoring Tool

Throwing vector embeddings or heavy regex at every string filter wastes CPU and money when a simple indexed lookup would finish in microseconds. This decision path starts with the cheapest exact match and steps up to fuzzy or semantic search only when the query actually demands it.

```mermaid
flowchart TD
    S(["Text Search Requirement"]) -->|"Exact ID / code"| EX["= (Seek index)"]
    S -->|"Simple wildcard / words"| LK["LIKE / Full-Text Search"]
    S -->|"Strict format (email / SKU)"| RX["REGEXP_LIKE / REGEXP_REPLACE"]
    S -->|"Typos / messy names"| FZ["EDIT_DISTANCE / JARO_WINKLER_SIMILARITY"]
    S -->|"Meaning, not exact words"| VEC[("Vector Search (see Part 3)")]
```

```mermaid
flowchart TD
    AI(["Copilot / MCP Authoring"]) --> CTX{{"copilot-instructions.md + .vscode/mcp.json"}}
    CTX --> RBAC["Enforces existing least-privilege RBAC"]
```

**Why this matters in production:** Leading wildcards like `LIKE '%abc'` and fuzzy functions break normal B-Tree index seeks, so keep high-volume filters on `=` or prefix-only patterns whenever you can. On the AI side, remember that **Copilot instructions** guide naming and style only — they are never a security boundary; real protection always comes from your login's **least-privilege RBAC** in SQL.

---

## Appendix: Core T-SQL Syntax (Ordered 1–5)

<details>
<summary><b>1. Specialized Table Types (Temporal, Ledger, Graph)</b></summary>

```sql
-- Temporal Table (Time Travel)
CREATE TABLE dbo.EmployeeSalary (
    EmpID     INT PRIMARY KEY,
    Salary    DECIMAL(12, 2) NOT NULL,
    ValidFrom DATETIME2 GENERATED ALWAYS AS ROW START NOT NULL,
    ValidTo   DATETIME2 GENERATED ALWAYS AS ROW END   NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.EmployeeSalaryHistory));

SELECT EmpID, Salary FROM dbo.EmployeeSalary FOR SYSTEM_TIME AS OF '2026-12-11T00:00:00';

-- Ledger Table (Tamper-Evident Hash)
CREATE TABLE dbo.AuditPayments (
    PaymentID INT PRIMARY KEY,
    Amount    DECIMAL(12, 2) NOT NULL
)
WITH (SYSTEM_VERSIONING = ON, LEDGER = ON);

-- Graph Table (NODE / EDGE / MATCH)
CREATE TABLE dbo.Person (PersonID INT PRIMARY KEY, Name NVARCHAR(100)) AS NODE;
CREATE TABLE dbo.Follows AS EDGE;

SELECT p1.Name, p2.Name
FROM dbo.Person p1, dbo.Follows f, dbo.Person p2
WHERE MATCH(p1-(f)->p2);
```

</details>

<details>
<summary><b>2. Constraints & Auto-Numbering (IDENTITY vs. SEQUENCE)</b></summary>

```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    Email NVARCHAR(255) UNIQUE NOT NULL
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT NOT NULL,
    ExternalRef NVARCHAR(50) UNIQUE,
    Quantity INT NOT NULL CHECK (Quantity > 0),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    CONSTRAINT FK_Orders_Customers FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID) ON DELETE CASCADE
);

-- IDENTITY (single table)
CREATE TABLE SupportTickets (
    TicketID INT IDENTITY(1, 1) PRIMARY KEY,
    Issue NVARCHAR(200) NOT NULL
);

-- SEQUENCE (shared across multiple tables)
CREATE SEQUENCE GlobalOrderSeq AS INT START WITH 1000 INCREMENT BY 1;
CREATE TABLE OnlineOrders (OrderID INT PRIMARY KEY DEFAULT (NEXT VALUE FOR GlobalOrderSeq), Amount DECIMAL(10, 2));
CREATE TABLE InStoreOrders (OrderID INT PRIMARY KEY DEFAULT (NEXT VALUE FOR GlobalOrderSeq), Amount DECIMAL(10, 2));
```

</details>

<details>
<summary><b>3. Server-Side Logic, Ranking & Safe Transactions</b></summary>

```sql
-- View with SCHEMABINDING
CREATE VIEW dbo.vw_ActiveCustomers WITH SCHEMABINDING AS
    SELECT CustomerID, FullName, Email FROM dbo.Customers WHERE IsActive = 1;
GO

-- Inline Table-Valued Function (preferred over scalar UDF)
CREATE FUNCTION dbo.fn_GetCustomerOrders (@CustomerID INT)
RETURNS TABLE AS RETURN (
    SELECT OrderID, OrderDate, TotalAmount FROM dbo.Orders WHERE CustomerID = @CustomerID
);
GO

-- Window Ranking + Running Total
WITH RankedOrders AS (
    SELECT CustomerID, OrderID, OrderDate, TotalAmount,
        ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY TotalAmount DESC, OrderID ASC) AS RowNum,
        SUM(TotalAmount) OVER (PARTITION BY CustomerID ORDER BY OrderDate ASC, OrderID ASC ROWS UNBOUNDED PRECEDING) AS RunningTotal
    FROM dbo.Orders
)
SELECT CustomerID, OrderID, TotalAmount, RunningTotal FROM RankedOrders WHERE RowNum <= 3;

-- Safe Transaction (XACT_ABORT + TRY...CATCH + THROW)
CREATE PROCEDURE dbo.usp_SafeTransferStock @ProductID INT, @Qty INT AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;
    BEGIN TRY
        BEGIN TRANSACTION;
        UPDATE dbo.Inventory SET Stock = Stock - @Qty WHERE ProductID = @ProductID AND Stock >= @Qty;
        IF @@ROWCOUNT = 0 THROW 50001, 'Insufficient stock or invalid ProductID.', 1;
        INSERT INTO dbo.StockLog (ProductID, ChangeQty, LoggedAt) VALUES (@ProductID, -@Qty, GETUTCDATE());
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END;
GO
```

</details>

<details>
<summary><b>4. Native JSON Flow (Shred, Build & Index)</b></summary>

```sql
-- Shred JSON
SELECT o.OrderID,
    JSON_VALUE(o.OrderJson, '$.customer') AS CustomerName,
    JSON_QUERY(o.OrderJson, '$.items') AS RawItemsArray,
    item.SKU, item.Quantity
FROM dbo.Orders AS o
CROSS APPLY OPENJSON(o.OrderJson, '$.items') WITH (SKU NVARCHAR(20) '$.sku', Quantity INT '$.qty') AS item
WHERE ISJSON(CAST(o.OrderJson AS NVARCHAR(MAX))) = 1;

-- Build & Modify JSON
SELECT c.CustomerID, JSON_OBJECT('customer': c.FullName, 'orderIds': JSON_ARRAYAGG(o.OrderID)) AS CustomerPayload
FROM dbo.Customers AS c JOIN dbo.Orders AS o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID, c.FullName;

UPDATE dbo.Orders SET OrderJson = JSON_MODIFY(OrderJson, '$.channel', 'mobile') WHERE OrderID = 101;

-- Index & Filter JSON
ALTER TABLE dbo.Orders ADD SalesChannel AS CAST(JSON_VALUE(OrderJson, '$.channel') AS NVARCHAR(20));
CREATE INDEX IX_Orders_SalesChannel ON dbo.Orders(SalesChannel);
CREATE JSON INDEX IX_Orders_OrderJson ON dbo.Orders(OrderJson);

SELECT OrderID FROM dbo.Orders
WHERE JSON_PATH_EXISTS(OrderJson, '$.channel') = 1
  AND JSON_CONTAINS(OrderJson, 'web', '$.channel') = 1;
```

</details>

<details>
<summary><b>5. Text Search, Fuzzy Matching & SQL MCP Config</b></summary>

```sql
-- Regex & Fuzzy
SELECT CustomerID, Email FROM dbo.Customers
WHERE NOT REGEXP_LIKE(Email, '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');

SELECT REGEXP_REPLACE(RawPhone, '[^0-9]', '') AS CleanDigits FROM dbo.Contacts;
SELECT REGEXP_SUBSTR(Notes, 'ORD-[0-9]{5}') AS ExtractedOrderCode FROM dbo.SupportTickets;

SELECT a.CustomerName AS Name1, b.CustomerName AS Name2
FROM dbo.Customers AS a JOIN dbo.Customers AS b ON a.CustomerID < b.CustomerID
WHERE JARO_WINKLER_SIMILARITY(a.CustomerName, b.CustomerName) >= 90;
```

```json
// .vscode/mcp.json
{
  "servers": {
    "sql-mcp-server": {
      "type": "http",
      "url": "https://azurecontainerapps.io"
    }
  }
}
```

</details>
