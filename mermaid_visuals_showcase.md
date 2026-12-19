# Mermaid Visuals Showcase

A single, beginner-friendly reference demonstrating all 9 Mermaid diagram types supported in this repo (`flowchart`, `sequenceDiagram`, `gitGraph`, `erDiagram`, `block-beta`, `stateDiagram-v2`, `mindmap`, `timeline`, and `quadrantChart`). Use this as a visual pattern picker when creating new study notes.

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
