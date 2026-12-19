# 08 — Azure AI & Microsoft Foundry Architecture

Visual-first map linking the vendor-neutral AI concepts in guides `01–07` to Azure AI and Microsoft Foundry enterprise services.

---

## 1. Six-Layer Azure AI & Microsoft Foundry Map

When you move an AI app from a laptop prototype to an Azure enterprise environment, every building block in guides `01–07` maps to a managed Azure service across six layers — from identity and storage up through model routing, grounding, agents, and API governance.

```mermaid
flowchart TD
    F["1. Foundation & Security<br/>Resource Groups, Bicep, Entra ID, Managed ID, RBAC, Key Vault"] --> D["2. Data & Compute<br/>ADLS Gen2, OneLake, Cosmos DB Vector, AKS + GPUs / Container Apps"]
    D --> M["3. Foundry Models<br/>Model Catalog (OpenAI, Meta), Model Router, Fine-Tuning, Prompts"]
    M --> K["4. Knowledge & Tools<br/>Foundry IQ, Azure AI Search (Hybrid), Doc Intelligence, Speech/Vision"]
    K --> A["5. AI Agents<br/>Foundry Agent Service, Agent Framework, Multi-Agent + MCP"]
    A --> O["6. Ops & Governance<br/>Evaluations, Tracing, Content Safety, Prompt Shields, APIM AI Gateway"]
```

**Why this matters in production:** Notice **Identity & Key Vault** sit at Layer 1 and **APIM AI Gateway / Content Safety** wrap Layer 6 — skipping those two layers is why prototypes stall during security review. Everything in between (`AI Search` hybrid vectors + BM25, `Model Router`, `Agent Service` + MCP) mirrors the exact RAG, routing, and agent patterns covered in guides `02–07`.

---

## 2. Five-Step Implementation Path

1. **Foundations** → Entra ID, Azure RBAC, Managed Identity, and Bicep IaC.
2. **Models & Prompts** → Foundry Model Catalog, Model Router, and system prompt tuning.
3. **Grounding (RAG)** → Foundry IQ + Azure AI Search (hybrid dense vectors + sparse BM25).
4. **Autonomous Agents** → Foundry Agent Service, multi-agent orchestration, tools, and MCP.
5. **Evaluate & Govern** → APIM AI Gateway, Prompt Shields, distributed tracing, and Content Safety filters.
