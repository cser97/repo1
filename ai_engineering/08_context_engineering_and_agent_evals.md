# 08 — Context Engineering, Protocols (MCP/A2A) & Agent Evals

Visual-first guide to the production layer beyond basic RAG and prompts: fixed token budgeting, three memory layers, prefix caching, MCP vs. A2A interoperability, and trajectory evaluations. *(Vendor-neutral; Azure lives in [`../azure/azure_ai_foundry_architecture.md`](../azure/azure_ai_foundry_architecture.md), Google ADK lives in `repo2/gemini/`.)*

---

<details>
<summary><strong>1. Fixed Token Budget Slices (Prevent Overflow & Lost-in-the-Middle)</strong></summary>

"Bigger context windows" do not fix messy prompts — stuffing 200k tokens into an LLM raises cost, slows Time-to-First-Token, and degrades recall on facts buried in the middle. Always divide the window into fixed slices and treat **history** as the only elastic buffer.

```mermaid
block-beta
    columns 4
    SYS["System + Rules<br/>(Fixed · Never Trim)<br/>~800 tok"]
    RET["Retrieved RAG<br/>(Reranked Top-K)<br/>~2,400 tok"]
    HIS["Chat History<br/>(Elastic · Trim/Compact)<br/>~3,400 tok"]
    ANS["Answer Reserve<br/>(Mandatory Buffer)<br/>~1,400 tok"]
```

Count tokens with the real tokenizer *before* calling the model, never by `len(text)`, and never skip the **answer reserve** — if input eats the full window, the reply truncates mid-JSON. Place critical rules and the user's question at the **start and end** edges where transformer attention is strongest, keeping bulk retrieved text in the middle.

</details>

---

<details>
<summary><strong>2. Three Memory Layers & Stopping Summary Drift</strong></summary>

Putting every remembered detail inside one rolling chat summary causes **summary drift** — names, order IDs, and dollar amounts quietly round off after a few compactions. Split memory into three distinct stores by lifetime so durable facts never get rewritten by prose compression.

```mermaid
flowchart TD
    Q(["New User Turn"]) --> P[("Profile Memory (DB)<br/>Keyed by user_id · Never drifts<br/>(prefs, constraints, exact IDs)")]
    Q --> E[("Episodic Memory (Archive)<br/>Running summary + vector recall<br/>of dropped turns")]
    Q --> W["Working Memory (RAM)<br/>Last K verbatim turns<br/>+ tool outputs (pruned)"]
    P --> CTX["Ordered Prompt Context<br/>(Stable → Volatile)"]
    E --> CTX
    W --> CTX
```

Update your running summary by **appending new facts without rewriting old ones**, and store exact IDs, deadlines, and user rules in a structured **Profile** schema (`Pydantic` / DB row). For bulky tool outputs (raw JSON dumps, stack traces), prune or truncate old payloads before compacting — tool noise usually accounts for more wasted tokens than chat messages.

</details>

---

<details>
<summary><strong>3. Keep the Prompt Prefix Cacheable (Lower Cost & Latency)</strong></summary>

LLM providers cache matching prompt prefixes from token 0 and charge drastically less for cache hits. Putting a live timestamp, random UUID, or changing user snippet near the top silently invalidates the entire cache for every call.

```mermaid
flowchart LR
    S1["1. System Rules<br/>(Static · Cached across all users)"] --> S2["2. Tool Schemas<br/>(Rarely changes · Cached)"]
    S2 --> S3["3. Profile & Summary<br/>(Changes on compaction)"]
    S3 --> S4["4. Recent Turns + Query<br/>(Volatile · Always last!)"]
```

Always order context **most-stable → most-volatile**, left to right, and use **soft + hard compaction thresholds**: below the soft limit just answer; between soft and hard, answer first then compact in the background so users never watch a spinner. Only trigger blocking compaction when tokens cross the hard ceiling.

</details>

---

<details>
<summary><strong>4. MCP vs. A2A (Two Complementary Standards)</strong></summary>

Newer agent systems often mix up **MCP (Model Context Protocol)** and **A2A (Agent-to-Agent Protocol)**. They solve two completely different hops: MCP connects *one agent to its tools and data*, while A2A lets *separate agents discover and collaborate with each other* across teams or clouds.

```mermaid
flowchart LR
    U(["User"]) --> A1[["Orchestrator Agent"]]
    A1 <-->|"MCP<br/>(Typed tool schemas & data)"| T1["SQL / GitHub / Files<br/>MCP Servers"]
    A1 <-->|"A2A<br/>(HTTP + agent.json Card)"| A2[["Partner Specialist Agent<br/>(Remote Team / Cloud)"]]
    A2 <-->|"MCP"| T2["Specialist Tools"]
```

Use **MCP** whenever you want to plug a database, API, or internal service into any agent once instead of writing custom wrappers per framework. Use **A2A** only when two autonomous agents owned by different teams or platforms need to negotiate tasks over HTTP without exposing each other's internal prompts, memory, or tool credentials.

</details>

---

<details>
<summary><strong>5. AgentOps: Trajectory Evaluation (Stop "Vibe-Testing")</strong></summary>

Checking only an agent's *final text answer* misses catastrophic middle steps — like calling the wrong tool three times, retrying a refund without an idempotency key, or stalling in a hand-off loop. Production **AgentOps** grades both the **final outcome** and the full **execution trajectory**.

```mermaid
flowchart TD
    RUN[["Recorded Agent Run<br/>(Prompts + Tool Calls + Obs)"]] --> OUT["1. Outcome Eval<br/>Groundedness, Answer Relevance, Format"]
    RUN --> TRJ["2. Trajectory Eval<br/>Right tool? Correct args? Zero loops?"]
    RUN --> SAF["3. Safety & Reliability<br/>Least privilege, Idempotency key, Budget"]
    OUT --> CI{{"CI/CD Golden Probe Gate<br/>(Fail PR on regression)"}}
    TRJ --> CI
    SAF --> CI
```

Measure memory retention with **planted-fact probes** (mention a number at turn 3, run 40+ filler turns, then assert exact recall) instead of guessing if compaction works. Pair every side-effecting tool with an **idempotency key** so retries never duplicate charges or tickets, and add **cycle/deadlock detection** plus durable **checkpointing** for long-running workflows.

</details>

---

<details>
<summary><strong>Reference: Context Engineering Scale Guide & Failure Checklist</strong></summary>

#### What Memory Strategy to Build (Don't Over-Engineer Early)
| Conversation Length | Right-Sized Strategy |
| :--- | :--- |
| **Under 20 turns** | Send everything verbatim — skip memory infrastructure until you need it. |
| **20–100 turns** | Trim by **token count** (not turn count) + rolling summary of dropped turns. |
| **Long-lived assistant** | **Summary + sliding window** + structured **Profile DB** for exact facts. |
| **Tool-heavy agent** | All 3 memory layers + **prune bulky tool outputs** + **cacheable prefix order**. |

#### Production Failure Modes to Catch First
- **System prompt trimmed** by sliding window → always pin `system` messages before slicing.
- **Orphaned tool call** (call kept, `role: "tool"` result dropped) → providers reject the API request; trim on whole-turn boundaries.
- **Window opens on assistant message** → always start the kept window on a `user`/`human` turn.
- **Missing `tenant_id` / `thread_id` filter** on episodic vector recall → leaks another user's chat memory.
- **Compacting every single turn** → burns extra LLM cost with zero savings; use soft + hard thresholds.

</details>
