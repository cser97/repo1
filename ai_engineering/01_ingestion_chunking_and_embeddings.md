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

### Digital PDF vs Scanned OCR Routing

```mermaid
flowchart TD
    PDF[/"Raw PDF Page"/] --> CHK{{"Selectable Text Stream?"}}
    CHK -->|"Yes (~50ms/page)"| DIG["Direct Stream Extract<br/>(pypdf / pdfplumber)"]
    CHK -->|"No (~1200ms/page)"| OCR["Vision OCR Engine<br/>(EasyOCR / PyTesseract)"]
    DIG --> HYG["4-Step Hygiene + PII Gate<br/>(Stream page-by-page; close PIL)"]
    OCR --> HYG
```

**Why this matters in production:** Rasterizing a 500-page scanned PDF into RAM at once will **OOM-kill** your ingestion container, so stream pages with a generator and call `PIL.close()` after every page. Always run **4-step hygiene** (Unicode `NFKD` normalize, strip ASCII control chars, collapse spaces, cap `\n{3,}`) before masking PII.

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

---

<details>
<summary><strong>Reference: Token Sizing, Chunking Matrix, Similarity Math & Traps</strong></summary>

#### Token Estimation & Budget Sizing
- **English prose**: `1 token ≈ 0.75 words ≈ 4 chars` (`1,000 tokens ≈ 750 words`).
- **Source code**: `1 token ≈ 0.50 words ≈ 2.5 chars` (denser syntax tokens).
- **Monthly cost**: `(Ingested Words / 0.75) × (Cost per 1,000 Tokens / 1,000)`.

#### Chunking Strategy Matrix
| Strategy | Target Size / Overlap | Best Workload | Key Trade-Off |
| :--- | :--- | :--- | :--- |
| **Fixed-Size Token** | `512` tok / `50` overlap | Uniform logs, transcripts | Slices sentences/tables mid-row |
| **Recursive Character** | `500–1000` tok / `100` overlap | General enterprise PDFs | Minor drift across complex tables |
| **Structure-Aware** | By Markdown `H1/H2` or HTML | Technical manuals, API specs | Variable chunk sizes |
| **Semantic Distance** | Split on cosine delta `> 0.3` | Varied narrative prose | 3–5× slower (extra embeddings) |

#### Similarity Metrics & Normalized Shortcut
| Metric | Formula | Range | When to Use |
| :--- | :--- | :--- | :--- |
| **Cosine Similarity** | `(A · B) / (‖A‖ ‖B‖)` | `[-1, 1]` | Default for text chunks of varying length |
| **Dot Product (IP)** | `Σ (A_i × B_i)` | `[-∞, +∞]` | Magnitude-sensitive; **3–5× faster** if L2-normalized |
| **Euclidean (L2)** | `√Σ (A_i − B_i)²` | `[0, +∞]` | Straight-line geometric distance |

> When vectors are **L2-normalized** (`‖A‖ = ‖B‖ = 1`), **Dot Product == Cosine Similarity**.

#### Phase 1 Production Traps
- **Zero overlap**: Predicates severed at chunk seams → enforce **10–15%** sliding overlap.
- **In-memory OCR**: Loading full 500-page PDF blows RAM (OOM) → stream pages via generator + `PIL.close()`.
- **Stripped headers**: Chunks lose topic context → prepend parent hierarchy (`H1 > H2`) to every chunk.
- **Unnormalized dot product**: Long boilerplate chunks score artificially high → L2-normalize before indexing.
- **Parser gotchas**: `pdfplumber` preserves tables; `python-docx` `doc.paragraphs` skips tables; `trafilatura` strips web boilerplate; `EasyOCR(..., detail=0)` skips bbox clutter; never **stem** text before dense embeddings; fix **ligatures** (`fi`/`fl`) via `NFKD`/`NFKC`; pre-compile regex to avoid **ReDoS** catastrophic backtracking; **Microsoft Presidio** pairs regex + local NER.

</details>

<details>
<summary><strong>Inline Code & Syntax: Ingestion, PII, Tokens & Chunking (from repo2/ai/01)</strong></summary>

Prepare source text before splitting it into chunks. The output of these snippets is the input to the embedding and indexing examples in [02 — Embeddings & Vector Indexes](02_embeddings_and_vector_indexes.md).

#### 1. Text Cleaning & PII Masking (`T1`)

Raw documents often contain inconsistent Unicode characters, stray whitespace, and sensitive data that should never enter a vector index or external LLM prompt. `clean_text` normalizes characters with `NFKC` and collapses extra spaces and blank lines so embeddings stay consistent across sources. `mask_pii` applies regex substitutions to redact emails, IPv4 addresses, and SSNs before chunking or storage—watch out that regex alone misses edge formats like unhyphenated SSNs or non-ASCII names.

```python
import re
import unicodedata

def clean_text(text: str) -> str:
    text = unicodedata.normalize("NFKC", text)
    text = re.sub(r"[ \t]+", " ", text)
    text = re.sub(r"\n{3,}", "\n\n", text)
    return text.strip()

def mask_pii(text: str) -> str:
    text = re.sub(r"\b[\w.+-]+@[\w-]+\.[\w.-]+\b", "[EMAIL_REDACTED]", text)
    text = re.sub(r"\b(?:\d{1,3}\.){3}\d{1,3}\b", "[IP_REDACTED]", text)
    text = re.sub(r"\b\d{3}-\d{2}-\d{4}\b", "[SSN_REDACTED]", text)
    return text
```

#### 2. Token Counting (`tiktoken`)

LLMs bill and enforce context limits by tokens rather than characters or words, so estimating budget by word count leads to unexpected truncation or cost overruns. This snippet loads the `cl100k_base` tokenizer, encodes a string into integer token IDs, and prints both the exact token count and the decoded text. Use the encoding that matches your target model family so chunk sizes align with real prompt limits.

```python
import tiktoken

enc = tiktoken.get_encoding("cl100k_base")
tokens = enc.encode("Hello world")
print(len(tokens), enc.decode(tokens))
```

#### 3. Fixed-Window & Section Chunking (`T2`)

Long documents exceed embedding and context limits and dilute retrieval precision when indexed whole. `chunk_fixed_window` splits text on whitespace into overlapping word windows so sentences straddling a boundary remain intact. `chunk_by_sections` splits Markdown on `#`–`###` headings and attaches `chunk_id`, `source_file`, and `section_title` metadata so retrieved chunks keep their structural context and support citations.

```python
import re
from typing import List, Dict, Any

def chunk_fixed_window(text: str, chunk_size: int = 500, overlap: int = 50) -> List[str]:
    words = text.split()
    step = max(1, chunk_size - overlap)
    return [" ".join(words[i : i + chunk_size]) for i in range(0, len(words), step)]

def chunk_by_sections(text: str, source_file: str) -> List[Dict[str, Any]]:
    sections = re.split(r"(?m)^(#{1,3}\s+.+)$", text)
    chunks, title = [], "General"
    for part in sections:
        part = part.strip()
        if not part:
            continue
        if part.startswith("#"):
            title = part.lstrip("#").strip()
        else:
            chunks.append({
                "chunk_id": f"{source_file}_{len(chunks):02d}",
                "source_file": source_file,
                "section_title": title,
                "text": part,
            })
    return chunks
```

</details>
