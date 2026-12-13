# 04 — Rate Limits, Retries & 429 Fallbacks

Visual-first guide to keeping API pipelines and LLM apps alive under heavy traffic: token buckets, exponential backoff with jitter, circuit breakers, and multi-model fallback routing.

---

## 1. Token Bucket Rate Limiting & HTTP 429

```mermaid
flowchart TD
    REQ["Incoming Requests<br/>(Users / ADF / Agents)"] --> BKT{{"Token Bucket Gate<br/>(Refills N tokens/sec)"}}
    BKT -->|"Token available"| PASS["Forward to API / LLM"]
    BKT -->|"Bucket empty"| LIM["Return 429 Too Many Requests<br/>Header: Retry-After: 4s"]
    LIM --> WAIT["Caller sleeps Retry-After<br/>(Never hammer in tight loop)"]
```

APIs and LLM providers enforce **RPM/TPM** (requests & tokens per minute) limits using algorithms like the **token bucket**, which permits short bursts while capping average throughput. Always honor the `Retry-After` response header on `429` errors instead of hammering the endpoint immediately.

---

## 2. Exponential Backoff + Jitter

```mermaid
flowchart TD
    FAIL["429 / 503 Failure"] --> A1["Attempt 1: wait 1s + random(0–0.5s)"]
    A1 -->|"Still failing"| A2["Attempt 2: wait 2s + random(0–1s)"]
    A2 -->|"Still failing"| A3["Attempt 3: wait 4s + random(0–2s)"]
    A3 -->|"Still failing"| A4["Stop / Dead-Letter / Fallback"]
```

If 50 workers fail together and retry at the exact same fixed interval, they cause a **thundering herd** outage right as the API recovers. Adding **random jitter** to exponential delays (`1s → 2s → 4s`) spreads retries smoothly over time and dramatically improves recovery rates.

---

## 3. Circuit Breaker & AI Model Fallback Chain

```mermaid
flowchart TD
    CALL["LLM API Call"] --> PRI["Primary: Frontier Model<br/>(GPT-4o / Gemini Pro)"]
    PRI -->|"429 / timeout"| CB{{"Circuit Breaker<br/>(Open after N failures)"}}
    CB -->|"Fail fast"| FB1["Fallback 1: Fast Mini / Flash<br/>(Lower cost, higher quota)"]
    FB1 -->|"Still down"| FB2["Fallback 2: Secondary Region<br/>or Local SLM (Ollama)"]
    FB2 -->|"All fail"| DEG["Graceful cached / queued reply"]
```

In production AI systems (directly flagged in Applied AI / FDE JDs), a **circuit breaker** stops waiting on a failing model and immediately cascades traffic to a cheaper, higher-quota fallback (**Mini/Flash** or a secondary region). That keeps your app responsive during provider spikes while preserving SLA uptime.
