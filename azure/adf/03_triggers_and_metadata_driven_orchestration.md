# 03 — Triggers & Metadata-Driven Orchestration

Visual-first guide to ADF trigger types, control-table metadata orchestration, and incremental watermark loading (high-water mark pattern).

---

## 1. Trigger Types (Schedule vs Tumbling Window vs Event)

```mermaid
flowchart TD
    T(["When should the pipeline run?"])
    T -->|"Every day at 2:00 AM"| SCH["Schedule Trigger<br/>(Simple clock; no slice retry)"]
    T -->|"Strict hourly/daily slices + backfill"| TW["Tumbling Window Trigger<br/>(Self-dependency + historical replay)"]
    T -->|"New file lands in ADLS"| EVT["Storage Event Trigger<br/>(Event Grid blob created/deleted)"]
    T -->|"Custom API / webhook"| CUS["Custom Event Trigger<br/>(Event Grid topic)"]
```

Pick **Schedule** triggers for straightforward daily runs, **Tumbling Window** triggers whenever slices depend on the previous hour succeeding or you need automatic historical backfills, and **Storage Event** triggers to react immediately as files drop into ADLS. Note that Tumbling Window triggers can link *1-to-1* to a single pipeline only—unlike Schedule triggers, which can fan out to multiple pipelines.

---

## 2. Metadata-Driven `Lookup` + `ForEach` Orchestration

```mermaid
flowchart TD
    CTL[("Control Table (Azure SQL)<br/>Table | Watermark | SinkPath | ActiveFlag")] --> LKP[["Lookup Activity<br/>(SELECT WHERE ActiveFlag = 1)"]]
    LKP -->|"Array of active tables"| FE{{"ForEach Loop<br/>(Sequential or Parallel batchCount)"}}
    FE -->|"1. Get max source date"| CPY[["Copy Activity<br/>(Incremental delta query)"]]
    CPY -->|"2. Success -> update watermark"| SP[["Stored Proc Activity<br/>(Save new watermark)"]]
```

In a metadata-driven framework, one control table holds every source table's schema, target path, `ActiveFlag`, and `LastWatermark`. A single `Lookup` reads the active rows and feeds them to `ForEach`, executing Copy → Update Watermark for every table cleanly—letting you pause or re-run any table with a single SQL `UPDATE`.

---

## 3. Incremental Watermark Pattern (Avoid Full Reloads)

```mermaid
flowchart TD
    S1["1. Lookup Old Watermark<br/>(e.g. 2026-12-01)"] --> S2["2. Lookup New High-Water Mark<br/>(SELECT MAX(ModifiedDate) FROM Source)"]
    S2 --> S3[["3. Copy WHERE ModifiedDate ><br/>Old AND <= New"]]
    S3 -->|"Succeeded!"| S4["4. Update Control Table<br/>(Set Watermark = New)"]
    S3 -->|"Failed!"| S5(["Watermark untouched —<br/>next run retries safely"])
```

Bounding the Copy query between **Old Watermark** and **New High-Water Mark** prevents missing or double-reading rows that arrive *while* the copy is executing. Only update the control table **after** the Copy activity succeeds so failed runs automatically re-pull the exact same safe window on the next retry.
