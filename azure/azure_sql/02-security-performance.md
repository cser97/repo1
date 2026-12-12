# DP-800 Security & Performance — Visual Guide

Visual-first architecture and exam concepts for Azure SQL / SQL Server 2025 / Fabric SQL DB. Copy-pasteable syntax lives in [`repo2/azure_sql/02-security-performance.md`](https://github.com/cser97/repo2/blob/main/azure_sql/02-security-performance.md).

---

## 1. Data Protection & Least Privilege Identity

```mermaid
flowchart TD
    Q(["Who are you hiding data from?"])
    Q -->|"DBAs / Cloud Admins"| AE[("Always Encrypted<br/>Client encrypts; key in Key Vault")]
    Q -->|"App Users / AI Agents"| DDM["Dynamic Data Masking<br/>Masks output (not real encryption)"]
    Q -->|"Other Tenants / Users"| RLS["Row-Level Security<br/>Filter Function + Security Policy"]
    AE --> DET["Deterministic = equality joins<br/>Randomized + Enclave = range/pattern"]
    ID(["Passwordless Access"]) --> MI["Managed Identity (Entra ID)<br/>+ Database Scoped Credential"]
    ID --> PRM{{"DENY always overrides GRANT<br/>App calls Stored Proc: EXECUTE only"}}
```

Always Encrypted keeps keys outside SQL so even DBAs see ciphertext (Deterministic allows equality lookups; Randomized needs Secure Enclaves for searches), whereas DDM merely masks output and RLS silently filters rows per tenant. Prefer Managed Identity with zero hardcoded secrets, grant only `EXECUTE` on stored procedures instead of table access, and remember `DENY` always beats `GRANT`.

---

## 2. Performance Diagnostics, Parameter Sniffing & Concurrency

```mermaid
flowchart TD
    P(["Query / Database Slow?"]) -->|"Slowed down yesterday"| QS[("Query Store (History)<br/>Force last good plan")]
    P -->|"Blocked right now"| DMV["DMVs (Live Radar)<br/>sys.dm_exec_requests"]
    P -->|"One slow query"| EP{{"Execution Plan Red Flags"}}
    EP --> F1["Scan vs Seek | Thick Arrows<br/>CONVERT_IMPLICIT (fix type!)"]
    P -->|"Lopsided first parameter"| PS["Parameter Sniffing Fixes<br/>RECOMPILE | OPTIMIZE FOR | PSP"]
    P -->|"Blocking / Error 1205"| CC["RCSI (ON by default: no read/write block)<br/>Deadlock: short tx + same table order"]
```

Use Query Store for past regressions (and forcing known good plans) because DMVs hold only live state right now; yellow `CONVERT_IMPLICIT` warnings mean a data-type mismatch—fix the parameter type, never add an index. Azure SQL enables RCSI by default so readers don't block writers, while Error 1205 deadlocks are prevented with short transactions and consistent table access order.

---

## 3. Rowstore vs Columnstore & Table Partitioning

```mermaid
flowchart TD
    W(["Table Scale & Workload"])
    W -->|"OLTP: lookup / update 1 row"| RS[("Rowstore (B-Tree)<br/>All columns of 1 row together")]
    W -->|"OLAP: sum millions of rows"| CS[("Columnstore Index<br/>Compressed columns + Batch Mode")]
    W -->|"Huge table by Date / Month"| PT{{"Table Partitioning"}}
    PT -->|"Read 1 month only"| PE["Partition Elimination<br/>Skips all other partitions"]
    PT -->|"Purge / archive fast"| SW["SWITCH PARTITION<br/>Metadata-only (milliseconds)"]
```

Pick Rowstore B-Tree indexes for single-row OLTP seeks and Columnstore indexes for analytical scans where compression and Batch Mode (~900–1,000 rows per cycle) crush aggregation queries. Partitioning huge tables by date enables Partition Elimination to skip irrelevant chunks during reads and `SWITCH PARTITION` to archive entire months in milliseconds without heavy row-by-row `DELETE` logging.
