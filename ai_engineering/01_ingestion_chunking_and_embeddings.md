# 01 — Ingestion, Chunking, Tokens & Embeddings

Visual-first guide to preparing enterprise documents for RAG and LLM apps: local PII masking, BPE tokenization, chunking trade-offs, and dense vs sparse embeddings.

---

<details>
<summary><strong>1. Ingestion, PII Masking & Tokenization Pipeline</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax 1: PDF & OCR Extraction (pypdf, pdfplumber, EasyOCR)</strong></summary>

Pick fast stream extraction for digital PDFs and page-by-page OCR for scanned pages so RAM never spikes on large files.

```python
from pypdf import PdfReader
import pdfplumber

# 1. Digital PDF — fast plain text (~50ms/page)
def extract_pdf_text(path: str) -> str:
    reader = PdfReader(path)
    return "\n\n".join(page.extract_text() or "" for page in reader.pages)

# 2. Digital PDF with tables — preserves row/column structure
def extract_pdf_tables(path: str):
    with pdfplumber.open(path) as pdf:
        return [page.extract_tables() for page in pdf.pages]

# 3. Scanned PDF — stream page-by-page OCR and close PIL image immediately
def extract_scanned_pdf_ocr(path: str, langs=("en",)) -> str:
    import easyocr
    import numpy as np
    from pdf2image import convert_from_path, pdfinfo_from_path

    reader = easyocr.Reader(list(langs), gpu=False)
    total_pages = pdfinfo_from_path(path)["Pages"]
    pages = []
    for p in range(1, total_pages + 1):
        img = convert_from_path(path, first_page=p, last_page=p)[0]
        try:
            lines = reader.readtext(np.array(img), detail=0)  # text only, no bbox clutter
            pages.append(" ".join(lines))
        finally:
            img.close()  # prevents OOM on 500+ page PDFs
    return "\n\n".join(pages)
```

> `python-docx` `doc.paragraphs` skips tables — iterate `doc.tables` separately for Word docs.

</details>

<details>
<summary><strong>Syntax 2: Text Cleaning & Local PII Masking (unicodedata + re)</strong></summary>

Always normalize Unicode and strip control characters *before* masking PII, using pre-compiled regexes on your own server before any API call.

```python
import html
import re
import unicodedata

# Pre-compile once at module load (faster + avoids ReDoS backtracking issues)
CTRL_RE = re.compile(r"[\x00-\x08\x0b\x0c\x0e-\x1f\x7f]")
SPACE_RE = re.compile(r"[ \t]+")
BLANK_LINES_RE = re.compile(r"\n{3,}")

EMAIL_RE = re.compile(r"\b[\w.+-]+@[\w-]+\.[\w.-]+\b")
PHONE_RE = re.compile(r"(?:\+?\d{1,3}[-.\s]?)?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}\b")
IPV4_RE = re.compile(r"\b(?:\d{1,3}\.){3}\d{1,3}\b")
SSN_RE = re.compile(r"\b\d{3}-\d{2}-\d{4}\b")

def clean_text(text: str) -> str:
    text = unicodedata.normalize("NFKC", html.unescape(text))  # fixes fi/fl ligatures
    text = CTRL_RE.sub("", text).replace("\u00a0", " ")
    text = SPACE_RE.sub(" ", text)
    return BLANK_LINES_RE.sub("\n\n", text).strip()

def mask_pii(text: str) -> str:
    text = EMAIL_RE.sub("[EMAIL_REDACTED]", text)
    text = PHONE_RE.sub("[PHONE_REDACTED]", text)
    text = IPV4_RE.sub("[IP_REDACTED]", text)
    text = SSN_RE.sub("[SSN_REDACTED]", text)
    return text
```

> Regex catches structured patterns only — pair with local NER (e.g., **Microsoft Presidio**) to redact human names and free-form addresses.

</details>

<details>
<summary><strong>Syntax 3: BPE Tokenization & Token Counting (tiktoken)</strong></summary>

Count exact tokens (not words) before chunking or sending prompts so you never blow context limits or budgets.

```python
import tiktoken

# Use the encoding matching your model family (e.g., cl100k_base or o200k_base)
enc = tiktoken.get_encoding("cl100k_base")

text = "Returns are accepted within 14 days for ERR-9021."
token_ids = enc.encode(text)

print("Token count:", len(token_ids))
print("Token pieces:", [enc.decode([t]) for t in token_ids])

def estimate_cost_usd(text: str, price_per_1m_tokens: float) -> float:
    return (len(enc.encode(text)) / 1_000_000) * price_per_1m_tokens
```

> Code and punctuation-heavy logs often use **2–3× more tokens** than plain English prose of the same word count.

</details>

</blockquote>

</details>

---

<details>
<summary><strong>2. Chunking Strategies Trade-Off</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax 4: Chunking Strategies (Fixed, Recursive, Section & Semantic)</strong></summary>

Slice cleaned text into searchable pieces matching your document shape — **recursive splitting with 10–15% overlap** is the safest default.

```python
import re
from typing import Any, Dict, List
import numpy as np

# 1. Fixed-window word chunks with overlap
def chunk_fixed_window(text: str, chunk_size: int = 500, overlap: int = 50) -> List[str]:
    words = text.split()
    step = max(1, chunk_size - overlap)
    return [" ".join(words[i : i + chunk_size]) for i in range(0, len(words), step)]

# 2. Recursive split (paragraphs -> lines -> sentences -> words)
def chunk_recursive(text: str, max_chars: int = 800, seps=("\n\n", "\n", ". ", " ")) -> List[str]:
    if len(text) <= max_chars or not seps:
        return [text.strip()] if text.strip() else []
    sep = next((s for s in seps if s in text), None)
    if sep is None:
        return chunk_recursive(text, max_chars, seps[1:])

    chunks, buf = [], ""
    for part in text.split(sep):
        cand = f"{buf}{sep}{part}" if buf else part
        if len(cand) <= max_chars:
            buf = cand
        else:
            if buf:
                chunks.append(buf.strip())
            chunks.extend(chunk_recursive(part, max_chars, seps[1:]) if len(part) > max_chars else [])
            buf = "" if len(part) > max_chars else part
    if buf.strip():
        chunks.append(buf.strip())
    return chunks

# 3. Structure-aware Markdown section chunking (keeps headers + citation metadata)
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

# 4. Semantic chunking — start a new chunk when sentence similarity drops
def chunk_semantic(sentences: List[str], embeddings: np.ndarray, min_sim: float = 0.7) -> List[str]:
    groups, current = [], [sentences[0]]
    for i in range(1, len(sentences)):
        a, b = embeddings[i - 1], embeddings[i]
        sim = float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b) + 1e-12))
        if sim < min_sim:
            groups.append(" ".join(current))
            current = [sentences[i]]
        else:
            current.append(sentences[i])
    groups.append(" ".join(current))
    return groups
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Dense vs Sparse Vectors & Similarity Metrics</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax 5: Vectorization (Dense + Sparse) & Cosine Similarity</strong></summary>

Turn each chunk into **meaning vectors (dense)** and **exact keyword scores (sparse)**, then compare a user question using the *same* model and metric.

```python
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer

chunks = [
    "Returns are accepted within 14 days.",
    "Fix error ERR-9021 by restarting the worker.",
]
query = "How do I fix ERR-9021?"

# 1. Dense vectors (local vendor-neutral example; swap for any embedding API)
from sentence_transformers import SentenceTransformer

embedder = SentenceTransformer("all-MiniLM-L6-v2")
doc_vecs = embedder.encode(chunks, normalize_embeddings=True)   # L2-normalized!
query_vec = embedder.encode([query], normalize_embeddings=True)[0]

# 2. Cosine similarity (with L2-normalized vectors, dot product == cosine)
def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    denom = np.linalg.norm(a) * np.linalg.norm(b)
    return float(np.dot(a, b) / denom) if denom > 0 else 0.0

dense_scores = doc_vecs @ query_vec  # fast shortcut because normalize_embeddings=True

# 3. Sparse keyword vectors (TF-IDF catches exact SKUs / codes like ERR-9021)
tfidf = TfidfVectorizer(lowercase=True, token_pattern=r"\b[a-zA-Z0-9-]+\b")
sparse_matrix = tfidf.fit_transform(chunks)
sparse_scores = (sparse_matrix @ tfidf.transform([query]).T).toarray().ravel()

print("Dense scores :", np.round(dense_scores, 3))
print("Sparse scores:", np.round(sparse_scores, 3))
```

> Never mix vectors from two different embedding models. Next step (FAISS, Chroma, HNSW, BM25 & RRF): [02 — Vector DBs, Hybrid Search & Re-Ranking](02_vector_dbs_hybrid_search_and_reranking.md).

</details>

</blockquote>

</details>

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
