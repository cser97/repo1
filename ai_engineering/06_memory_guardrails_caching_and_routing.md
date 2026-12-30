# 06 — Memory, Guardrails, Semantic Caching & Routing

Visual-first guide to managing multi-turn conversation memory, layered safety guardrails, Redis semantic caching, and SLM-vs-LLM smart routing gateways.

---

<details>
<summary><strong>1. Multi-Turn Memory (Sliding Window + Rolling Summary)</strong></summary>

LLMs have **zero built-in memory** between API calls — every time a user replies, your app has to resend the conversation history so the model knows what "it" or "that table" refers to. If you resend all 50+ previous turns verbatim, token costs skyrocket, replies slow down, and old noise crowds out recent context. The pattern below keeps both exact recent wording and long-term facts inside a fixed token ceiling.

```mermaid
flowchart TD
    HIST["Long Chat History (50+ turns)"] --> WIN["Sliding Window<br/>(Keep last 4-6 raw messages verbatim)"]
    HIST --> SUM["Rolling Summary<br/>(Compress older turns into brief facts)"]
    WIN --> PRM["Assembled Prompt<br/>(Fixed token budget — no overflow!)"]
    SUM --> PRM
```

**Why this matters in production:** Think of it like taking meeting notes — you remember the last 2 minutes **word-for-word** (**sliding window**), while earlier decisions live as tight bullet points (**rolling summary**). The subtle catch is **summary drift**: if you repeatedly summarize a summary, tiny details like exact order IDs or dates slowly get rounded away, so save hard facts (IDs, user preferences, constraints) in structured JSON state rather than trusting prose summaries alone.

<blockquote>

<details>
<summary><strong>Syntax: Sliding Window Conversation Memory</strong></summary>

Appending every chat turn forever blows past model context limits and drives up input token costs on every request. `trim_history` separates out all `system` messages so core instructions are never dropped, then keeps only the most recent `max_turns * 2` user/assistant messages. Watch out that hard trimming loses older facts—pair it with summarization or external memory when long-horizon recall matters.

```python
def trim_history(messages: list[dict], max_turns: int = 6) -> list[dict]:
    system = [m for m in messages if m["role"] == "system"]
    rest = [m for m in messages if m["role"] != "system"]
    return system + rest[-(max_turns * 2) :]
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>2. Defense-in-Depth Guardrails (Input → Tool → Output)</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax: Read-Only SQL AST Guardrail (<code>sqlglot</code>)</strong></summary>

Blocklist regex checks on LLM-generated SQL are easily bypassed with comments, casing tricks, or stacked statements. `validate_readonly_sql` parses the query into an AST via `sqlglot`, enforces a single statement, walks every node to block mutating operations in `FORBIDDEN`, and confirms the root is strictly a `SELECT` or `UNION`. `cap_limit` then parses the SQL and appends a default `LIMIT` when missing so accidental full-table scans cannot overwhelm your database.

```python
import sqlglot
from sqlglot import exp

FORBIDDEN = (exp.Drop, exp.Delete, exp.TruncateTable, exp.Alter, exp.Update, exp.Insert, exp.Create)

def validate_readonly_sql(query: str, dialect: str = "duckdb") -> tuple[bool, str]:
    stmts = sqlglot.parse(query.strip().rstrip(";"), read=dialect)
    if len(stmts) != 1 or stmts[0] is None:
        return False, "Only a single SQL statement is allowed."
    tree = stmts[0]
    for node in tree.walk():
        if isinstance(node, FORBIDDEN):
            return False, f"Forbidden node: {node.__class__.__name__}"
    if not isinstance(tree, (exp.Select, exp.Union)):
        return False, f"Only SELECT queries allowed (got {tree.__class__.__name__})."
    return True, tree.sql(dialect=dialect)

def cap_limit(query: str, max_limit: int = 100, dialect: str = "duckdb") -> str:
    expr = sqlglot.parse_one(query, read=dialect)
    limit = expr.args.get("limit")
    if limit is None:
        return expr.limit(max_limit).sql(dialect=dialect)
    return expr.sql(dialect=dialect)
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Semantic Caching & Smart Model Routing Gateway</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax: Semantic Cache (Vector Similarity Threshold)</strong></summary>

Exact string caching misses slightly rephrased repeat questions, wasting LLM latency and spend. `lookup_semantic_cache` compares the incoming `query_vec` against cached entry vectors using cosine similarity and returns the best match when `best_score >= threshold` (here `0.88`). Tune the threshold carefully—too low serves stale or wrong answers, while too high yields almost no cache hits.

```python
import numpy as np

def lookup_semantic_cache(query_vec: np.ndarray, entries: list[dict], threshold: float = 0.88):
    best_score, best_resp = 0.0, None
    for item in entries:
        v = item["vec"]
        score = float(np.dot(query_vec, v) / (np.linalg.norm(query_vec) * np.linalg.norm(v) + 1e-9))
        if score > best_score:
            best_score, best_resp = score, item["response"]
    return (best_score >= threshold), best_resp, round(best_score, 4)
```

</details>

<details>
<summary><strong>Syntax: Exponential Backoff + Jitter for <code>429</code> Rate Limits</strong></summary>

Burst traffic against LLM APIs frequently triggers HTTP `429` rate-limit errors, and retrying immediately in a tight loop only amplifies throttling. `call_with_backoff` wraps the API call in a bounded retry loop that sleeps `base_delay * 2**attempt` plus small random jitter so concurrent callers spread out their retries. Note that non-`429` errors fail fast immediately, and the final `429` re-raises instead of silently returning `None`.

```python
import random
import time

def call_with_backoff(fn, max_retries: int = 4, base_delay: float = 0.5):
    for attempt in range(max_retries):
        try:
            return fn()
        except Exception as e:
            if "429" not in str(e) or attempt == max_retries - 1:
                raise
            delay = base_delay * (2 ** attempt) + random.uniform(0, 0.25)
            time.sleep(delay)
```

</details>

<details>
<summary><strong>Syntax: Cost-Tier Model Router</strong></summary>

Sending every short lookup to a frontier reasoning model adds unnecessary latency and multiplies API bills. `pick_model` inspects whether `needs_tools` is set or the query exceeds 35 words, routing complex requests to `gemini-2.5-pro` while defaulting everything else to the faster, cheaper `gemini-2.5-flash`. Start with simple deterministic rules like this before layering on learned classifiers.

```python
def pick_model(query: str, needs_tools: bool = False) -> str:
    if needs_tools or len(query.split()) > 35:
        return "gemini-2.5-pro"                    # frontier reasoning
    return "gemini-2.5-flash"                      # fast, cheap default
```

</details>

</blockquote>

</details>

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
