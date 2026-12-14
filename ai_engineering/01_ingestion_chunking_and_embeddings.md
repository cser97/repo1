# 01 — Ingestion, Chunking, Tokens & Embeddings

Visual-first guide to preparing enterprise documents for RAG and LLM apps: local PII masking, BPE tokenization, chunking trade-offs, and dense vs sparse embeddings.

---

## 1. Ingestion, PII Masking & Tokenization Pipeline

Raw company files (PDFs, scanned forms, Word docs) are messy, full of sensitive customer data, and measured in **tokens** rather than words. If you ship raw extracted text straight to a cloud embedding or LLM API, you risk leaking private data and blowing past model size limits or API budgets. The pipeline below shows the exact cleanup and safety checks text must pass *before* you ever split it into chunks.

```mermaid
flowchart TD
    DOC[/"PDFs / Scanned Forms / Docs"/] --> EXT["Extract Text<br/>(pypdf / OCR)"]
    EXT --> CLN["Clean & Normalize<br/>(Unicode + whitespace)"]
    CLN --> PII{{"Local PII Gatekeeper<br/>(Regex / NER masks email, IP, SSN)"}}
    PII -->|"Safe text only"| TOK["BPE Tokenization<br/>(Tiktoken budget check)"]
    TOK --> CHK[["Ready for Chunking"]]
```

**Why this matters in production:** Think of the **Local PII Gatekeeper** as a privacy shredder that runs on *your* own server before anything leaves the building — once an SSN or email hits a third-party API log, you cannot un-send it. Counting **BPE tokens** early matters because models charge per token, not per word, and code or punctuation-heavy logs often burn 2–3× more tokens than plain English prose.

---

## 2. Chunking Strategies Trade-Off

LLMs and vector databases don't handle whole 200-page PDFs well — you have to cut each document into smaller pieces (**chunks**) so search can pull out just the relevant paragraph. Cut carelessly and you either slice an answer in half or mash unrelated topics together into a blurry search result. The diagram below compares four common ways to slice text so you can pick the right cut for your document type.

```mermaid
flowchart TD
    TXT[/"Cleaned Document Text"/] --> Q{{"Pick Chunking Strategy"}}
    Q -->|"Simple uniform split"| FX["Fixed-Size + Overlap<br/>(Fast; can cut mid-sentence)"]
    Q -->|"General prose (default)"| REC["Recursive Split<br/>(Paragraph -> Sentence -> Word)"]
    Q -->|"Markdown / Code / Tables"| STR["Structure-Aware<br/>(Keeps headers & functions intact)"]
    Q -->|"Topic shifts in long text"| SEM["Semantic Chunking<br/>(Splits on embedding distance drop)"]
```

**Why this matters in production:** Think of chunking like making index cards for an exam — a card that is **too tiny** loses the sentence right before it that explains "it" or "that policy," while a card that is **too huge** forces the search engine to average five unrelated topics into one vague vector. **Recursive splitting with 10–15% overlap** is the safest default because it prefers natural paragraph breaks and repeats a short bridge of text across neighbors so key facts aren't severed at the seam.

---

## 3. Dense vs Sparse Vectors & Similarity Metrics

Computers can't tell that "can't sign in" and "login failure" mean the same thing using plain text matching, *and* meaning-based search often misses exact product SKUs or error codes like `ERR-9021`. To handle both, modern RAG pipelines turn every piece of text into **two** searchable representations: a list of numbers capturing **meaning** (dense) and an exact **keyword index** (sparse). The flow below separates what happens once at load time (**offline**) from what happens on every live user question (**online**).

```mermaid
flowchart TD
    subgraph OFF["1. Offline (Load Docs)"]
        CHK[/"Each Text Chunk"/] --> D1["Dense Vector (meaning)<br/>e.g. 1536 floats"]
        CHK --> S1["Sparse / BM25 (exact codes)<br/>e.g. ERR-9021"]
        D1 --> DB[("Vector / Search DB<br/>(Save both)")]
        S1 --> DB
    end

    subgraph ON["2. Online (User Asks)"]
        Q[/"User Question"/] --> VQ["Convert to same<br/>Dense + Sparse vectors"]
        VQ --> CMP{{"Compare with DB<br/>Cosine angle + BM25"}}
        CMP --> TOP["Top 3-5 matching chunks<br/>-> Next: File 02 & LLM"]
    end

    DB --> CMP
```

**Why this matters in production:** The #1 silent bug in RAG apps is upgrading your **online** embedding model without re-embedding the **offline** database — numbers from two different embedding models don't speak the same coordinate system, so search accuracy quietly collapses to random noise. When comparing dense vectors, default to **Cosine Similarity** (which measures angle, not raw length) so a crisp 2-sentence answer isn't penalized against a rambling 10-sentence chunk.
