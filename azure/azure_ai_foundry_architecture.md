# Azure AI & Microsoft Foundry Architecture

Visual-first map linking the vendor-neutral AI patterns in [`../ai_engineering/`](../ai_engineering/README.md) (`00–09`) to Microsoft Azure AI and Foundry enterprise services. *(Google Cloud / Gemini / ADK equivalents stay separate in `repo2/gemini/`.)*

---

## 1. Six-Layer Azure AI & Microsoft Foundry Map

When you move an AI prototype into an Azure enterprise subscription, security and networking decide whether it reaches production. This six-layer map shows where every AI component sits from identity and data foundations up through model routing, grounding, agents, and API governance.

```mermaid
flowchart TD
    F["1. Foundation & Security<br/>Entra ID, Managed ID, RBAC, Key Vault, Private Endpoint"] --> D["2. Data & Compute<br/>ADLS Gen2, OneLake, Cosmos DB Vector, Container Apps / AKS"]
    D --> M["3. Foundry Models<br/>Model Catalog (OpenAI, Meta, Mistral), Model Router, LoRA"]
    M --> K["4. Knowledge & Tools<br/>Azure AI Search (Hybrid), Doc Intelligence, MCP Servers"]
    K --> A["5. AI Agents<br/>Foundry Agent Service, Multi-Agent Orchestration, Threads"]
    A --> O["6. Ops & Governance<br/>Evaluations, OTel Tracing, Content Safety, APIM AI Gateway"]
```

Layers 1 and 6 are non-negotiable in corporate reviews — **Managed Identity + Private Endpoints** remove hardcoded keys and public exposure at the base, while **APIM AI Gateway + Content Safety** control spend, rate limits, and abuse at the edge. Everything in the middle directly mirrors the RAG, routing, and tool-calling patterns from guides `02–06`.

---

## 2. Hub vs. Project & Enterprise Networking

In Azure AI Foundry, confusing the **Hub** with a **Project** leads to duplicated networking, messy billing, and accidental cross-team data access. The diagram below separates platform-team setup from day-to-day AI developer workspaces inside one governed perimeter.

```mermaid
flowchart TD
    SUB["Azure Subscription (Platform Team)"] --> HUB["Foundry Hub<br/>(Shared VNet, Private Endpoints, Key Vault, Storage, AI Search)"]
    HUB --> P1["Project A: Support RAG<br/>(Team RBAC, own prompts/evals/agents)"]
    HUB --> P2["Project B: Incident Agent<br/>(Isolated RBAC, own traces/deployments)"]
    HUB --> GW["APIM AI Gateway<br/>(Token quotas, 429 retry, region failover)"]
```

One **Hub** owns expensive shared infrastructure (networking, Key Vault, compliance policies, and connected stores) so platform engineers configure security once instead of per app. Each **Project** sits inside that hub with its own RBAC scope, evaluation runs, and prompt versions, letting multiple squads build safely without stepping on each other's data.

---

## 3. Foundry Agent Service Execution Flow

Calling raw chat completions leaves you manually managing conversation threads, tool-retry loops, file sandboxes, and OpenTelemetry logs in Python. **Foundry Agent Service** packages those runtime plumbing layers into a managed loop that still respects your Entra ID permissions and Azure AI Search indexes.

```mermaid
flowchart LR
    U(["User Request"]) --> APIM{{"APIM Gateway + Prompt Shields"}}
    APIM --> AGT[["Foundry Agent Service<br/>(Managed Thread + Tool Loop)"]]
    AGT --> SRCH[("Azure AI Search<br/>Hybrid BM25 + Vector")]
    AGT --> MCP{{"MCP / OpenAPI / Azure Func<br/>(Managed Identity auth)"}}
    AGT --> OBS["OTel Tracing + Evaluations<br/>(Groundedness, Relevance, Safety)"]
```

Every incoming request clears **Prompt Shields** and token throttling at the gateway before the agent reads its managed thread and decides whether to ground via **Azure AI Search** or invoke an **MCP / OpenAPI** tool. Because traces emit straight to monitoring and evaluation runs, you can inspect *every* tool call, latency spike, and groundedness score after a bad reply.

---

## 4. Concept-to-Azure Translation (`repo1` → Azure)

| Vendor-Neutral Concept (`repo1`) | Azure / Foundry Managed Service |
| :--- | :--- |
| Hybrid RAG (`02`–`04`) | **Azure AI Search** (BM25 + dense vector + semantic ranker) + Doc Intelligence |
| Model Routing & Fallbacks (`06`) | **Foundry Model Router** + **APIM AI Gateway** (region failover, TPM limits) |
| Agent Runtime & Tools (`05`) | **Foundry Agent Service** + Azure Functions / OpenAPI / MCP |
| Guardrails & PII (`06`) | **Azure AI Content Safety** + **Prompt Shields** + Purview / Presidio |
| Evals & Observability (`07`, `09`) | **Foundry Evaluations** + **Application Insights / OpenTelemetry** tracing |
| Secrets & Access (Azure Core) | **Entra ID Managed Identity** + **Key Vault** + **Private Endpoints** |

<details>
<summary><strong>Reference: Security Review Checklist Before Going Live on Foundry</strong></summary>

1. **Zero API keys in code/env** — use Managed Identity (`DefaultAzureCredential`) for Foundry, AI Search, and Storage.
2. **Disable public network access** — bind Hub storage, Key Vault, and AI Search to Private Endpoints inside your VNet.
3. **Centralize traffic via APIM** — enforce per-team token quotas, semantic caching, and backend failover on `429`.
4. **Separate eval & prod safety gates** — run Groundedness/Safety evals on a golden set in CI/CD before promoting prompt or model changes.
5. **Least-privilege agent tools** — never attach write/DROP credentials directly to an agent; route writes through Human-in-the-Loop approval.

</details>
