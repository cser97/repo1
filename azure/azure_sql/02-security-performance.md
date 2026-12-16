# DP-800 Security & Performance — Visual Guide

Visual-first architecture and exam concepts for Azure SQL / SQL Server 2025 / Fabric SQL DB. Copy-pasteable syntax lives in [`repo2/azure_sql/02-security-performance.md`](https://github.com/cser97/repo2/blob/main/azure_sql/02-security-performance.md).

---

## 1. Data Protection & Least Privilege Identity

"Encrypt the database" is not a single decision — the right defense depends on **who** you are trying to keep out of the data (an admin, a curious app user, or another customer tenant). This map pairs each threat with the matching SQL control and shows how passwordless identities tie it together.

```mermaid
flowchart TD
    Q(["Who are you hiding data from?"])
    Q -->|"DBAs / Cloud Admins"| AE[("Always Encrypted<br/>Client encrypts; key in Key Vault")]
    Q -->|"App Users / AI Agents"| DDM["Dynamic Data Masking<br/>Masks output (not real encryption)"]
    Q -->|"Other Tenants / Users"| RLS["Row-Level Security<br/>Filter Function + Security Policy"]
    AE --> DET["Deterministic = equality joins<br/>Randomized + Enclave = range/pattern"]
```

```mermaid
flowchart TD
    ID(["Passwordless Access"]) --> MI["Managed Identity (Entra ID)<br/>+ Database Scoped Credential"]
    ID --> PRM{{"DENY always overrides GRANT<br/>App calls Stored Proc: EXECUTE only"}}
```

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
