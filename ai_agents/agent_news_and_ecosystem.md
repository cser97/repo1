# Real-World AI Agent Ecosystem & News Log

> **Dedicated tracker** — kept separate from your core learning guides (`01–02`) so you can follow major worldwide agent tools, standards, and releases cleanly without cluttering concepts.

---

## 1. Major Agent Platforms at a Glance

| Platform / Agent | Maker | Primary Strength | Key Standard / Interface |
| :--- | :--- | :--- | :--- |
| **GitHub Copilot Agents** | GitHub / Microsoft | Inside VS Code & GitHub PRs; custom `.github/` instructions, skills & MCP | `.github/copilot-instructions.md`, MCP |
| **Antigravity** | Google | Agentic IDE + multi-agent orchestration, skills, browser & MCP workflows | `AGENTS.md`, `.agents/skills/`, MCP |
| **Claude Code** | Anthropic | Terminal-first autonomous coding agent; strong deep refactors & hooks | `CLAUDE.md`, MCP |
| **OpenAI / ChatGPT Agents & Codex** | OpenAI | Consumer/work task agents + cloud/CLI coding agents (tool use, browsing) | OpenAI Agents SDK, MCP |
| **Google Agent Ecosystem (ADK)** | Google Cloud | Building custom production multi-agent apps on Vertex AI / Gemini | ADK, MCP, **A2A** (agent-to-agent) |
| **Azure AI Foundry / Copilot Studio** | Microsoft | Enterprise governance, Entra ID auth, M365 & Azure data-connected agents | Foundry Agent Service, MCP |

---

## 2. Core Open Standards (How Everything Connects)

```mermaid
flowchart LR
    U(["User / App"]) --> AG["Agent Runtime<br/>(Copilot / Antigravity / ADK / Custom)"]
    AG <-->|"MCP<br/>(Agent ↔ Tools / Data)"| TOOL["SQL, Databricks, GitHub, APIs"]
    AG <-->|"A2A<br/>(Agent ↔ Agent)"| OTHER["Another Specialist Agent"]
```

- **MCP (Model Context Protocol):** Standard plug connecting **one agent to tools & data sources** (SQL, Databricks, GitHub, Slack).
- **A2A (Agent-to-Agent):** Standard protocol letting **different agents** (possibly built by different vendors) discover and delegate work to each other.
- **`AGENTS.md` / `SKILL.md`:** Plain Markdown conventions letting teams share rules and reusable workflows inside Git repos.

---

## 3. Dated News & Ecosystem Log (Append New Updates Here)

> Only log verified releases, specs, or practical shifts — include **Date · What changed · Why it matters for you**.

| Date | Agent / Topic | Why It Matters |
| :--- | :--- | :--- |
| `2026-12-20` | **Log created** | Baseline map established across Copilot, Antigravity, Claude Code, OpenAI/ChatGPT Agents, Google ADK, Azure Foundry, MCP & A2A. *(Ready to append verified web updates as you spot news!)* |

### Template for New Entries
`- YYYY-MM-DD | <Agent/Company> | <1-line what changed> | <Why you should care / ignore>`
