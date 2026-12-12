# 04 — Agents, ReAct, Multi-Agent Swarms & MCP

Visual-first guide to when to use deterministic code vs autonomous agents, the ReAct loop, Supervisor-Worker multi-agent systems, MCP, and safe SQL tool guardrails.

---

## 1. Deterministic Code vs Autonomous Agents

```mermaid
flowchart TD
    T(["Incoming Workflow"]) --> Q{{"Are the steps fixed & known?"}}
    Q -->|"Yes (ETL, invoice math, CRUD)"| DET["Deterministic Code / Pipeline<br/>(Cheaper, faster, 100% predictable)"]
    Q -->|"No (open-ended research, dynamic tools)"| AGT["Autonomous Agent<br/>(Loops dynamically with tool calls)"]
    AGT --> CAP["Always add max_steps + timeout + cost cap!"]
```

Never wrap an agent around a predictable ETL or API workflow—deterministic code is faster, cheaper, and never hallucinates a skipped step. Reserve **autonomous agents** strictly for open-ended reasoning where the exact sequence of tool calls depends on intermediate results, and always cap loops with **`max_steps`**.

---

## 2. ReAct Loop (`Thought → Action → Observation`)

```mermaid
flowchart TD
    U(["User: 'Check node 4 lag in SQL'"]) --> TH["1. Thought<br/>(Need live lag metric from DB)"]
    TH --> AC[["2. Action: call query_sql(node=4)"]]
    AC --> OB["3. Observation<br/>({node_id: 4, lag_seconds: 380})"]
    OB --> CHK{{"Enough info? (steps <= max_steps)"}}
    CHK -->|"No"| TH
    CHK -->|"Yes"| ANS(["Final Answer to User"])
```

In **ReAct** (Reason + Act), the LLM emits a structured tool call instead of guessing, waits for the real **Observation** returned by your Python runtime, and reasons over it until ready to answer. Always validate tool arguments with Pydantic before execution and return concise error strings back as observations so the agent can self-correct safely.

---

## 3. Supervisor-Worker Multi-Agent & Safe SQL/MCP Tools

```mermaid
flowchart TD
    SUP[["Supervisor Agent<br/>(Routes & synthesizes)"]]
    SUP --> W1["Retrieval Worker<br/>(RAG docs only)"]
    SUP --> W2["Tool / SQL Worker<br/>(AST read-only validator)"]
    SUP --> W3["Compliance Worker<br/>(Policy / HITL approval gate)"]
    W2 --> MCP{{"MCP Server (/mcp)<br/>Structured tools, NO raw DDL/DROP"}}
    MCP --> DB[("Read-Only Replica (LIMIT 100)")]
```

Splitting one overloaded agent into specialized **Supervisor → Worker** roles cuts prompt bloat, isolates permissions, and lets a Compliance/HITL gate block risky actions like refunds or deletes. For database access, expose governed **MCP** tools or validate generated SQL with an **AST parser** on a **read-only replica** with strict row limits (`LIMIT 100`).
