# 01 — Ingestion, Chunking, Tokens & Embeddings

Visual-first guide to preparing enterprise documents for RAG and LLM apps: local PII masking, BPE tokenization, chunking trade-offs, and dense vs sparse embeddings.

---

## 1. Ingestion, PII Masking & Tokenization Pipeline

```mermaid
flowchart TD
    DOC[/"PDFs / Scanned Forms / Docs"/] --> EXT["Extract Text<br/>(pypdf / OCR)"]
    EXT --> CLN["Clean & Normalize<br/>(Unicode + whitespace)"]
    CLN --> PII{{"Local PII Gatekeeper<br/>(Regex / NER masks email, IP, SSN)"}}
    PII -->|"Safe text only"| TOK["BPE Tokenization<br/>(Tiktoken budget check)"]
    TOK --> CHK[["Ready for Chunking"]]
```

Always mask sensitive PII (**emails, IPs, SSNs, card numbers**) locally *before* text ever leaves your network for a cloud embedding or LLM API. Check sub-word token counts (via BPE/Tiktoken) early so you can estimate API cost and avoid exceeding model context windows.

---

## 2. Chunking Strategies Trade-Off

```mermaid
flowchart TD
    TXT[/"Cleaned Document Text"/] --> Q{{"Pick Chunking Strategy"}}
    Q -->|"Simple uniform split"| FX["Fixed-Size + Overlap<br/>(Fast; can cut mid-sentence)"]
    Q -->|"General prose (default)"| REC["Recursive Split<br/>(Paragraph -> Sentence -> Word)"]
    Q -->|"Markdown / Code / Tables"| STR["Structure-Aware<br/>(Keeps headers & functions intact)"]
    Q -->|"Topic shifts in long text"| SEM["Semantic Chunking<br/>(Splits on embedding distance drop)"]
```

Chunk too **small** and you lose surrounding context; chunk too **large** and unrelated topics blur together inside one vector. **Recursive splitting with 10–15% overlap** is the safest default because it respects paragraph/sentence boundaries while preventing ideas from being sliced in half.

---

## 3. Dense vs Sparse Vectors & Similarity Metrics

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

**Offline**, each chunk is saved as both a **dense vector** (meaning) and a **sparse/BM25 vector** (exact codes like `ERR-9021`); **online**, the user's question is converted the same way and compared against stored chunks. Default to **Cosine Similarity** (vector angle, ignores length) rather than Dot Product or Euclidean (L2) so short and long chunks compare fairly.
