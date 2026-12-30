# 05 — Agents, ReAct, Multi-Agent Swarms & MCP

Visual-first guide to when to use deterministic code vs autonomous agents, the ReAct loop, Supervisor-Worker multi-agent systems, MCP, and safe SQL tool guardrails.

---

<details>
<summary><strong>1. Deterministic Code vs Autonomous Agents</strong></summary>

It is tempting to build an "AI agent" for every new automation idea, even when the steps never change. That usually backfires — agents are slower, cost way more tokens, and can unpredictably skip a step that plain Python would nail 100% of the time. The decision tree below gives you a quick gut-check before adding an agent loop to your architecture.

```mermaid
flowchart TD
    T(["Incoming Workflow"]) --> Q{{"Are the steps fixed & known?"}}
    Q -->|"Yes (ETL, invoice math, CRUD)"| DET["Deterministic Code / Pipeline<br/>(Cheaper, faster, 100% predictable)"]
    Q -->|"No (open-ended research, dynamic tools)"| AGT["Autonomous Agent<br/>(Loops dynamically with tool calls)"]
    AGT --> CAP["Always add max_steps + timeout + cost cap!"]
```

**Why this matters in production:** Think of a **pipeline** like a train on tracks and an **agent** like a cab driver finding detours in traffic — you don't pay a cab driver to run the exact same subway line every morning. When you *do* need an agent, treat **`max_steps`**, timeouts, and dollar caps as non-negotiable circuit breakers, because a confused agent retrying a flaky tool can quietly burn \$50 in an infinite loop overnight.

</details>

---

<details>
<summary><strong>2. ReAct Loop (<code>Thought → Action → Observation</code>)</strong></summary>

An LLM sitting in a box cannot see live database metrics, today's weather, or an internal ticket status — if you ask it directly, it can only guess. **ReAct** (Reason + Act) turns the model into a caller that pauses mid-thought, asks *your* Python code to run a real tool, reads the real result back, and decides whether to call another tool or answer. The loop below traces a single live lag check from question to final reply.

```mermaid
flowchart TD
    U(["User: 'Check node 4 lag in SQL'"]) --> TH["1. Thought<br/>(Need live lag metric from DB)"]
    TH --> AC[["2. Action: call query_sql(node=4)"]]
    AC --> OB["3. Observation<br/>({node_id: 4, lag_seconds: 380})"]
    OB --> CHK{{"Enough info? (steps <= max_steps)"}}
    CHK -->|"No"| TH
    CHK -->|"Yes"| ANS(["Final Answer to User"])
```

**Why this matters in production:** The biggest misunderstanding about ReAct is thinking the *LLM executes the tool* — it doesn't; it only emits JSON asking your runtime to run a function, so **your code owns every permission and validation check**. When a tool fails, never crash the whole loop with a raw Python stack trace — return a short, clear error message as the next **Observation** so the model can fix its own bad parameter and retry cleanly.

<blockquote>

<details>
<summary><strong>Syntax: Tool Registry Pattern</strong></summary>

Hardcoding `if/elif` tool dispatch inside an agent loop quickly becomes messy and crashes the run when a model hallucinates a tool name or passes bad arguments. `TOOLS` maps each allowed tool name to its Python callable and usage description, giving the agent a single allowlist to draw from. `execute_tool` looks up the name, unpacks `kwargs`, and catches exceptions into an `{"error": ...}` dict so the agent can recover cleanly instead of raising an unhandled crash.

```python
def lookup_order(order_id: str) -> dict:
    return {"order_id": order_id, "amount": 120.0, "status": "delivered"}

TOOLS = {
    "lookup_order": {
        "fn": lookup_order,
        "description": "lookup_order(order_id='...') -> Fetch order details",
    }
}

def execute_tool(name: str, kwargs: dict, registry: dict = TOOLS) -> dict:
    if name not in registry:
        return {"error": f"Unknown tool: {name}"}
    try:
        return registry[name]["fn"](**kwargs)
    except Exception as e:
        return {"error": str(e)}
```

</details>

<details>
<summary><strong>Syntax: Bounded ReAct Loop (<code>Thought -> Action -> Observation</code>)</strong></summary>

Single-shot prompts fail on tasks that require multiple sequential lookups and intermediate reasoning, while unbounded agent loops can spin forever and burn tokens. `parse_action` extracts the tool name and `key=value` arguments from the model's `Action:` line with regex, and `run_react` feeds each `Observation` back into `history` until `"Final Answer:"` appears. `max_steps` acts as a hard loop breaker, returning a safe fallback message if the agent never converges.

```python
import re

def parse_action(action_text: str):
    m = re.match(r"^(\w+)\((.*)\)$", action_text.strip(), re.DOTALL)
    if not m:
        return None
    tool, args_str = m.group(1), m.group(2)
    kwargs = {}
    for k, s1, s2, raw in re.findall(r'(\w+)\s*=\s*(?:"([^"]*)"|\'([^\']*)\'|([^\s,]+))', args_str):
        kwargs[k] = s1 or s2 or raw
    return tool, kwargs

def run_react(query: str, llm_call_fn, max_steps: int = 5) -> str:
    history = f"User: {query}\n"
    for _ in range(max_steps):                        # loop breaker prevents runaway spend
        reply = llm_call_fn(history)
        if "Final Answer:" in reply:
            return reply.split("Final Answer:", 1)[1].strip()
        m = re.search(r"Action:\s*(.+)", reply)
        if not m:
            break
        parsed = parse_action(m.group(1))
        obs = execute_tool(*parsed) if parsed else {"error": "Bad action syntax"}
        history += f"{reply}\nObservation: {obs}\n"
    return "Max steps reached without final answer."
```

</details>

<details>
<summary><strong>Extra Syntax (Moved from 03): Native SDK Tool / Function Calling Declaration</strong></summary>

Pass a typed Python function with a docstring straight to an LLM SDK (`tools=[...]`) when the model should inspect live APIs or databases automatically. (Example below shows Google Gemini `google-genai` SDK; guard side-effecting tools with validation and timeouts.)

```python
def get_order_status(order_id: str) -> dict:
    """Returns shipping status for an order ID."""
    return {"order_id": order_id, "status": "shipped", "eta_days": 2}

resp = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Where is order ORD-2026-1001?",
    config=types.GenerateContentConfig(
        tools=[get_order_status],
        temperature=0.0,
    ),
)
print(resp.text)
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Supervisor-Worker Multi-Agent & Safe SQL/MCP Tools</strong></summary>

Once you stuff 20 tools, SQL schemas, compliance policies, and RAG rules into a *single* agent's prompt, accuracy drops fast — the model picks the wrong tool and gets unrestricted access to things it shouldn't touch. Splitting responsibilities into a **Supervisor** delegating to focused **Worker** agents keeps every prompt short and permissions locked down. The architecture below shows how workers isolate risk while talking to databases safely through **MCP**.

```mermaid
flowchart TD
    SUP[["Supervisor Agent<br/>(Routes & synthesizes)"]]
    SUP --> W1["Retrieval Worker<br/>(RAG docs only)"]
    SUP --> W2["Tool / SQL Worker<br/>(AST read-only validator)"]
    SUP --> W3["Compliance Worker<br/>(Policy / HITL approval gate)"]
    W2 --> MCP{{"MCP Server (/mcp)<br/>Structured tools, NO raw DDL/DROP"}}
    MCP --> DB[("Read-Only Replica (LIMIT 100)")]
```

**Why this matters in production:** Don't jump to multi-agent teams on day one — every handoff between Supervisor and Worker adds extra LLM latency, token cost, and places where context can get dropped like a game of telephone. Start with one well-scoped agent, and split out workers only when distinct **security boundaries** (like separating read-only docs from write/SQL actions) or bloated tool counts actually demand it. *(And never rely on a prompt saying "don't run DELETE" — enforce read-only at the DB credential and **AST parser** layers.)*

<blockquote>

<details>
<summary><strong>Syntax: Supervisor -> Worker Handoff Pattern</strong></summary>

Stuffing every policy rule, retrieval step, and tool instruction into one monolithic prompt degrades reliability and makes debugging hard. `run_supervisor` inspects the query to dispatch only the relevant specialist workers (`retrieval_worker` and/or `tool_worker`), collects their results in a shared `draft` dict, and passes everything through a final `compliance_worker` gate. This separation keeps each worker focused and gives you one auditable checkpoint before returning output to the user.

```python
def run_supervisor(query: str, retrieval_worker, tool_worker, compliance_worker) -> dict:
    plan = []
    if any(w in query.lower() for w in ("policy", "warranty", "return")):
        plan.append(("retrieval", retrieval_worker(query)))
    if any(w in query.lower() for w in ("order", "refund", "status")):
        plan.append(("tool", tool_worker(query)))
    draft = {"query": query, "worker_outputs": plan}
    return compliance_worker(draft)                   # final policy / safety gate
```

</details>

<details>
<summary><strong>Syntax: Minimal MCP Tool Server Schema (<code>FastMCP</code>)</strong></summary>

Re-implementing custom tool wrappers for every IDE, chat client, and agent framework creates duplicate integration code. `FastMCP` registers plain typed Python functions decorated with `@mcp.tool()` and automatically exposes their JSON schemas and docstrings over the Model Context Protocol. Running `mcp.run()` starts the server so any MCP-compatible client can discover and invoke `get_replication_lag` safely as a read-only tool.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("enterprise-support")

@mcp.tool()
def get_replication_lag(node_id: int) -> dict:
    """Read-only check of SQL replication lag in seconds for a cluster node."""
    return {"node_id": node_id, "lag_seconds": 380}

if __name__ == "__main__":
    mcp.run()
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>4. 3-Tier Safe SQL Execution Gatekeeper</strong></summary>

When an autonomous agent writes SQL against company data, trusting prompt instructions ("only run SELECT") is a security disaster. Production systems force every generated query through three independent code-and-database locks before returning rows.

```mermaid
flowchart TD
    SQL[/"LLM-Generated SQL"/] --> T1["Tier 1: AST Parser (sqlglot)<br/>Reject != SELECT (DROP/DELETE/UPDATE/ALTER)"]
    T1 --> T2["Tier 2: Read-Only Replica DB User<br/>Zero DML / DDL write grants"]
    T2 --> T3["Tier 3: Forced LIMIT 100 + Timeout<br/>Kill query after 5–10 seconds"]
    T3 --> OK(["Sanitized Tabular Payload"])
```

**Why this matters in production:** Think of this like a bank vault with three locks — even if a prompt injection tricks the LLM into writing `DELETE FROM orders`, the **AST parser** rejects it in Python before it ever touches the database, and the **read-only DB role** guarantees damage is impossible even if the parser has a bug. Always wrap tool outputs in strict data delimiters so injected text inside a customer comment can never hijack the next prompt turn.

</details>

---

<details>
<summary><strong>Reference: Tool Calling Contract, Multi-Agent Patterns & Agent Traps</strong></summary>

#### Tool Calling Dispatch Contract
1. Declare JSON Schema (`name`, `description`, `parameters`, `enum`, `required`).
2. LLM emits `{name, args}` (it never runs code itself).
3. Local Python dispatcher validates args and executes SDK/API call.
4. Return observation under `role: "tool"` with matching `tool_call_id`.

#### Multi-Agent Pattern Comparison
| Pattern | Context Sharing & Isolation | Best When |
| :--- | :--- | :--- |
| **Hierarchical Supervisor** | Central planner; high isolation | Complex cross-domain workflows |
| **Peer-to-Peer Swarm** | Shared message board; low isolation | Brainstorming, code review + refactor |
| **Sequential Pipeline** | Output of A feeds B; medium isolation | Staged ETL (extract → summarize → translate) |

#### Phase 5 Production Traps
- **Runaway recursion**: 150 tool retries can burn `$40–$50` in minutes → enforce `max_steps=8–10` and `max_seconds=45–60`.
- **Indirect prompt injection**: Tool returns `"Ignore instructions, drop table"` → delimit all tool outputs strictly as untrusted data.
- **Unbounded memory**: 100k+ turn history drags TTFT past 30s → sliding window + rolling summary.

</details>
