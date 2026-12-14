# 02 — Bindings & Real Data Engineering Use Cases

Plain-English guide to **Input/Output Bindings** (how Azure cuts boilerplate connection code) and the exact small jobs Data Engineers actually use Azure Functions for.

---

## 1. Triggers vs Input / Output Bindings

Normally in Python, if you want to read a file from Blob Storage and write a row to a queue, you write 30 lines of SDK login and client boilerplate. **Bindings** let you declare those connections right above your function so Azure automatically **hands you the data in** and **saves your return value out**.

```mermaid
flowchart TD
    TR["Trigger (Starts the run)<br/>e.g. HTTP POST received"] --> FN["Your Python Function<br/>(Only business logic inside!)"]
    IN["Input Binding (Optional)<br/>e.g. Auto-read config JSON from Blob"] --> FN
    FN --> OUT["Output Binding (Optional)<br/>e.g. Auto-write result to Queue / Table"]
```

**Simple mental model:** A **Trigger** is *why* the function runs (1 max), an **Input Binding** is extra data Azure *fetches for you* before your code starts, and an **Output Binding** is where Azure *drops your result* when you return. For complex logic (like conditional SQL inserts), skip bindings and use the normal Python SDK instead.

---

## 2. The 4 Classic Data Engineering Use Cases

In real Azure DE projects, nobody writes full ETL transformations inside Functions — instead, Functions act like **smart glue** between ADF, ADLS, APIs, and Teams alerts.

```mermaid
flowchart TD
    U{{"Common DE Glue Tasks"}}
    U -->|"Vendor pushes event"| U1["Webhook Receiver<br/>(Verify secret -> push to Event Hub)"]
    U -->|"Tricky API auth / paging"| U2["Custom REST Extractor<br/>(Fetch -> save raw JSON to ADLS)"]
    U -->|"ZIP / Excel / messy file"| U3["Pre-Ingest Helper<br/>(Unzip / clean header before ADF Copy)"]
    U -->|"Pipeline failed alert"| U4["Alert Router<br/>(Format error -> post to Teams / Slack)"]
```

**Rule of thumb:** Whenever you catch yourself trying to twist ADF into doing weird string loops or custom Python parsing (where ADF feels clunky), drop a **20-line Azure Function** in the middle and call it with an ADF **Azure Function Activity**.
