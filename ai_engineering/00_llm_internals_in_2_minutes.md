# 00 — LLM Internals in 2 Minutes (Tokens, KV Cache & TTFT)

Visual-first intuition for *why* LLM APIs get slow, expensive, or forgetful — no math overload, just the four mechanics interviewers actually probe.

---

<details>
<summary><strong>1. Two-Phase Generation: Prefill vs. Decode</strong></summary>

Every LLM reply happens in two completely different compute phases, which explains why **input tokens are cheap** and **output tokens are slow and pricey**.

```mermaid
flowchart LR
    IN[/"Prompt (Input Tokens)"/] --> PF["Phase 1: Prefill<br/>(All input tokens in parallel)<br/>→ Sets TTFT!"]
    PF --> KV[("KV Cache (GPU VRAM)<br/>Saved attention keys/values")]
    KV --> DC["Phase 2: Decode Loop<br/>(1 output token at a time)<br/>→ Sets tokens/sec!"]
    DC --> OUT(["Streamed Reply (SSE)"])
```

**Prefill** reads your whole prompt in parallel at once, so a bloated 50k-token prompt directly spikes **TTFT (Time-To-First-Token)**. **Decode** then generates *one token per step* reading back the **KV Cache**, which is why long outputs cost more per token and feel slow unless you stream via SSE.

</details>

---

<details>
<summary><strong>2. How Sampling Controls Predictability (<code>Temperature</code> & <code>Top-P</code>)</strong></summary>

The model never "picks one certain word" — at every step it outputs a probability list over the whole vocabulary, and your config dials decide how boldly it rolls the dice.

```mermaid
flowchart TD
    LOG["Next-Token Probabilities<br/>(e.g., 'SELECT': 0.82, 'WITH': 0.14, 'RUN': 0.04)"] --> T{{"Temperature & Top-P"}}
    T -->|"temp = 0.0 (SQL, JSON, extraction)"| DET["Deterministic: picks top token"]
    T -->|"temp = 0.7–1.0 (brainstorming)"| CRE["Creative: samples wider tail"]
```

Use **`temperature = 0.0`** for SQL, JSON schemas, classification, and tool calls — higher temperature literally raises syntax-error rates. Raise it slightly only for writing, brainstorming, or varied phrasing, and don't crank *both* `temperature` and `top_p` at once unless you have a clear eval proving it helps.

</details>

---

<details>
<summary><strong>3. Standard Models vs. Reasoning Models (Hidden Thinking Tokens)</strong></summary>

Reasoning models pause to generate hidden "chain-of-thought" tokens before printing a single visible word — trading extra latency and token spend for much higher accuracy on tricky logic, math, and planning.

```mermaid
flowchart LR
    Q(["Hard Question"]) --> TH["Hidden Thinking Tokens<br/>(Billed as output tokens!)"]
    TH --> ANS(["Visible Final Answer"])
```

Never route simple classification, FAQ lookups, or formatting to a reasoning model — you pay **both** higher TTFT (users wait while it thinks silently) and hidden output-token charges. Reserve reasoning models strictly for ambiguous multi-step bugs, architecture trade-offs, or complex planning, and handle everything else with a fast standard model (`Flash` / small SLM).

</details>

---

<details>
<summary><strong>4. Quick Interview Cheat Table</strong></summary>

| Symptom | Root Internal Cause | Fix |
| :--- | :--- | :--- |
| **First word takes 4+ sec (high TTFT)** | Long prompt inflating **Prefill** (or hidden thinking) | Trim context, reorder stable prefix for **prompt caching**, use fast model |
| **Bill explodes on long chats** | Re-prefilling full history + high output-token rate | Fixed token slices + summary/window + cap `max_output_tokens` |
| **Output cuts off mid-JSON** | Hit `max_output_tokens` (no room reserved for answer) | Always reserve an explicit **answer slice** in your token budget |
| **Model forgets rule in middle of doc** | U-shaped attention (*lost in the middle*) | Put critical rules at the **start** and repeat key instruction at the **end** |

</details>
