# 05 — Streaming, SSE & WebSockets for AI

Visual-first guide to choosing between polling, Server-Sent Events (SSE), and WebSockets — focused on real-time LLM token streaming in FastAPI to cut perceived latency.

---

## 1. Polling vs SSE vs WebSockets

```mermaid
flowchart TD
    Q{{"Need real-time updates?"}}
    Q -->|"Occasional job check"| POLL["Short Polling (GET /status)<br/>Simple; wastes requests"]
    Q -->|"Server -> Client text stream<br/>(LLM tokens, progress logs)"| SSE["SSE (Server-Sent Events)<br/>Standard HTTP, auto-reconnect"]
    Q -->|"2-way live voice / chat / game"| WS["WebSockets (wss://)<br/>Full-duplex; stateful sockets"]
```

**SSE** is the industry default for ChatGPT-style token streaming because it runs over plain HTTP (`text/event-stream`), passes easily through corporate proxies, and auto-reconnects. Reserve **WebSockets** for true two-way real-time streams like live voice assistants where both client and server talk simultaneously.

---

## 2. FastAPI SSE Token Streaming Flow

```mermaid
sequenceDiagram
    participant UI as Web / App Client
    participant API as FastAPI StreamingResponse
    participant LLM as Gemini / OpenAI Stream
    UI->>API: POST /chat/stream (query)
    API->>LLM: stream=True request
    loop Every generated token (~20–50ms)
        LLM-->>API: Next token chunk
        API-->>UI: data: {"token": "..."} \n\n
    end
    API-->>UI: data: [DONE] \n\n
```

Instead of making users stare at a blank spinner for 4–8 seconds while the full answer finishes, **SSE streaming** forwards each token the instant the LLM produces it. That drops **Time-To-First-Token (TTFT)** below ~300ms while total server generation time stays the same.

---

## 3. Production Streaming Gotchas

```mermaid
flowchart TD
    S["FastAPI SSE Endpoint"] --> G1["1. Disable proxy buffering<br/>(X-Accel-Buffering: no)"]
    S --> G2["2. Use async def + AsyncClient<br/>(Never block event loop)"]
    S --> G3["3. Send heartbeats every 15s<br/>(Prevents idle load-balancer drop)"]
    S --> G4["4. Handle client disconnect<br/>(Cancel LLM stream to save tokens)"]
```

Most broken SSE deployments work locally in VS Code and fail behind Nginx, APIM, or Cloud Run because **proxy buffering** holds chunks until the response finishes. Set `X-Accel-Buffering: no`, write truly `async` handlers, send periodic keep-alive pings, and abort the upstream LLM stream if the user closes the tab.
