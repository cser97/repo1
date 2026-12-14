# 05 — Streaming, SSE & WebSockets for AI

Visual-first guide to choosing between polling, Server-Sent Events (SSE), and WebSockets — focused on real-time LLM token streaming in FastAPI to cut perceived latency.

---

## 1. Polling vs SSE vs WebSockets

Standard REST works like a postcard: the client asks once, the server replies once, and the line closes. That breaks down when you want live updates — like streaming AI words as they're typed, tracking a long job, or running a live voice call. The decision tree below helps you pick the simplest transport that fits the direction of your data flow.

```mermaid
flowchart TD
    Q{{"Need real-time updates?"}}
    Q -->|"Occasional job check"| POLL["Short Polling (GET /status)<br/>Simple; wastes requests"]
    Q -->|"Server -> Client text stream<br/>(LLM tokens, progress logs)"| SSE["SSE (Server-Sent Events)<br/>Standard HTTP, auto-reconnect"]
    Q -->|"2-way live voice / chat / game"| WS["WebSockets (wss://)<br/>Full-duplex; stateful sockets"]
```

**Why this matters in production:** Many teams over-engineer **WebSockets** for plain text chat even though **SSE** runs over ordinary HTTP, breezes through corporate firewalls/proxies, and reconnects automatically. Save stateful **WebSockets** strictly for true **two-way** live audio or collaborative apps where the user needs to interrupt the server mid-sentence — because holding thousands of open duplex sockets makes load balancing and deployments significantly harder.

---

## 2. FastAPI SSE Token Streaming Flow

Even when an LLM takes 6 seconds to write a full answer, users will happily read along if the *first word* pops up right away — whereas staring at a frozen spinner feels slow and broken. In FastAPI, `StreamingResponse` lets you pipe each chunk straight from the model provider to the browser over a single open HTTP connection. The sequence below shows the exact `data:` event format used on the wire.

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

**Why this matters in production:** Notice the blank double newline (`\n\n`) — in SSE that blank line is what tells the browser "this chunk is complete, render it now," so omitting it breaks client parsing. Also remember **error handling mid-stream**: once FastAPI sends HTTP `200 OK` headers to open the stream, you can't switch the status code to `500` if the LLM crashes halfway — you have to emit an explicit JSON error event inside the stream and close cleanly.

---

## 3. Production Streaming Gotchas

SSE almost always looks buttery smooth on `localhost:8000` in VS Code — and then mysteriously arrives all at once in a single giant blob the day you deploy behind Nginx, Azure APIM, or Cloud Run. Long-lived streaming HTTP connections expose four infrastructure quirks that normal one-shot REST calls never hit. The checklist diagram below flags the four fixes to wire in before launch.

```mermaid
flowchart TD
    S["FastAPI SSE Endpoint"] --> G1["1. Disable proxy buffering<br/>(X-Accel-Buffering: no)"]
    S --> G2["2. Use async def + AsyncClient<br/>(Never block event loop)"]
    S --> G3["3. Send heartbeats every 15s<br/>(Prevents idle load-balancer drop)"]
    S --> G4["4. Handle client disconnect<br/>(Cancel LLM stream to save tokens)"]
```

**Why this matters in production:** The sneakiest cost leak is **#4 (client disconnect)** — if a user closes their browser tab 1 second into a 2,000-token answer and your server doesn't cancel the upstream LLM call, you still pay for all 1,990 unread tokens. And if you accidentally use a blocking `requests.get()` inside an `async def` route (**#2**), one slow LLM stream freezes the *entire* worker event loop for every other user on that container.
