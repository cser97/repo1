# 01 — Rules, Skills, MCP & Subagents (How Real Coding Agents Work)

> **Where we are (Step 1 of 2):** Before connecting agents to Databricks or Azure SQL, learn the **exact 4 parts** inside every modern agent (**GitHub Copilot, Antigravity, Claude Code, Cursor**) — explained with plain analogies, zero RAG math.

---

## 1. The Big Picture (All 4 Parts Together)

Every AI coding agent is just an LLM brain plugged into instructions, reusable playbooks, and real tools so it can **do** work instead of just chatting.

```mermaid
flowchart LR
    U(["You ask a task"]) --> A["AI Agent (LLM Brain)"]
    R["1. Rules (Always ON)<br/>AGENTS.md / copilot-instructions.md"] -.-> A
    S["2. Skills (On-demand)<br/>SKILL.md playbooks"] -.-> A
    A <-->|"Calls"| T["3. Tools & MCP<br/>(Terminal, Files, SQL, GitHub)"]
    A --> OUT(["Verified Result"])
```

**Simple analogy:** Think of a new engineer joining your team — **Rules** are the employee handbook, **Skills** are step-by-step runbooks for specific jobs, and **Tools/MCP** are the laptop, terminal, and database logins they use to get the job done.

---

## 2. Rules vs. Skills (Why Both Exist)

Dumping every instruction for every task into one giant prompt wastes tokens and confuses the model. Agents split instructions into **always-on** Rules and **on-demand** Skills.

```mermaid
flowchart TD
    P(["Your Chat Message"]) --> R["Rules (Always loaded)<br/>Short style, safety & folder boundaries"]
    P --> M{{"Matches a Skill's<br/>description?"}}
    M -->|"Yes"| S["Load that SKILL.md only<br/>(Step-by-step workflow)"]
    M -->|"No"| GO["Skip Skills (saves tokens!)"]
```

**Simple rule:** Put *universal* habits in **Rules** (keep under ~1 page — e.g., *"never commit secrets"*, *"keep replies short"*). Put *rare, detailed* procedures in **Skills** (`SKILL.md` — e.g., *"how to create a migration"*, *"how to write study notes"*) so they load only when needed.

---

## 3. MCP (Model Context Protocol = USB-C for AI)

Without a standard, every AI app (Copilot, Antigravity, Claude Code) needs custom glue code to talk to every external service (SQL, Databricks, GitHub, Slack).

```mermaid
flowchart LR
    C1["GitHub Copilot"] --> MCP{{"MCP Standard<br/>(1 shared plug)"}}
    C2["Antigravity / Claude Code"] --> MCP
    MCP --> D1[("Azure SQL")]
    MCP --> D2[("Databricks")]
    MCP --> D3["GitHub / APIs"]
```

**Simple analogy:** **MCP is USB-C for AI agents.** You plug an **MCP Server** (which exposes read/write tools with clean schemas) into *any* MCP-capable agent — build the connector once, use it everywhere.

---

## 4. Subagents (Focused Helpers vs. 1 Overloaded Chat)

One single chat trying to search 200 files, run tests, check a browser, and summarize results quickly fills its memory and loses track of details.

```mermaid
flowchart TD
    MAIN["Main Agent (Coordinator)<br/>Keeps clean big picture"] --> SA1["Helper 1: Search / Read<br/>(Scans repo, returns summary)"]
    MAIN --> SA2["Helper 2: Run / Test<br/>(Executes commands, checks errors)"]
    MAIN --> SA3["Helper 3: Browser / UI<br/>(Clicks web pages, verifies UI)"]
    SA1 --> MAIN
    SA2 --> MAIN
    SA3 --> MAIN
```

**Why it helps:** Each **subagent** gets its own clean context window (and restricted permissions, e.g., read-only for search), does the messy work, and hands back **only the short final answer** to your main agent.

---

## 5. Quick Decision Table (Which One Do I Build?)

| You want to… | Use | Example |
| :--- | :--- | :--- |
| Enforce coding style, tone, or safety **every chat** | **Rules** | `AGENTS.md`, `.github/copilot-instructions.md` |
| Save a **repeatable multi-step workflow** | **Skill (`SKILL.md`)** | *"How to scaffold a FastAPI route"* or *"Generate SVG diagram"* |
| Let the AI **read/query an external system** | **MCP Server** | Azure SQL, Databricks Unity Catalog, GitHub, Jira, Power BI |
| Run a **noisy or parallel task** without cluttering chat | **Subagent** | Codebase search, browser checks, isolated test runner |

> **Why it's an "agent" (not a chatbot):** It runs a **Think → Call Tool → Read Output/Error → Fix → Repeat** loop (always with a step limit and permission check!) instead of answering once and stopping.
