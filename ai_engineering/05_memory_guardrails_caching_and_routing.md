# 05 — Memory, Guardrails, Semantic Caching & Routing

Visual-first guide to managing multi-turn conversation memory, layered safety guardrails, Redis semantic caching, and SLM-vs-LLM smart routing gateways.

---

## 1. Multi-Turn Memory (Sliding Window + Rolling Summary)

```mermaid
flowchart TD
    HIST["Long Chat History (50+ turns)"] --> WIN["Sliding Window<br/>(Keep last 4-6 raw messages verbatim)"]
    HIST --> SUM["Rolling Summary<br/>(Compress older turns into brief facts)"]
    WIN --> PRM["Assembled Prompt<br/>(Fixed token budget — no overflow!)"]
    SUM --> PRM
```

Sending every raw message forever explodes token cost, latency, and "Lost in the Middle" drift. Combining a **Sliding Window** (exact recent turns) with a **Rolling Summary** (compressed older facts) keeps memory coherent within a predictable token budget.

---

## 2. Defense-in-Depth Guardrails (Input → Tool → Output)

```mermaid
flowchart TD
    IN(["User Prompt"]) --> G1{{"Input Guardrail<br/>Prompt injection + PII masking"}}
    G1 -->|"Safe"| LLM[["LLM / Agent Runtime"]]
    LLM --> G2{{"Tool Guardrail<br/>SQL AST check + RBAC + HITL gate"}}
    G2 -->|"Verified"| G3{{"Output Guardrail<br/>Schema validation + PII redaction"}}
    G3 --> OUT(["Safe Response to User"])
```

Never rely on one system-prompt sentence for security; enforce guardrails at **three layers**: sanitize/mask inputs before the LLM sees them, block unsafe tool actions via deterministic code (AST SQL checks, RBAC, human approvals), and validate output schema + PII before returning text to the client.

---

## 3. Semantic Caching & Smart Model Routing Gateway

```mermaid
flowchart TD
    Q(["Incoming User Query"]) --> CACHE{{"Redis Semantic Cache<br/>(Cosine sim >= 0.95?)"}}
    CACHE -->|"HIT ($0, < 20ms)"| RET(["Return Cached Answer"])
    CACHE -->|"MISS"| RTR{{"Smart Router (Complexity Classifier)"}}
    RTR -->|"Simple FAQ / classify"| SLM["Local / Small Model (SLM)<br/>(Fast, ~10x cheaper)"]
    RTR -->|"Complex multi-step / SQL"| FRT["Frontier LLM (GPT / Gemini)<br/>(With retry + circuit breaker failover)"]
```

A **Semantic Cache** matches paraphrased questions ("reset password" ≈ "forgot my login") using vector similarity to skip redundant LLM calls completely—cutting latency and cutting API spend sharply. Cache misses pass through a **Smart Router** that sends easy tasks to cheap **SLMs** and reserves expensive Frontier LLMs only for complex reasoning, backed by circuit-breaker failover for `429` outages.
