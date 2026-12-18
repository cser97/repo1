# DP-800 Security & Performance — Visual Guide

Visual-first architecture and exam concepts for Azure SQL / SQL Server 2025 / Fabric SQL DB. Copy-pasteable syntax lives in [`repo2/azure_sql/02-security-performance.md`](https://github.com/cser97/repo2/blob/main/azure_sql/02-security-performance.md).

---

## 1. Roles, Access & Data Protection

"Encrypt the database" is not a single decision — security in Azure SQL flows through three layers: **Authentication** (who you are), **Authorization** (what roles/permissions you hold), and **Data Protection** (what rows or columns you can actually see).

```mermaid
flowchart TD
    WHO(["1. Authentication<br/>Who are you?"])
    WHO -->|"Best Practice"| ENTRA["Microsoft Entra ID<br/>(Users, Groups, Managed Identity)<br/>CREATE USER ... FROM EXTERNAL PROVIDER"]
    WHO -->|"Legacy / Break-glass"| SQLLOGIN["SQL Login + Password<br/>(master DB login -> DB user)"]

    ENTRA --> AUTHZ
    SQLLOGIN --> AUTHZ

    AUTHZ(["2. Authorization<br/>What can you touch?"])
    AUTHZ -->|"Broad Built-in"| BUILTIN["db_datareader | db_datawriter<br/>db_ddladmin | db_owner"]
    AUTHZ -->|"Least Privilege (Prod)"| CUSTOM["Custom Role (e.g. AppRole)<br/>GRANT EXECUTE ON SCHEMA::dbo<br/>DENY raw table SELECT/INSERT"]

    BUILTIN --> DATA
    CUSTOM --> DATA

    DATA(["3. Data Protection<br/>What do you see?"])
    DATA -->|"Hide rows by tenant/user"| RLS["Row-Level Security (RLS)<br/>Filter Function + Policy"]
    DATA -->|"Mask output (not encryption)"| DDM["Dynamic Data Masking (DDM)<br/>UNMASK only for privileged roles"]
    DATA -->|"Hide from DBAs & Admins"| AE["Always Encrypted<br/>Key stays in Key Vault / client"]
    DATA -->|"Disk & backups at rest"| TDE["TDE (On by default)<br/>Protects stolen .mdf/.bak files"]
```

```mermaid
flowchart TD
    Q(["Who are you hiding data from?"])
    Q -->|"DBAs / Cloud Admins"| AE[("Always Encrypted<br/>Client encrypts; key in Key Vault")]
    Q -->|"App Users / AI Agents"| DDM["Dynamic Data Masking<br/>Masks output (not real encryption)"]
    Q -->|"Other Tenants / Users"| RLS["Row-Level Security<br/>Filter Function + Security Policy"]
    AE --> DET["Deterministic = equality joins<br/>Randomized + Enclave = range/pattern"]
```

| Concept | What It Does | Production / Exam Gotcha |
| :--- | :--- | :--- |
| **Entra ID + Managed Identity** | Passwordless auth (`FROM EXTERNAL PROVIDER`) | Prefer Entra **Groups** over individual users to manage access in one place. |
| **Contained DB User** | User lives inside the user DB (no `master` login) | Keeps DBs portable across servers/failovers without orphaned logins. |
| **`db_datareader` / `db_datawriter`** | Read or write **all** tables in the DB | Too broad for apps; best for analyst read-only roles. |
| **`db_ddladmin` / `db_owner`** | Schema DDL vs. full DB control | `db_owner` still **cannot** bypass **Always Encrypted** (keys live outside SQL). |
| **Custom Role + `EXECUTE`** | App only calls Stored Procedures | Limits blast radius if app credentials leak; blocks raw `SELECT *` or `DROP`. |
| **`DENY` vs `GRANT`** | Explicit block vs. explicit allow | **`DENY` always wins** over `GRANT` (except `db_owner` / `sysadmin`). |
| **TDE vs Always Encrypted** | TDE = disk/backup; AE = column-level | **TDE** doesn't stop a DBA running `SELECT`; **Always Encrypted** does. |

**Catch:** Never pitch **Dynamic Data Masking (DDM)** as real security — anyone with ad-hoc query access can still infer masked values using `WHERE` probes, whereas **Always Encrypted** keeps the key outside SQL so even DBAs see ciphertext. On the trade-off side, **Deterministic** encryption enables joins but leaks duplicate patterns; **Randomized** stops pattern leaks but requires **Secure Enclaves** for rich searches.

---

## 2. Performance Diagnostics, Parameter Sniffing & Concurrency

When an app suddenly slows down, guessing at random indexes wastes hours and can make writes even slower. This diagnostic map routes you straight to the right tool based on **when** the problem happened — yesterday's regression, live blocking right now, or one bad execution plan.

```mermaid
flowchart TD
    P(["Query / Database Slow?"]) -->|"Slowed down yesterday"| QS[("Query Store (History)<br/>Force last good plan")]
    P -->|"Blocked right now"| DMV["DMVs (Live Radar)<br/>sys.dm_exec_requests"]
    P -->|"One slow query"| EP{{"Execution Plan Red Flags"}}
    EP --> F1["Scan vs Seek | Thick Arrows<br/>CONVERT_IMPLICIT (fix type!)"]
    P -->|"Lopsided first parameter"| PS["Parameter Sniffing Fixes<br/>RECOMPILE | OPTIMIZE FOR | PSP"]
    P -->|"Blocking / Error 1205"| CC["RCSI (ON by default: no read/write block)<br/>Deadlock: short tx + same table order"]
```

**Why this matters in production:** Think of **DMVs** as a live webcam and **Query Store** as DVR playback — once a bad query finishes, DMVs forget it, while Query Store lets you compare plans and force the last good one in seconds. Watch closely for yellow **`CONVERT_IMPLICIT`** warnings in plans: adding an index will *not* fix a data-type mismatch, so fix the parameter type instead.

---

## 3. Rowstore vs Columnstore & Table Partitioning

Storing rows together is ideal when an app updates one order by ID, but terrible when an executive dashboard sums a single column across 200 million orders. Matching the storage layout and partitioning strategy to your workload pattern avoids burning I/O on data you never asked for.

```mermaid
flowchart TD
    W(["Table Scale & Workload"])
    W -->|"OLTP: lookup / update 1 row"| RS[("Rowstore (B-Tree)<br/>All columns of 1 row together")]
    W -->|"OLAP: sum millions of rows"| CS[("Columnstore Index<br/>Compressed columns + Batch Mode")]
    W -->|"Huge table by Date / Month"| PT{{"Table Partitioning"}}
    PT -->|"Read 1 month only"| PE["Partition Elimination<br/>Skips all other partitions"]
    PT -->|"Purge / archive fast"| SW["SWITCH PARTITION<br/>Metadata-only (milliseconds)"]
```

**Catch:** Partitioning is often misunderstood — it is mainly a **data lifecycle tool** (making monthly purges instant via metadata-only **`SWITCH PARTITION`**), not a magic speedup for every query. If your `WHERE` clause does not filter on the partition key, SQL still scans all partitions; similarly, avoid **Columnstore** on tiny tables with heavy single-row updates, which fragment compression into slow delta stores.
