# DP-800 Core T-SQL — Visual Guide

Visual-first architecture and exam concepts for Azure SQL / SQL Server 2025 / Fabric SQL DB. Copy-pasteable syntax lives in [`repo2/azure_sql/01-core-t-sql.md`](https://github.com/cser97/repo2/blob/main/azure_sql/01-core-t-sql.md).

---

## 1. Specialized Table Types (Pick by Need)

```mermaid
flowchart TD
    Q(["Need more than a standard disk table?"])
    Q -->|"Time travel / audit"| T[("Temporal Table<br/>Current + History")]
    Q -->|"Tamper-evidence"| L[("Ledger Table<br/>Hash Digest in Blob")]
    Q -->|"Many-to-many links"| G[("Graph Table<br/>Node + Edge / MATCH")]
    Q -->|"Ultra-fast OLTP"| M[("In-Memory Table<br/>Lock-free RAM")]
    Q -->|"Query lake files"| E[("External Table<br/>ADLS Parquet / CSV")]
```

Temporal tables automatically track past row versions via `FOR SYSTEM_TIME AS OF`, whereas Ledger tables cryptographically hash transactions into an external digest to prove even DBAs never altered data. Choose Graph (`MATCH`) for networks, lock-free In-Memory tables for extreme write spikes, and External tables to read ADLS files without moving them.

---

## 2. Constraints & Auto-Numbering (`IDENTITY` vs `SEQUENCE`)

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

Engine-level constraints protect data from every app and AI agent: pair `NOT NULL` with `CHECK` because `NULL > 0` evaluates to Unknown and slips through, and note `DEFAULT` only fires when a column is omitted. Both `IDENTITY` (single table) and `SEQUENCE` (shared across tables) leave numbering gaps whenever transactions roll back.

---

## 3. Server-Side Logic, Ranking & Safe Transactions

```mermaid
flowchart TD
    REQ(["Query / Write Request"]) --> OBJ{{"Choose Object"}}
    OBJ -->|"Saved read"| V["View (WITH SCHEMABINDING)"]
    OBJ -->|"Reusable query"| TVF["Inline TVF (fastest UDF)"]
    OBJ -->|"Multi-step write"| SP[["Stored Proc + TRY...CATCH"]]
    SP -->|"Runtime error"| TX["SET XACT_ABORT ON + ROLLBACK + THROW"]
    V --> W["Window OVER() keeps all rows<br/>ROW_NUMBER (1,2,3) | RANK (1,1,3) | DENSE_RANK (1,1,2)"]
```

Inline Table-Valued Functions (iTVFs) outperform scalar UDFs because the optimizer merges them directly into the outer query, while `WITH SCHEMABINDING` locks base tables so schema changes cannot break views. For multi-step writes, pair `SET XACT_ABORT ON` with `TRY...CATCH`, check `XACT_STATE() <> 0` before `ROLLBACK`, and re-raise errors cleanly with `THROW;`.

---

## 4. Native JSON Flow (Shred, Build & Index)

```mermaid
flowchart TD
    JSON[/"JSON Payload ($ root)"/] -->|"Single value"| JV["JSON_VALUE()"]
    JSON -->|"Object {} or Array []"| JQ["JSON_QUERY()"]
    JSON -->|"Array -> rows"| OJ[["OPENJSON() + CROSS APPLY"]]
    SQL[("SQL Tables")] -->|"Key:Val / Array"| BLD["JSON_OBJECT() / JSON_ARRAY()"]
    SQL -->|"Nested JSON"| FJ["FOR JSON PATH (WITHOUT_ARRAY_WRAPPER)"]
    JSON -->|"Filter & index"| IDX{{"JSON_PATH_EXISTS vs JSON_CONTAINS<br/>Computed Col Index / CREATE JSON INDEX"}}
```

Use `JSON_VALUE` for single scalars, `JSON_QUERY` for nested objects or arrays, and `OPENJSON` with `CROSS APPLY` to shred arrays into relational rows you can join or filter. Storing JSON in the native binary `JSON` type speeds reads and enables `CREATE JSON INDEX` (with a clustered PK), while `JSON_PATH_EXISTS` checks key presence and `JSON_CONTAINS` matches values.

---

## 5. Choosing the Lightest Text Search & AI Authoring Tool

```mermaid
flowchart TD
    S(["Text Search Requirement"]) -->|"Exact ID / code"| EX["= (Seek index)"]
    S -->|"Simple wildcard / words"| LK["LIKE / Full-Text Search"]
    S -->|"Strict format (email / SKU)"| RX["REGEXP_LIKE / REGEXP_REPLACE"]
    S -->|"Typos / messy names"| FZ["EDIT_DISTANCE / JARO_WINKLER_SIMILARITY"]
    S -->|"Meaning, not exact words"| VEC[("Vector Search (see Part 3)")]
    AI(["Copilot / MCP Authoring"]) --> CTX{{"copilot-instructions.md + .vscode/mcp.json"}}
    CTX --> RBAC["Enforces existing least-privilege RBAC"]
```

Always pick the lightest search operator first: `=` or `LIKE` for simple lookups, native `REGEXP_*` functions for strict formats, and `JARO_WINKLER_SIMILARITY` (prefix-weighted 0–100 score) for typo-tolerant name matching. When using GitHub Copilot or SQL MCP Server, `.github/copilot-instructions.md` supplies naming rules and every query still obeys your login's existing least-privilege RBAC.
