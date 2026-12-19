# Mermaid Visuals Showcase

A single, beginner-friendly reference demonstrating **18 Mermaid diagram types** (`9` core types from our learning skill + `9` widely supported extras from `mermaid-js/mermaid`). Use this as a visual pattern picker when creating new study notes.

---

## 1. Flowchart (`flowchart LR` / `TD`) — Pipelines & Decisions

**Best for:** data pipelines, decision trees, and system workflows using meaningful shapes (pill, parallelogram, double box, diamond, cylinder).

```mermaid
flowchart LR
    T(["Daily Trigger"]) --> F[/"orders.csv"/]
    F --> P[["Copy Pipeline"]]
    P --> G{"Valid schema?"}
    G -->|"Yes"| DB[("Delta Lake")]
    G -->|"No"| DLQ[("Quarantine")]
```

Follow left to right: the trigger feeds a CSV file into the pipeline, which branches at the diamond depending on schema validation. Invalid rows go to Quarantine instead of corrupting the live table.

---

## 2. Sequence Diagram (`sequenceDiagram`) — Calls Over Time

**Best for:** API calls, OAuth 2.0 / OIDC login flows, webhooks, and token streaming over time.

```mermaid
sequenceDiagram
    participant App as FastAPI App
    participant IdP as Entra ID
    participant DB as Azure SQL
    App->>IdP: Request token (Managed Identity)
    IdP-->>App: Short-lived JWT
    App->>DB: Query with Bearer JWT
    DB-->>App: 200 OK (rows)
```

Read top to bottom: each arrow shows who speaks first and what comes back, keeping secrets out of the app by swapping identity for a short-lived token.

---

## 3. Git Graph (`gitGraph`) — Branches & Pull Requests

**Best for:** trunk-based development, feature branches, PR merges, and release tags.

```mermaid
gitGraph
    commit id: "base"
    branch feature/add-rag
    checkout feature/add-rag
    commit id: "chunking"
    commit id: "hybrid-rrf"
    checkout main
    merge feature/add-rag id: "PR #14" tag: "v1.0"
```

Work happens on a short-lived branch off `main`, then lands back on `main` via a single PR merge tagged for release.

---

## 4. Entity-Relationship Diagram (`erDiagram`) — Database Tables

**Best for:** OLTP schemas, Kimball star schemas, and foreign-key relationships.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    CUSTOMER {
        int customer_id PK
        string email
    }
    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
    }
    ORDER_ITEM {
        int item_id PK
        int order_id FK
        int qty
    }
```

One customer places zero or many orders (`||--o{`), while every order holds one or more line items (`||--|{`) linked by `PK`/`FK` keys.

---

## 5. Block Diagram (`block-beta`) — Layered Architecture

**Best for:** Medallion lakehouses (Bronze → Silver → Gold) and stacked platform layers.

```mermaid
block-beta
    columns 3
    b["Bronze (Raw)"] s["Silver (Clean)"] g["Gold (KPIs)"]
    space:3
    store["OneLake / ADLS Gen2 (Delta Parquet)"]:3
```

Three horizontal transformation layers sit directly on top of one shared cloud storage foundation spanning all three columns.

---

## 6. State Diagram (`stateDiagram-v2`) — Lifecycles

**Best for:** job run states, circuit breakers, deployment approvals, and retry loops.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running : Worker picks up
    Running --> Succeeded : Exit 0
    Running --> Failed : Error / Timeout
    Failed --> Queued : Retry (max 3)
    Succeeded --> [*]
```

Shows every valid status a pipeline run can enter and the exact transition rule that moves it forward or triggers a retry.

---

## 7. Mindmap (`mindmap`) — Topic Overview

**Best for:** bird's-eye roadmaps when starting a new subject before zooming into individual diagrams.

```mermaid
mindmap
  root((Data Platform))
    Ingest
      ADF
      Eventstreams
    Store
      OneLake
      Delta Lake
    Serve
      Direct Lake
      FastAPI
```

Use mindmaps sparingly for high-level taxonomy only — switch to `flowchart` whenever order, data flow, or decisions matter.

---

## 8. Timeline (`timeline`) — Ordered Phases

**Best for:** implementation roadmaps, migration stages, and request-lifecycle milestones.

```mermaid
timeline
    title RAG Delivery Milestones
    Week 1 : Ingest & chunk docs : PII masking
    Week 2 : Hybrid search (BM25 + Dense) : RRF + Rerank
    Week 3 : Grounded prompt & citations : Ragas CI gate
    Week 4 : FastAPI SSE deploy : Monitoring
```

Groups work into chronological stages so learners see *what gets built first* without cramming arrows onto a busy chart.

---

## 9. Quadrant Chart (`quadrantChart`) — Trade-Offs

**Best for:** comparing options across two axes (e.g., speed vs accuracy, cost vs effort).

```mermaid
quadrantChart
    title Retrieval Approach Trade-Offs
    x-axis Low Precision --> High Precision
    y-axis Slow Latency --> Fast Latency
    quadrant-1 Best Balance
    quadrant-2 Fast but Noisy
    quadrant-3 Avoid
    quadrant-4 Accurate but Slow
    "BM25 Only": [0.45, 0.85]
    "Dense Only": [0.60, 0.80]
    "Hybrid + Rerank": [0.85, 0.65]
    "Brute-Force LLM": [0.90, 0.15]
```

Plots four options on Precision vs. Latency so you can spot why `Hybrid + Rerank` lands in the top-right **Best Balance** quadrant.

---

## 10. Class Diagram (`classDiagram`) — OOP & Pydantic Models

**Best for:** Python classes, Pydantic schemas, inheritance, and service interfaces.

```mermaid
classDiagram
    class DocumentChunk {
        +str chunk_id
        +str text
        +list~float~ embedding
        +mask_pii() str
    }
    class VectorStore {
        +add(chunks)
        +search(query, k) list
    }
    VectorStore "1" --> "*" DocumentChunk : stores
```

Shows each class's attributes and methods plus multiplicity (`1` store holds `*` chunks), handy for documenting FastAPI or RAG codebases.

---

## 11. Gantt Chart (`gantt`) — Schedules & SLAs

**Best for:** nightly batch windows, pipeline dependency timing, and migration schedules.

```mermaid
gantt
    title Nightly Lakehouse SLA Window
    dateFormat HH:mm
    axisFormat %H:%M
    section Ingest
    ADF Copy (Raw -> Bronze)  :a1, 01:00, 30m
    section Transform
    Spark Silver Cleanse      :a2, after a1, 45m
    Gold KPI Aggregation      :a3, after a2, 20m
    section Serve
    Direct Lake Refresh       :a4, after a3, 10m
```

Maps start times and durations along a clock so you spot critical-path bottlenecks immediately (`after a1`).

---

## 12. Pie Chart (`pie`) — Proportions

**Best for:** quick proportional breakdowns like token spend, storage tiers, or query splits.

```mermaid
pie showData
    title Monthly AI Token Spend (%)
    "Frontier LLM Calls" : 55
    "Embedding Backfill" : 20
    "Re-Ranker & Graders" : 15
    "Eval CI Runs" : 10
```

Adds `showData` to print raw values next to each slice for instant cost or traffic comparisons.

---

## 13. XY Chart (`xychart-beta`) — Bar & Line Metrics

**Best for:** benchmark numbers like query latency, throughput, or recall across experiments.

```mermaid
xychart-beta
    title "RAG Recall@5 by Retrieval Strategy"
    x-axis ["BM25 Only", "Dense Only", "Hybrid RRF", "Hybrid + Rerank"]
    y-axis "Recall (%)" 0 --> 100
    bar [62, 74, 86, 93]
```

Compares quantitative results cleanly in Markdown without needing screenshots or Python plotting scripts.

---

## 14. User Journey (`journey`) — Experience & Friction

**Best for:** mapping user flows and spotting low-satisfaction pain points in products or developer workflows.

```mermaid
journey
    title Engineer Onboarding to ADF CI/CD
    section Setup
      Clone repo & branch: 5: Engineer
      Configure OIDC connection: 2: Engineer, Admin
    section Ship
      Open PR & pass ADF-CI: 4: Engineer
      Approve & deploy Prod: 5: Lead
```

Scores each step from `1` (painful) to `5` (smooth) so teams see exactly where automation helps most.

---

## 15. Requirement Diagram (`requirementDiagram`) — Traceability

**Best for:** tying compliance, SLA, or security rules directly to the tests and components that verify them.

```mermaid
requirementDiagram
    requirement pii_rule {
        id: SEC-1
        text: Mask PII before external LLM calls
        risk: high
        verifymethod: test
    }
    element pii_gate {
        type: middleware
    }
    pii_gate - satisfies -> pii_rule
```

Documents *why* a guardrail exists and links each policy directly to its enforcing component or test suite.

---

## 16. C4 Context Diagram (`C4Context`) — System Zoom Levels

**Best for:** high-level stakeholder architecture showing users, your system, and external dependencies.

```mermaid
C4Context
    title RAG Copilot System Context
    Person(user, "Analyst", "Asks questions over company docs")
    System(rag, "RAG API", "Hybrid search + grounded LLM replies")
    System_Ext(llm, "LLM Provider", "Generates cited answers")
    Rel(user, rag, "Queries", "HTTPS")
    Rel(rag, llm, "Prompts + chunks", "REST / SSE")
```

Keeps executive views clean by zooming out to actors, boundaries, and protocols rather than low-level classes.

---

## 17. Sankey Diagram (`sankey-beta`) — Flow Volumes

**Best for:** showing where rows, tokens, or dollars actually go across pipeline stages.

```mermaid
sankey-beta

Raw Data,Bronze,100
Bronze,Silver,85
Bronze,Quarantine,15
Silver,Gold,80
Silver,Dropped,5
```

Band thickness scales with volume, making data loss or bad-row quarantine spikes jump right off the page.

---

## 18. Architecture Diagram (`architecture-beta`) — Cloud Topology

**Best for:** compact cloud-component diagrams with built-in icons and boundary groups.

```mermaid
architecture-beta
    group cloud(cloud)[Azure]
    service adf(server)[ADF] in cloud
    service adls(database)[ADLS Gen2] in cloud
    service sql(database)[Azure SQL] in cloud
    adf:R --> L:adls
    adls:R --> L:sql
```

Connects named service icons inside cloud boundaries (`in cloud`) using explicit port sides (`:R`, `:L`, `:T`, `:B`).

---

*(Newer experimental types in `mermaid-js/mermaid` that may lag on some renderers: `packet-beta`, `kanban`, `treemap-beta`, `radar-beta`, `treeview`, `agentflow`, `ishikawa`, `eventmodeling`, and `zenuml`.)*
