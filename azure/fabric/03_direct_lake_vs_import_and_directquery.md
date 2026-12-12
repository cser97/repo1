# 03 — Direct Lake vs Import vs DirectQuery

Visual-first guide to Power BI Semantic Model storage modes in Fabric, comparing legacy `model.bim`/AAS Import against modern Direct Lake, framing, and fallback triggers.

---

## 1. Comparing the Three Storage Modes

```mermaid
flowchart TD
    Q(["Power BI Semantic Model Mode"])
    Q -->|"Copy data on refresh schedule"| IMP["Import Mode (Legacy AAS / model.bim)<br/>(Fastest DAX | RAM copy | Stale until refresh)"]
    Q -->|"Translate every click to SQL"| DQ["DirectQuery Mode<br/>(Real-time | Slower | Heavy SQL CU load)"]
    Q -->|"Load V-Ordered Delta from OneLake"| DL["Direct Lake Mode (Fabric)<br/>(Import speed + NO copy refresh!)"]
```

Legacy **Import** models (built with `model.bim` on SSAS/AAS or Power BI Pro) copy every row into VertiPaq RAM on a schedule, duplicating storage and going stale between refreshes, while **DirectQuery** hits the SQL endpoint on every visual click. **Direct Lake** gives you Import-level speed by paging V-Ordered Delta Parquet columns directly from OneLake on demand—with zero data copy.

---

## 2. How Framing Works (Refresh Without Copying Data)

```mermaid
sequenceDiagram
    participant SPK as Spark / Warehouse
    participant OL as OneLake Delta Table
    participant DL as Direct Lake Model
    participant BI as Power BI Report
    SPK->>OL: Write new Delta commit (v12)
    DL->>OL: Framing (reads metadata pointer to v12 ONLY — seconds!)
    BI->>DL: User clicks filter visual
    DL->>OL: Loads ONLY needed Parquet columns into RAM
    OL-->>BI: Returns fast VertiPaq result
```

A Direct Lake "refresh" (**framing**) doesn't copy rows across the network—it simply updates the semantic model's metadata pointer to the latest Delta transaction log version in seconds. Columns stay on OneLake until a user's visual actually queries them, keeping memory footprint small and data fresh right after ETL finishes.

---

## 3. Direct Lake Fallback Triggers (Exam Trap!)

```mermaid
flowchart TD
    DL["Direct Lake Model"] --> CHK{{"Check Fallback Triggers"}}
    CHK -->|"Points to a SQL View (not table)"| FB["Silently falls back to DirectQuery!<br/>(Performance drops)"]
    CHK -->|"Exceeds F-SKU row / file guardrail"| FB
    CHK -->|"RLS/OLS blocks OneLake read"| FB
    CHK -->|"Direct Lake on Delta Table + clean Star"| OK(["Stays in fast Direct Lake mode"])
```

If a Direct Lake model suddenly feels sluggish, check **Performance Analyzer** for accidental **DirectQuery fallback**. The most common culprits are pointing the model at a **SQL View** instead of a physical Delta table, exceeding your F-SKU's max row/Parquet-file guardrail, or applying SQL-endpoint RLS without matching OneLake permissions (fix with **`DirectLakeBehavior = DirectLakeOnly`** to catch fallbacks loudly).
