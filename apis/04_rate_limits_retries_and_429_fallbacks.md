# 04 — Rate Limits, Retries & 429 Fallbacks

Visual-first guide to keeping API pipelines and LLM apps alive under heavy traffic: token buckets, exponential backoff with jitter, circuit breakers, and multi-model fallback routing.

---

## 1. Token Bucket Rate Limiting & HTTP 429

Every shared API and LLM provider protects itself from traffic spikes by capping how many requests or tokens you can send per minute (**RPM / TPM**). If a batch pipeline or agent fires 200 calls in one second, the server won't crash — it pushes back with **`429 Too Many Requests`**. The diagram below shows the **token bucket** gate most providers use and the polite way your caller must react.

```mermaid
flowchart TD
    REQ["Incoming Requests<br/>(Users / ADF / Agents)"] --> BKT{{"Token Bucket Gate<br/>(Refills N tokens/sec)"}}
    BKT -->|"Token available"| PASS["Forward to API / LLM"]
    BKT -->|"Bucket empty"| LIM["Return 429 Too Many Requests<br/>Header: Retry-After: 4s"]
    LIM --> WAIT["Caller sleeps Retry-After<br/>(Never hammer in tight loop)"]
```

**Why this matters in production:** Think of the **token bucket** like an arcade jar that refills steadily every second — you can spend a short burst of saved tokens quickly, but once the jar hits empty, you're capped at the refill rate. For LLM APIs, **TPM (tokens per minute)** usually hits *before* RPM — one huge 50k-token RAG prompt can drain an entire bucket in a single call, so always inspect `Retry-After` and cap concurrency on batch ingestion loops.

---

## 2. Exponential Backoff + Jitter

When a downstream API hiccups for 5 seconds, retrying immediately every 100ms just kicks a service while it's down — and even fixed "wait 2 seconds" retries backfire when 50 workers all fail together and wake up in lockstep. Spreading retries out cleanly gives the server room to recover. The flow below doubles the wait each attempt while mixing in random **jitter**.

```mermaid
flowchart TD
    FAIL["429 / 503 Failure"] --> A1["Attempt 1: wait 1s + random(0–0.5s)"]
    A1 -->|"Still failing"| A2["Attempt 2: wait 2s + random(0–1s)"]
    A2 -->|"Still failing"| A3["Attempt 3: wait 4s + random(0–2s)"]
    A3 -->|"Still failing"| A4["Stop / Dead-Letter / Fallback"]
```

**Why this matters in production:** Without **random jitter**, 50 crashed workers retry on the *exact* same second — creating a **thundering herd** wave that knocks the recovering API right back offline over and over. Also remember to set a **hard max attempt cap** (typically 3–5) and a total deadline so a single broken record doesn't tie up an ADF pipeline or user chat thread for 10 minutes.

---

## 3. Circuit Breaker & AI Model Fallback Chain

When a frontier LLM provider suffers a regional outage or quota exhaustion, waiting 30 seconds for every request to time out freezes your entire app and piles up stuck threads. You want a way to notice the primary model is unhealthy, stop calling it briefly, and keep answering users with the next best option. The chain below combines a **circuit breaker** with tiered **model fallbacks**.

```mermaid
flowchart TD
    CALL["LLM API Call"] --> PRI["Primary: Frontier Model<br/>(GPT-4o / Gemini Pro)"]
    PRI -->|"429 / timeout"| CB{{"Circuit Breaker<br/>(Open after N failures)"}}
    CB -->|"Fail fast"| FB1["Fallback 1: Fast Mini / Flash<br/>(Lower cost, higher quota)"]
    FB1 -->|"Still down"| FB2["Fallback 2: Secondary Region<br/>or Local SLM (Ollama)"]
    FB2 -->|"All fail"| DEG["Graceful cached / queued reply"]
```

**Why this matters in production:** Think of the **circuit breaker** like the breaker box in your house — it **trips open** after `N` straight failures so traffic fails fast in milliseconds instead of waiting on dead sockets, then periodically lets one "test" call through to see if the primary recovered. The subtle AI catch: **fallback models differ in quality and JSON reliability**, so verify your prompt schemas and safety checks work on **Mini/Flash** *before* an outage forces traffic onto them.
