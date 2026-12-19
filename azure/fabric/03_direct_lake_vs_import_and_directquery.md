# 03 — Direct Lake vs Import vs DirectQuery

Visual-first guide to Power BI Semantic Model storage modes in Fabric, comparing legacy `model.bim`/AAS Import against modern Direct Lake, framing, and fallback triggers.

---

## 1. Comparing the Three Storage Modes

For years, Power BI teams had to pick a painful compromise: either **copy** every row into memory on a schedule (fast dashboards, stale data) or run **live SQL** on every click (fresh data, sluggish charts). Fabric introduces a third option—**Direct Lake**—that bridges the gap between the two legacy modes shown below.

```mermaid
flowchart TD
    Q(["Power BI Semantic Model Mode"])
    Q -->|"Copy data on refresh schedule"| IMP["Import Mode (Legacy AAS / model.bim)<br/>(Fastest DAX | RAM copy | Stale until refresh)"]
    Q -->|"Translate every click to SQL"| DQ["DirectQuery Mode<br/>(Real-time | Slower | Heavy SQL CU load)"]
    Q -->|"Load V-Ordered Delta from OneLake"| DL["Direct Lake Mode (Fabric)<br/>(Import speed + NO copy refresh!)"]
```

**Why this matters in production:** Legacy **Import** eats RAM for a full duplicate copy of your data, while **DirectQuery** hammers your SQL endpoint (and burns CUs) every time a user clicks a slicer. **Direct Lake** skips the copy step entirely—though remember it still loads the *columns being queried* into memory, so massive, unpruned tables can still bump into your F-SKU's RAM ceiling.

---

## 2. How Framing Works (Refresh Without Copying Data)

In Import mode, hitting "Refresh" on a 500-million-row table can take an hour because Power BI has to re-read and re-compress everything over the network. Direct Lake keeps the word "refresh," which makes people assume it's still doing heavy data movement. The sequence below shows what actually happens under the hood during **framing**.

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

**Why this matters in production:** Think of **framing** like updating a bookmark to the newest chapter rather than photocopying the entire book—it finishes in seconds because it only reads the Delta transaction log pointer. The subtle catch is the *cold-start* query right after framing: the very first user who opens a report pays a small latency blip while the needed columns page from OneLake into RAM, after which subsequent clicks fly.

---

## 3. Direct Lake Fallback Triggers (Exam Trap!)

One of the sneakiest performance bugs in Fabric happens when a Direct Lake model *looks* healthy on the surface, yet your dashboards suddenly feel slow and your SQL capacity spikes. That usually means the model quietly abandoned Direct Lake and switched to **DirectQuery** behind your back. The diagram below flags the three triggers that cause that silent downgrade.

```mermaid
flowchart TD
    DL["Direct Lake Model"] --> CHK{{"Check Fallback Triggers"}}
    CHK -->|"Points to a SQL View (not table)"| FB["Silently falls back to DirectQuery!<br/>(Performance drops)"]
    CHK -->|"Exceeds F-SKU row / file guardrail"| FB
    CHK -->|"RLS/OLS blocks OneLake read"| FB
    CHK -->|"Direct Lake on Delta Table + clean Star"| OK(["Stays in fast Direct Lake mode"])
```

**Catch:** By default (`Automatic`), Fabric prefers keeping the report running over telling you it fell back—so teams burn extra CUs for weeks without noticing. Confirm real behavior in **Performance Analyzer** or set **`DirectLakeBehavior = DirectLakeOnly`** in testing so any SQL View, file-count bloat, or mismatched OneLake security rule fails loudly instead of degrading silently.

---

## 4. Quick Notes from Core T13 (Modeling, Eviction & `sempy`)

- **Column Eviction & Guardrails:** Direct Lake loads only queried columns into RAM and evicts unused ones under memory pressure; exceeding F-SKU row/file limits triggers DirectQuery fallback.
- **Role-Playing Dimensions:** Keep one `DimDate` table linked to multiple fact dates using `USERELATIONSHIP(...)` in DAX instead of duplicating date tables.
- **Semantic Link (`sempy`) & BPA:** Run Best Practice Analyzer from Python notebooks to catch unused columns, bi-directional filters, and slow DAX anti-patterns automatically.

---

## 5. High-Yield DP-600 Exam Additions

- **XMLA Endpoint & Tabular Editor:** Read/Write XMLA lets **Tabular Editor** edit **Calculation Groups** (reusable DAX time-intelligence like YTD/YoY) and run BPA rules directly on live models.
- **Composite Models & Incremental Refresh:** Mix Import/DirectQuery tables when real-time + history coexist; **Incremental Refresh** partitions huge Import tables so only recent rows reload (`RangeStart`/`RangeEnd`).
