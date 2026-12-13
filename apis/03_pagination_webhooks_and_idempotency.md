# 03 — Pagination, Webhooks & Idempotency

Visual-first guide to the 3 patterns every Data Engineer hits when ingesting REST APIs via ADF or Python: cursor vs offset pagination, webhook signature verification, and safe retries using idempotency keys.

---

## 1. Cursor vs Offset Pagination (Large API Extracts)

```mermaid
flowchart TD
    SRC[/"API Table (10M rows)"/] --> P{{"Pagination Strategy"}}
    P -->|"Offset: ?limit=1000&offset=5000"| OFF["Simple but SLOW at scale<br/>(Skips/duplicates rows on live inserts)"]
    P -->|"Cursor: ?limit=1000&next=abc123"| CUR["Fast & Consistent (Default)<br/>(Tracks exact last key / bookmark)"]
    CUR --> LOOP["Loop until next_cursor == null<br/>Write each page to Bronze ADLS"]
```

**Offset pagination** degrades on large tables and silently skips or duplicates rows whenever new records arrive mid-extract. Always prefer **cursor (keyset) pagination** for ADF/Python ingestion pipelines, looping until `next_cursor` is null and persisting the latest bookmark for incremental runs.

---

## 2. Polling vs Webhooks (Push Events)

```mermaid
sequenceDiagram
    participant Ext as Vendor / Payment API
    participant WH as Your FastAPI / Function Endpoint
    participant Q as Service Bus / Event Hub
    Note over Ext,WH: Webhook (Push) — zero wasted polling calls
    Ext->>WH: POST /webhook + X-Signature (HMAC)
    WH->>WH: Verify HMAC using shared secret
    WH->>Q: Enqueue raw event immediately
    WH-->>Ext: 200 OK (< 2 sec, avoid timeout)
```

Use **webhooks** instead of polling every minute when an external app can push events—it cuts API quota burn and latency drastically. Always verify the **HMAC signature** header to block spoofed requests, drop the raw event onto a queue, and return `200 OK` fast before doing heavy downstream work.

---

## 3. Idempotency Keys (Safe Retries)

```mermaid
flowchart TD
    CLI["Client / ADF Retry<br/>Header: Idempotency-Key: uuid-99"] --> CHK{{"Key already in store?"}}
    CHK -->|"No (first attempt)"| EXEC["Run write / charge / job<br/>Save result under uuid-99"]
    EXEC --> OUT1["Return 200 OK + result"]
    CHK -->|"Yes (network retry)"| OUT2["Skip execution!<br/>Return saved result for uuid-99"]
```

Networks drop packets *after* a server finishes a `POST` request, causing blind retries to create duplicate orders or double-trigger pipelines. An **Idempotency Key** (unique UUID per logical action) lets the server detect retries, skip duplicate execution, and safely replay the original response.
