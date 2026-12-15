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
