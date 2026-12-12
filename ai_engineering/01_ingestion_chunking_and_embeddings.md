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
    C[/"Text Chunk / User Query"/] --> D["Dense Embedding Vector<br/>(e.g. 1536D float meaning coords)"]
    C --> S["Sparse Keyword Vector<br/>(BM25 / TF-IDF exact terms)"]
    D --> M{{"Similarity Metric"}}
    M -->|"Default for text (angle)"| COS["Cosine Similarity<br/>(Ignores doc length distortion)"]
    M -->|"Normalized vectors"| DOT["Dot Product"]
    M -->|"Straight-line distance"| EUC["Euclidean (L2)"]
```

**Dense embeddings** capture meaning ("car crash" ≈ "vehicle collision") while **sparse BM25** catches exact codes (`ERR-9021`, `SKU-44A`) that dense vectors miss. Default to **Cosine Similarity** for text because it measures vector angle rather than raw length, keeping short and long documents fairly comparable.
