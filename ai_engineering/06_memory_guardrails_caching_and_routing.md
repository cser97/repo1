# 06 — Memory, Guardrails, Semantic Caching & Routing

Visual-first guide to managing multi-turn conversation memory, layered safety guardrails, Redis semantic caching, and SLM-vs-LLM smart routing gateways.

---

## 1. Multi-Turn Memory (Sliding Window + Rolling Summary)

LLMs have **zero built-in memory** between API calls — every time a user replies, your app has to resend the conversation history so the model knows what "it" or "that table" refers to. If you resend all 50+ previous turns verbatim, token costs skyrocket, replies slow down, and old noise crowds out recent context. The pattern below keeps both exact recent wording and long-term facts inside a fixed token ceiling.

```mermaid
flowchart TD
    HIST["Long Chat History (50+ turns)"] --> WIN["Sliding Window<br/>(Keep last 4-6 raw messages verbatim)"]
    HIST --> SUM["Rolling Summary<br/>(Compress older turns into brief facts)"]
    WIN --> PRM["Assembled Prompt<br/>(Fixed token budget — no overflow!)"]
    SUM --> PRM
```

**Why this matters in production:** Think of it like taking meeting notes — you remember the last 2 minutes **word-for-word** (**sliding window**), while earlier decisions live as tight bullet points (**rolling summary**). The subtle catch is **summary drift**: if you repeatedly summarize a summary, tiny details like exact order IDs or dates slowly get rounded away, so save hard facts (IDs, user preferences, constraints) in structured JSON state rather than trusting prose summaries alone.

---

## 2. Defense-in-Depth Guardrails (Input → Tool → Output)

Because LLMs treat instructions and user text as one stream of tokens, a clever prompt injection can talk a model into ignoring its system prompt — so one polite sentence saying "be safe" is never real security. In production, you want hard code gates standing in front of, alongside, and behind the model so a single jailbreak can't cause a data leak or destructive action. The diagram below lays out those three independent checkpoints.

```mermaid
flowchart TD
    IN(["User Prompt"]) --> G1{{"Input Guardrail<br/>Prompt injection + PII masking"}}
    G1 -->|"Safe"| LLM[["LLM / Agent Runtime"]]
    LLM --> G2{{"Tool Guardrail<br/>SQL AST check + RBAC + HITL gate"}}
    G2 -->|"Verified"| G3{{"Output Guardrail<br/>Schema validation + PII redaction"}}
    G3 --> OUT(["Safe Response to User"])
```

**Why this matters in production:** Think of **defense-in-depth** like airport security — one locked door fails, so you layer checks so a mistake at layer 1 gets caught at layer 2. For real reliability, remember that **deterministic code beats LLM-based judges** for hard rules (regex/AST parsing, RBAC, human-in-the-loop approvals), while keeping an eye on latency since adding extra LLM safety classifiers at every hop can quietly add 400–800ms to every reply.

---

## 3. Semantic Caching & Smart Model Routing Gateway

Sending every incoming question to your biggest, most expensive frontier LLM is like hiring a brain surgeon to hand out bandages — slow, pricey, and quick to hit rate limits. Many users ask slightly reworded versions of the same FAQ, while other prompts are simple routing or classification tasks that tiny models handle just as well. The gateway flow below filters traffic through a **semantic cache** first and then routes misses to the cheapest model smart enough for the job.

```mermaid
flowchart TD
    Q(["Incoming User Query"]) --> CACHE{{"Redis Semantic Cache<br/>(Cosine sim >= 0.95?)"}}
    CACHE -->|"HIT ($0, < 20ms)"| RET(["Return Cached Answer"])
    CACHE -->|"MISS"| RTR{{"Smart Router (Complexity Classifier)"}}
    RTR -->|"Simple FAQ / classify"| SLM["Local / Small Model (SLM)<br/>(Fast, ~10x cheaper)"]
    RTR -->|"Complex multi-step / SQL"| FRT["Frontier LLM (GPT / Gemini)<br/>(With retry + circuit breaker failover)"]
```

**Why this matters in production:** Watch out for **false cache hits** — "What is my *2025* balance?" and "What is my *2026* balance?" have sky-high cosine similarity even though the answer is completely different, so keep thresholds tight (`>= 0.95`), scope cache keys by `tenant_id`/user, and never semantically cache personalized or real-time queries. On cache misses, the **Smart Router** lets you reserve frontier GPUs for genuinely hard reasoning instead of burning quota on yes/no sorting.

---

<details>
<summary><strong>Reference: Semantic Cache Distance Math & High-Availability Traps</strong></summary>

#### Semantic Cache Distance Threshold
- `Cosine Distance = 1.0 − Cosine Similarity`.
- **Standard FAQ hit**: `distance ≤ 0.06–0.08` (`similarity ≥ 0.92–0.94`) — delivers **~8ms** latency, **`$0`** inference cost, and **50%+** API savings on repetitive traffic.
- **High-precision / multi-plan guard**: tighten to **`distance ≤ 0.05`** (`similarity ≥ 0.95`) and **filter by `tenant_id` / plan metadata** so `"Plan A"` never returns `"Plan B"`.

#### Gateway Resilience
- Pair **complexity routing** (SLM for FAQ/classify → Frontier LLM for SQL/code/logic) with **circuit breakers**, exponential backoff on `429`, and automatic failover across regions/models.
- On Azure, enforce **APIM AI Gateway**, **Prompt Shields**, and **Content Safety** centrally instead of re-implementing rate limits per app.

</details>
