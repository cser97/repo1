# 03 — Triggers & Metadata-Driven Orchestration

Visual-first guide to ADF trigger types, control-table metadata orchestration, and incremental watermark loading (high-water mark pattern).

---

## 1. Trigger Types (Schedule vs Tumbling Window vs Event)

Running a pipeline on a plain clock works fine until a 2:00 AM job fails, data lands late, or you need to backfill 30 days of historical slices in strict order. Picking the wrong trigger forces you to bolt brittle retry loops and manual replays onto your pipeline later. The decision flow below matches each operational pattern to the right ADF trigger.

```mermaid
flowchart TD
    T(["When should the pipeline run?"])
    T -->|"Every day at 2:00 AM"| SCH["Schedule Trigger<br/>(Simple clock; no slice retry)"]
    T -->|"Strict hourly/daily slices + backfill"| TW["Tumbling Window Trigger<br/>(Self-dependency + historical replay)"]
    T -->|"New file lands in ADLS"| EVT["Storage Event Trigger<br/>(Event Grid blob created/deleted)"]
    T -->|"Custom API / webhook"| CUS["Custom Event Trigger<br/>(Event Grid topic)"]
```

**Catch:** **Tumbling Window** triggers look tempting for everything, but they enforce a strict **1-to-1 link** with a single pipeline — unlike **Schedule** triggers, which can fan out to many pipelines at once. Also watch out for **Storage Event** triggers during bulk uploads: dropping 1,000 tiny files fires 1,000 separate pipeline runs and spikes your ADF orchestration bill unless you batch or debounce upstream.

---

## 2. Metadata-Driven `Lookup` + `ForEach` Orchestration

When you ingest dozens or hundreds of tables on the same schedule, building separate orchestration logic for each one makes disabling, prioritizing, or re-running a single table unnecessarily slow. You need one control plane that decides *what* to load at runtime instead of hardcoding it in JSON. The flow below drives an entire ingestion fleet from a single SQL control table.

```mermaid
flowchart TD
    CTL[("Control Table (Azure SQL)<br/>Table | Watermark | SinkPath | ActiveFlag")] --> LKP[["Lookup Activity<br/>(SELECT WHERE ActiveFlag = 1)"]]
    LKP -->|"Array of active tables"| FE{{"ForEach Loop<br/>(Sequential or Parallel batchCount)"}}
    FE -->|"1. Get max source date"| CPY[["Copy Activity<br/>(Incremental delta query)"]]
    CPY -->|"2. Success -> update watermark"| SP[["Stored Proc Activity<br/>(Save new watermark)"]]
```

**Why this matters in production:** Your **control table** becomes the single switchboard — pausing a noisy table or changing its target folder takes one SQL `UPDATE`, zero deployments. Watch two hidden ADF limits on `Lookup`: it caps output at **5,000 rows or 4 MB** (so large table catalogs need pagination or a wrapper batch), and ADF limits **`ForEach` nesting** — you can't put a `ForEach` directly inside another `ForEach` without calling a child pipeline.

---

## 3. Incremental Watermark Pattern (Avoid Full Reloads)

Re-copying an entire 500 GB table every night burns DIUs, saturates your source database, and stretches batch windows past morning SLAs. Simply querying `WHERE ModifiedDate > OldWatermark` with no upper bound introduces a subtler bug: rows inserted *while* the copy is running can slip past the boundary and vanish forever. The 4-step pattern below locks both ends of the window so every run is repeatable.

```mermaid
flowchart TD
    S1["1. Lookup Old Watermark<br/>(e.g. 2026-12-01)"] --> S2["2. Lookup New High-Water Mark<br/>(SELECT MAX(ModifiedDate) FROM Source)"]
    S2 --> S3[["3. Copy WHERE ModifiedDate ><br/>Old AND <= New"]]
    S3 -->|"Succeeded!"| S4["4. Update Control Table<br/>(Set Watermark = New)"]
    S3 -->|"Failed!"| S5(["Watermark untouched —<br/>next run retries safely"])
```

**Catch:** Updating the watermark **strictly after** the Copy succeeds gives you safe automatic retries — if a network blip kills step 3, the next run re-pulls the exact same slice. The classic production blind spot is **hard deletes and late-arriving records**: a watermark column only catches new or updated rows, so you still need soft-delete flags, Change Tracking/CDC, or a periodic reconciliation pass to catch deleted rows.

---

## 4. REST API Pagination & Web vs WebHook Activity

External APIs split large JSON payloads across pages and sometimes run async jobs that take minutes to finish. ADF handles both natively without writing Python loops — as long as you pick the right pagination rule and callback activity.

```mermaid
flowchart TD
    API[/"External REST API"/] --> PAG{{"Paginated Extract?"}}
    PAG -->|"Yes (Copy REST source)"| RUL["Pagination Rules<br/>(AbsoluteUrl / RFC5988 / nextLink / EndCondition)"]
    PAG -->|"Async long job (>1 min)"| WH["WebHook Activity<br/>(Passes callBackUri; waits for POST)"]
    PAG -->|"Quick REST call (<1 min)"| WEB["Web Activity<br/>(OAuth token / trigger / alert)"]
```

**Why this matters in production:** Use **Web Activity** for short calls (`<1 min`, e.g., fetching an OAuth token or posting a Teams alert), and **WebHook Activity** when a remote job runs asynchronously so ADF pauses without burning activity timeouts waiting. For **Copy Activity** REST pagination, `AbsoluteUrl` + `$.nextLink` handles 90% of enterprise APIs, while `EndCondition` stops the loop cleanly when `null` or empty.

---

<details>
<summary><strong>Reference: Inspection, Control-Flow & Databricks Handshake Activities</strong></summary>

#### Lookup vs Get Metadata vs Validation
- **`Lookup`**: Reads SQL rows / JSON config (`max 5,000 rows or 4 MB`; toggle `FirstRowOnly` for single watermark).
- **`Get Metadata`**: Inspects files/folders without reading content (`childItems`, `lastModified`, `exists`, `itemName`, `size`).
- **`Validation`**: Polls until a file/table arrives (timeout + sleep interval) before Copy starts.

#### Key Control-Flow Rules
- **`ForEach`**: `batchCount` max **`50`** parallel threads; **no direct nested `ForEach`** — call a child pipeline via **`Execute Pipeline`**.
- **Branching & helpers**: `If Condition`, `Switch`, `Filter` (pre-filter `childItems`), `Until` (loop until expression true), `Append Variable` (collect arrays — watch race conditions in parallel loops!).
- **Databricks Notebook handshake**: Pass params via `baseParameters` → return telemetry JSON back to ADF via `dbutils.notebook.exit(json_str)` → read with `@activity('NB').output.runOutput`.

</details>
