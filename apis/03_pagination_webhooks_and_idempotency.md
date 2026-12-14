# 03 — Pagination, Webhooks & Idempotency

Visual-first guide to the 3 patterns every Data Engineer hits when ingesting REST APIs via ADF or Python: cursor vs offset pagination, webhook signature verification, and safe retries using idempotency keys.

---

## 1. Cursor vs Offset Pagination (Large API Extracts)

APIs won't hand you 10 million rows in a single response — they split results into pages (like 1,000 rows per call). If you ask for "page 5,000" using **offset pagination**, the database still has to count past millions of earlier rows on every call, *and* live inserts shift row positions mid-extract so you silently skip or duplicate records. The diagram below compares offset against **cursor (bookmark) pagination**.

```mermaid
flowchart TD
    SRC[/"API Table (10M rows)"/] --> P{{"Pagination Strategy"}}
    P -->|"Offset: ?limit=1000&offset=5000"| OFF["Simple but SLOW at scale<br/>(Skips/duplicates rows on live inserts)"]
    P -->|"Cursor: ?limit=1000&next=abc123"| CUR["Fast & Consistent (Default)<br/>(Tracks exact last key / bookmark)"]
    CUR --> LOOP["Loop until next_cursor == null<br/>Write each page to Bronze ADLS"]
```

**Why this matters in production:** Think of **offset** as counting "skip 5,000 people in a moving line," while a **cursor** is a sticky note pinned to the exact last ID you read — even if new rows squeeze in behind you, the bookmark never loses its place. The catch is that cursors are **forward-only** (users can't jump straight to "Page 42"), which is totally fine for ADF/Python ingestion jobs that save the final cursor as a watermark for tomorrow's incremental run.

---

## 2. Polling vs Webhooks (Push Events)

If you want to know the second a payment clears or a GitHub PR opens, asking the vendor API "anything new yet?" every 30 seconds (**polling**) burns rate-limit quota and returns "no" 99% of the time. **Webhooks** flip that around: the vendor calls *your* endpoint only when something actually happens. The sequence below shows the safe way to accept a pushed event without getting spoofed or timing out.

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

**Why this matters in production:** Two traps break webhook receivers in real life: forgetting the **HMAC signature check** (leaving a public URL where anyone can post fake "order paid" events) and doing heavy SQL/LLM work *before* replying `200 OK`. If your handler takes longer than a few seconds, the vendor assumes it failed and **retries the same webhook repeatedly** — so queue the raw payload immediately and process it asynchronously.

---

## 3. Idempotency Keys (Safe Retries)

A classic distributed-systems headache happens when a client sends a `POST` request (charge a card, trigger a Databricks job), the server *finishes* the work, and the Wi-Fi drops right before the `200 OK` comes back. From the client's view, it looks like a timeout — so a blind retry double-charges the customer or spawns duplicate pipeline runs. The flow below uses an **Idempotency Key** so retries stay completely harmless.

```mermaid
flowchart TD
    CLI["Client / ADF Retry<br/>Header: Idempotency-Key: uuid-99"] --> CHK{{"Key already in store?"}}
    CHK -->|"No (first attempt)"| EXEC["Run write / charge / job<br/>Save result under uuid-99"]
    EXEC --> OUT1["Return 200 OK + result"]
    CHK -->|"Yes (network retry)"| OUT2["Skip execution!<br/>Return saved result for uuid-99"]
```

**Why this matters in production:** Think of an **Idempotency Key** like writing a unique confirmation number on a paper check — if the same check gets handed to the teller twice, they recognize the number and hand back the receipt instead of withdrawing cash again. The subtle catch is **scope and TTL**: always store keys in an atomic store (Redis or a SQL `UNIQUE` constraint) with a clear expiration window (e.g., 24 hours) and **reject** reuse if the same key arrives with a *different* request body.
