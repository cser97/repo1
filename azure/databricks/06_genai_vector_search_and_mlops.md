# 06 — GenAI, Vector Search & MLOps on Databricks

Visual-first guide to building governed RAG and machine learning systems inside Databricks: Mosaic AI Vector Search, Feature Store, MLflow lifecycle, LoRA fine-tuning, and Model Serving. RAG, LoRA, Multi-Agent & MLOps syntax lives inline in the collapsible drill-downs at the bottom of this file.

---

## 1. Mosaic AI Vector Search (Delta Sync RAG)

Most DIY RAG pipelines rot quickly because someone has to write custom cron jobs to re-chunk PDFs, re-embed edited rows, and push deletes into a separate vector database. **Delta Sync Vector Search** keeps the vector index tied directly to your Unity Catalog Delta table so updates flow automatically. The diagram below traces both the background sync path and the live question-answering path.

```mermaid
flowchart TD
    DOC[("Unity Catalog Delta Table<br/>(Change Data Feed ON)")] -->|"Auto-syncs inserts/updates"| VS[("Vector Search Index<br/>(HNSW approximate nearest neighbor)")]
    Q(["User Question"]) -->|"Embed with same model"| VQ["Query Vector"]
    VQ -->|"Top-K hybrid search"| VS
    VS --> LLM[["Foundation Model / Serving Endpoint"]]
    LLM --> ANS(["Grounded Answer"])
```

**Why this matters in production:** The #1 silent failure in RAG is **embedding model mismatch** — if your index was built with Model A and your query uses Model B, search returns total garbage with zero error message. Delta Sync also requires **Change Data Feed** on the source table, and keep an eye on **always-on Vector Search endpoints**: you pay by the hour for endpoint capacity (even at zero traffic), so right-size standard vs storage-optimized endpoints based on your actual chunk count.

---

## 2. Feature Store (Eliminating Training–Serving Skew)

Machine learning models often look brilliant in a notebook and then flop in production for one sneaky reason: **training–serving skew** — the SQL used to compute a feature during training doesn't quite match the Python code running in the live API (or accidentally peeks at future rows). Unity Catalog **Feature Tables** keep one shared definition for both worlds. The flow below shows how the same table feeds offline training and millisecond live lookups.

```mermaid
flowchart TD
    RAW[("Silver / Gold Delta Tables")] --> FS[("Unity Catalog Feature Table<br/>(PK + Point-in-Time Timestamp)")]
    FS -->|"Training lookup (no leakage!)"| TRN[["Offline Model Training"]]
    FS -->|"Auto-synced low-latency copy"| ONL[("Online Table / Store")]
    ONL -->|"Real-time inference (ms)"| SRV(["Model Serving Endpoint"])
```

**Catch:** Think of the **point-in-time join** as a time machine rule: when training on an order from Tuesday, you can *only* join feature values that existed **on or before Tuesday** — otherwise your model quietly cheats by seeing Friday's outcome (**data leakage**). The trade-off with **Online Tables** is **freshness vs cost**: keeping a low-latency synced copy running costs extra, so only push features you genuinely need at millisecond inference speed (batch scoring can read straight from Delta).

---

## 3. MLflow Experiment Tracking & Unity Catalog Registry

Without centralized tracking, teams end up with folders named `final_model_v3_REAL.pkl` and no clue which dataset or hyperparameter produced the numbers in production. **MLflow** logs every run automatically, while the **Unity Catalog Model Registry** governs promotion from testing to live traffic using flexible aliases. The diagram below traces a model from experiment to safe production rollout.

```mermaid
flowchart TD
    EXP[["Training / Fine-Tuning Run"]] -->|"Log params, metrics, artifacts"| MLF["MLflow Tracking Server"]
    MLF -->|"Register best run"| REG[("Unity Catalog Model Registry<br/>(catalog.schema.model_name)")]
    REG -->|"Alias: @challenger"| EVAL{{"Offline Eval & Quality Gate"}}
    EVAL -->|"Passed!"| PROD["Alias: @champion -> Serving"]
    EVAL -->|"Failed"| REJ(["Block promotion"])
```

**Why this matters in production:** Moving from legacy Workspace stage labels (`Staging`/`Production`) to Unity Catalog **aliases** (`@challenger` → `@champion`) lets you promote, A/B test, or roll back by flipping a single pointer — with full 3-level namespace governance and cross-workspace sharing. The catch: **offline eval metrics don't catch live drift**, so always log model **signatures** (expected input/output schema) and monitor real inference payloads before letting `@challenger` replace `@champion` automatically.

---

## 4. Fine-Tuning (LoRA / PEFT) vs RAG Decision Flow

When teams want an LLM to answer questions about company data, the first instinct is often "let's fine-tune it on all our docs" — which is expensive, goes stale overnight, and still hallucinates facts. **RAG** and **fine-tuning** solve two completely different problems: *knowledge* vs *behavior*. Use the decision flow below before booking GPU compute.

```mermaid
flowchart TD
    N(["Customize an LLM for your business?"])
    N -->|"Need fresh facts / docs / citations"| RAG["Use RAG (Vector Search + Prompt)<br/>(Cheaper, instant updates, traceable)"]
    N -->|"Need specific style / JSON / domain tone"| FT["Use LoRA / PEFT Fine-Tuning<br/>(Trains tiny adapter weights, not full LLM)"]
    FT --> SERV(["Register in UC -> Model Serving<br/>(Scale-to-zero GPU endpoint)"])
    RAG --> SERV
```

**Catch:** Think of **RAG** as giving a smart employee an open-book binder (you swap out a page anytime facts change), and **fine-tuning** as training them on how to *speak, format JSON, or follow strict domain rules*. The real production trade-off is **GPU serving cost and cold start**: a scale-to-zero GPU endpoint saves money when idle, *but* the first user after a quiet stretch waits tens of seconds while the model loads into VRAM — whereas pay-per-token Foundation Model APIs answer immediately for RAG.

- **AI/BI Genie & `ai_parse_document`:** Use **Genie** for governed natural-language-to-SQL questions over Unity Catalog tables without building a custom RAG pipeline; use SQL **`ai_parse_document`** + `binaryFile` to extract layout-aware text from PDFs directly into Delta before chunking/embedding.
- **Notebook Key API:** `mlflow.register_model(model_uri, 'catalog.schema.model_name')` to promote trained runs directly into Unity Catalog.

---

<details>
<summary><b>Syntax Appendix A: Foundation Models, FAISS & RAG (from repo2)</b></summary>

# Azure Databricks Playbook: 05 Foundation Models, Embeddings & RAG
================================================================================

A comprehensive, production-grade reference guide for building enterprise Retrieval-Augmented 
Generation (RAG) pipelines in Azure Databricks. Covers Foundation Model Serving (OpenAI SDK client), 
document parsing (PyPDF), recursive character chunking, dense vector embeddings (BGE-large), 
in-memory vector indexing (Meta FAISS with cosine normalization), prompt engineering (Few-Shot & 
Chain-of-Thought), and MLflow GenAI experiment evaluation tracking.

---

### Section Index & Table of Contents

#### 1. Foundation Models & Environment Configuration (Section 14)
* **[14.1. Foundation Model Serving Client & Authentication](#141-foundation-model-client)**
* **[14.2. Runtime Environment & Library Dependencies](#142-environment-setup)**
* **[14.3. Document Ingestion via Unity Catalog Volumes](#143-document-ingestion)**
* **[14.4. Recursive Text Chunking Strategies](#144-recursive-text-chunking)**
* **[14.5. Dense Embeddings Generation (BGE-Large)](#145-embeddings-generation)**
* **[14.6. High-Performance Vector Indexing (FAISS)](#146-faiss-vector-indexing)**
* **[14.7. End-to-End RAG Query & Inference Pipeline](#147-end-to-end-rag-pipeline)**
* **[14.8. Enterprise Prompt Engineering (Few-Shot & CoT)](#148-prompt-engineering-patterns)**
* **[14.9. MLflow GenAI Experiment Tracking & Latency Telemetry](#149-mlflow-experiment-tracking)**
* **[14.10. Production RAG Architecture Checklist & Takeaways](#1410-rag-takeaways)**

---

## 1. Foundation Models & Environment Configuration (Section 14)

### 14.1. Foundation Model Serving Client & Authentication

#### Concept & Architecture
Databricks Foundation Model Serving provides fully managed, pay-per-token API endpoints hosting 
open-source LLMs (e.g., DBRX, LLaMA-3, Mixtral) and embedding models. These endpoints adhere to the 
standard OpenAI REST specification, enabling the standard `openai` Python SDK to communicate 
directly with Databricks without vendor lock-in.

#### Production Python Syntax
```python
import os
from openai import OpenAI

# 1. Retrieve workspace endpoint URL and session token dynamically
workspace_url = spark.conf.get("spark.databricks.workspaceUrl")
token = dbutils.notebook.entry_point.getDbutils().notebook().getContext().apiToken().get()

# 2. Configure OpenAI client targeting Databricks Foundation Model Serving
client = OpenAI(
    api_key=token,
    base_url=f"https://{workspace_url}/serving-endpoints"
)

# 3. Test connectivity against managed endpoint
response = client.chat.completions.create(
    model="databricks-meta-llama-3-1-70b-instruct",
    messages=[
        {"role": "system", "content": "You are an enterprise data engineering assistant."},
        {"role": "user", "content": "Explain Delta Lake Liquid Clustering in one concise sentence."}
    ],
    max_tokens=100,
    temperature=0.1
)

print("Model Response:", response.choices[0].message.content)
```

#### Production Decision Rules
* **No Hardcoded Tokens:** Never paste Personal Access Tokens (PAT) into notebook code; extract 
  tokens via runtime context or secret scopes (`dbutils.secrets.get()`).
* **Private Network Egress:** Model queries never leave the enterprise cloud boundary, ensuring 
  compliance with GDPR, HIPAA, and corporate data privacy standards.

---

### 14.2. Runtime Environment & Library Dependencies

#### Concept & Dynamic Installation
GenAI workloads require specialized vector search and parsing libraries. On standard Databricks 
Runtime (DBR), dependencies are installed into the active Python session using `%pip`.

#### Production Setup Syntax
```python
# Install core GenAI dependencies into notebook session
%pip install -q langchain==0.2.14 langchain-community==0.2.12 langchain-text-splitters==0.2.2 faiss-cpu==1.8.0 pypdf==4.3.1 openai==1.40.0 mlflow==2.15.1

# Restart Python kernel to refresh site-packages without clearing variables
dbutils.library.restartPython()
```

---

### 14.3. Document Ingestion via Unity Catalog Volumes

#### Concept & Storage Pattern
Unstructured enterprise files (PDF reports, technical manuals, architectural specifications) are 
stored in Unity Catalog Volumes. Volumes provide POSIX-compliant paths accessible directly via 
standard operating system file loaders.

#### Production Python Syntax
```python
from langchain_community.document_loaders import PyPDFLoader

# POSIX volume path pointing to enterprise documents
pdf_volume_path = "/Volumes/catalog_prod/raw_documents/manuals/architecture_guide.pdf"

# Load document pages into structured LangChain Document objects
loader = PyPDFLoader(pdf_volume_path)
raw_documents = loader.load()

print(f"Total pages successfully loaded: {len(raw_documents)}")
print(f"Page 1 Character Count: {len(raw_documents[0].page_content)}")
print(f"Page 1 Metadata: {raw_documents[0].metadata}")
```

---

### 14.4. Recursive Text Chunking Strategies

#### Mechanics & Context Retention
LLM context windows and embedding models perform best when documents are broken into dense, 
semantically cohesive segments. `RecursiveCharacterTextSplitter` attempts splits in order:
paragraphs (`\n\n`), newlines (`\n`), spaces (` `), and characters.

#### Production Python Syntax
```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

# Configure chunking with contextual boundary overlap
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,       # Target tokens/characters per segment
    chunk_overlap=50,     # Preserves context across chunk boundaries
    separators=["\n\n", "\n", ". ", " ", ""]
)

split_chunks = text_splitter.split_documents(raw_documents)
print(f"Document split into {len(split_chunks)} semantic chunks.")
```

#### Sizing Guidelines
| Content Type | Target Chunk Size | Recommended Overlap | Rationale |
| :--- | :--- | :--- | :--- |
| **Technical Manuals / DDL** | 300–500 chars | 50 chars | High precision; avoids mixing disparate technical steps |
| **Narrative / FAQ / Policies** | 800–1200 chars | 100–150 chars | Broad context needed to capture multi-sentence reasoning |
| **Source Code / SQL Scripts** | 500–800 chars | 80 chars | Preserves complete function bodies and CTE structures |

---

### 14.5. Dense Embeddings Generation (BGE-Large)

#### Mechanics & Semantic Projection
Embeddings convert text chunks into high-dimensional numerical vectors (1024 dimensions for 
BGE-Large). Chunks with similar semantic meaning cluster closely in vector space.

#### Production Python Syntax
```python
import numpy as np

def generate_embeddings(client, texts, model="databricks-bge-large-en"):
    """Generates dense vector embeddings using Databricks Model Serving."""
    response = client.embeddings.create(
        input=texts,
        model=model
    )
    # Extract floating-point vector arrays
    return np.array([item.embedding for item in response.data], dtype=np.float32)

# Generate embeddings for document chunks
chunk_texts = [doc.page_content for doc in split_chunks]
chunk_embeddings = generate_embeddings(client, chunk_texts)

print(f"Generated embeddings shape: {chunk_embeddings.shape}")  # (N_chunks, 1024)
```

---

### 14.6. High-Performance Vector Indexing (FAISS)

#### Mechanics & Cosine Inner-Product Equivalence
Meta FAISS (`IndexFlatIP`) computes fast inner-product (dot product) vector comparisons. 
By **normalizing all vectors to unit length (L2 norm = 1.0)** prior to insertion, the inner 
product becomes mathematically identical to **Cosine Similarity**:
$$\cos(\theta) = \frac{u \cdot v}{\|u\| \|v\|} = u \cdot v \quad (\text{when } \|u\| = \|v\| = 1)$$

#### Production Python Syntax
```python
import faiss

# 1. Normalize chunk vectors to unit L2 length
faiss.normalize_L2(chunk_embeddings)

# 2. Build in-memory Inner Product index (dimension = 1024)
embedding_dim = chunk_embeddings.shape[1]
index = faiss.IndexFlatIP(embedding_dim)
index.add(chunk_embeddings)

print(f"FAISS index built successfully containing {index.ntotal} vectors.")
```

---

### 14.7. End-to-End RAG Query & Inference Pipeline

#### Complete Retrieval & Generation Architecture
1. Ingest user query string.
2. Generate 1024-d query embedding vector via Foundation Model Serving.
3. Normalize query vector and query FAISS index for top-$k$ most similar chunks.
4. Construct grounded prompt injecting retrieved context into LLM system prompt.
5. Generate grounded response.

#### Production Python Implementation
```python
def answer_rag_query(query, client, index, chunks, top_k=3):
    # Step 1: Embed and normalize incoming query
    query_vector = generate_embeddings(client, [query])
    faiss.normalize_L2(query_vector)

    # Step 2: Semantic vector search for nearest chunks
    scores, indices = index.search(query_vector, top_k)
    retrieved_contexts = [chunks[i].page_content for i in indices[0]]
    combined_context = "\n\n---\n\n".join(retrieved_contexts)

    # Step 3: Grounded prompt template
    prompt_messages = [
        {
            "role": "system",
            "content": (
                "You are an enterprise technical expert. Answer the question using ONLY the "
                "provided context below. If the answer cannot be deduced from the context, "
                "reply: 'I do not have sufficient information in the knowledge base.'\n\n"
                f"CONTEXT:\n{combined_context}"
            )
        },
        {"role": "user", "content": query}
    ]

    # Step 4: Synthesize grounded response
    completion = client.chat.completions.create(
        model="databricks-meta-llama-3-1-70b-instruct",
        messages=prompt_messages,
        temperature=0.0
    )
    return completion.choices[0].message.content, scores[0]

# Execute query
answer, similarity_scores = answer_rag_query("What is the primary benefit of Liquid Clustering?", client, index, split_chunks)
print("Answer:\n", answer)
```

---

### 14.8. Enterprise Prompt Engineering (Few-Shot & CoT)

#### Few-Shot Prompting for Strict JSON Output
When downstream pipelines parse LLM output programmatically, zero-shot prompts often return extra prose or inconsistent keys. Providing 2–3 concrete input/output examples directly in the system prompt anchors the model to the exact JSON schema and field types you expect.
```python
few_shot_system_prompt = """You are a metadata extraction engine. Extract technical concepts into strict JSON.
Schema: {"technology": string, "category": string, "production_ready": boolean}

Example 1:
User: "We use Delta Lake for our lakehouse storage."
Assistant: {"technology": "Delta Lake", "category": "Storage", "production_ready": true}

Example 2:
User: "We are experimenting with DuckDB on worker nodes."
Assistant: {"technology": "DuckDB", "category": "Embedded Engine", "production_ready": false}
"""
```

#### Chain-of-Thought (CoT) Prompting
For complex diagnostic or architectural tasks, asking an LLM to jump straight to an answer increases reasoning errors. Breaking the system prompt into explicit step-by-step instructions forces the model to reason through intermediate facts before emitting its final recommendation.
```python
cot_system_prompt = """You are a senior data architect. When diagnosing a performance bottleneck:
1. First, think step-by-step through the Catalyst execution phases (Analysis, Logical, Physical).
2. Second, identify whether the issue is I/O-bound, shuffle-bound, or compute-bound.
3. Third, output your recommended remediation command inside a markdown code block.
"""
```

---

### 14.9. MLflow GenAI Experiment Tracking & Latency Telemetry

#### Telemetry & Evaluation Logging
Comparing RAG experiments by eyeball fails once you start tuning chunk sizes, embedding models, and `top_k` values together. Logging hyperparameters alongside latency and similarity scores in MLflow gives you a reproducible experiment ledger to pick the best-performing configuration before deployment.

#### Production Python Syntax
```python
import mlflow
import time

mlflow.set_experiment("/Shared/RAG_Architecture_Evaluations")

with mlflow.start_run(run_name="bge_large_llama3_70b_top3"):
    start_time = time.time()
    
    # Log hyperparameters
    mlflow.log_params({
        "embedding_model": "databricks-bge-large-en",
        "llm_model": "databricks-meta-llama-3-1-70b-instruct",
        "chunk_size": 500,
        "chunk_overlap": 50,
        "top_k": 3,
        "temperature": 0.0
    })
    
    # Run test evaluation
    answer, scores = answer_rag_query("What is Liquid Clustering?", client, index, split_chunks, top_k=3)
    duration = time.time() - start_time
    
    # Log performance metrics
    mlflow.log_metrics({
        "latency_seconds": duration,
        "top1_similarity_score": float(scores[0]),
        "mean_similarity_score": float(np.mean(scores))
    })
    print(f"Evaluation logged to MLflow run: {mlflow.active_run().info.run_id} ({duration:.2f}s)")
```

---

### 14.10. Production RAG Architecture Checklist & Takeaways

* **Zero-Temperature Generation:** Set `temperature=0.0` for technical document Q&A to eliminate 
  stochastic hallucinations.
* **Normalize Before Search:** Always call `faiss.normalize_L2()` prior to inner-product vector search.
* **Context Guardrails:** Explicitly instruct the model to state ignorance when retrieved context 
  does not contain sufficient evidence.

</details>


---

<details>
<summary><b>Syntax Appendix B: Transformers & LoRA Fine-Tuning (from repo2)</b></summary>

# Azure Databricks Playbook: 06 Transformers, PyTorch & LoRA Fine-Tuning
================================================================================

A comprehensive, production-grade reference guide for Hugging Face transformer inference, 
low-level PyTorch tensor operations, Zero-Shot Natural Language Inference (NLI) classification, 
and Parameter-Efficient Fine-Tuning (PEFT / LoRA) using Hugging Face Trainer in Azure Databricks.

---

### Section Index & Table of Contents

#### 1. Transformer Inference & PyTorch Tensors (Section 15)
* **[15.1. Hugging Face Pipeline Abstraction for High-Throughput Inference](#151-pipeline-inference)**
* **[15.2. Low-Level PyTorch Model Loading, Tokenization & Softmax Logits](#152-pytorch-tensor-inference)**
* **[15.3. Zero-Shot Multi-Class Classification via BART-MNLI](#153-zero-shot-classification)**

#### 2. Parameter-Efficient Fine-Tuning (PEFT / LoRA) (Section 15 Cont.)
* **[15.4. Environment Setup: PEFT, Datasets & Accelerate](#154-peft-environment-setup)**
* **[15.5. Domain Training Dataset Formatting & Tokenization](#155-training-dataset-preparation)**
* **[15.6. LoRA Adapter Architecture & Rank Decomposition Mathematical Theory](#156-lora-adapter-architecture)**
* **[15.7. Training Execution & Evaluation with Hugging Face Trainer](#157-training-execution)**
* **[15.8. PEFT Production Rules & Resource Footprint Benchmark](#158-peft-production-rules)**

---

## 1. Transformer Inference & PyTorch Tensors (Section 15)

### 15.1. Hugging Face Pipeline Abstraction for High-Throughput Inference

#### Concept & Operational Simplicity
The Hugging Face `pipeline()` abstraction encapsulates the entire deep learning workflow 
(raw string preprocessing, tokenization, forward tensor pass through transformer layers, and 
post-processing softmax) into a high-level Python function.

#### Production Python Syntax
```python
import torch
from transformers import pipeline

# Configure sentiment classification pipeline on CPU (-1) or GPU (0)
device = 0 if torch.cuda.is_available() else -1
classifier = pipeline(
    task="sentiment-analysis",
    model="distilbert-base-uncased-finetuned-sst-2-english",
    device=device
)

# Batch inference over enterprise data engineering feedback
inputs = [
    "Delta Lake Liquid Clustering drastically reduced query runtimes and eliminated small files.",
    "The streaming job crashed due to unhandled OOM errors and lack of memory backpressure."
]

results = classifier(inputs)
for text, res in zip(inputs, results):
    print(f"[{res['label']}] (Score: {res['score']:.4f}) -> {text[:60]}...")
```

---

### 15.2. Low-Level PyTorch Model Loading, Tokenization & Softmax Logits

#### Mechanics & Execution DAG
In custom production scoring microservices, direct PyTorch loading is required to optimize 
tensor batching, manipulate attention masks, and extract raw logit vectors before classification.

```
[ Raw String Input ] ──> AutoTokenizer ──> [ input_ids & attention_mask Tensors ]
                                                                │
                                                                ▼
                                                [ Transformer Forward Pass ]
                                                                │
                                                                ▼
                                                [ Raw Logits (Unnormalized) ]
                                                                │
                                                                ▼
                                                  torch.softmax(logits, dim=-1)
                                                                │
                                                                ▼
                                                [ Probabilities (Sum = 1.0) ]
```

#### Production PyTorch Syntax
```python
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

model_name = "distilbert-base-uncased-finetuned-sst-2-english"

# 1. Load tokenizer and sequence classification head explicitly
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name)
model.eval()  # Freeze layers into evaluation inference mode (disables dropout)

# 2. Tokenize text into PyTorch tensor batches
input_text = "Adaptive Query Execution dynamically coalesced 200 shuffle partitions."
inputs = tokenizer(
    input_text,
    return_tensors="pt",
    padding=True,
    truncation=True,
    max_length=128
)

# 3. Execute forward tensor pass with disabled gradient calculation (saves VRAM)
with torch.no_grad():
    outputs = model(**inputs)
    logits = outputs.logits

# 4. Convert unnormalized logits into normalized class probabilities
probabilities = torch.softmax(logits, dim=-1).squeeze().tolist()
id2label = model.config.id2label

for idx, prob in enumerate(probabilities):
    print(f"Class: {id2label[idx]:10s} | Probability: {prob:.4f}")
```

---

### 15.3. Zero-Shot Multi-Class Classification via BART-MNLI

#### Mechanics & Natural Language Inference (NLI)
Zero-Shot classification categorizes text into candidate labels without model training. 
It formulates the problem as **Premise-Hypothesis Entailment** using models trained on Natural 
Language Inference (`facebook/bart-large-mnli`).
* **Premise:** Input text (e.g. *"We need to optimize our cloud storage costs"*).
* **Hypothesis Template:** *"This text is about {candidate_label}"*.
* The model computes the entailment probability between premise and hypothesis.

#### Production Python Syntax
```python
from transformers import pipeline

# Load Zero-Shot NLI classifier
zero_shot_classifier = pipeline(
    task="zero-shot-classification",
    model="facebook/bart-large-mnli",
    device=0 if torch.cuda.is_available() else -1
)

sequence = "We migrated our tables from Hive partitionBy to Liquid Clustering to solve data skew."
candidate_labels = ["Cloud Storage & Layout", "Compute & Clusters", "Security & IAM", "Networking"]

prediction = zero_shot_classifier(
    sequence,
    candidate_labels,
    multi_label=False  # Mutual exclusivity across candidate labels
)

print(f"Top Category: {prediction['labels'][0]} (Confidence: {prediction['scores'][0]:.4f})")
```

---

## 2. Parameter-Efficient Fine-Tuning (PEFT / LoRA) (Section 15 Cont.)

### 15.4. Environment Setup: PEFT, Datasets & Accelerate

#### Package Installation
Fine-tuning open-source models on Databricks clusters requires the Hugging Face `peft`, `datasets`, 
and `accelerate` libraries.

```python
# Install PEFT framework into notebook runtime
%pip install -q peft==0.12.0 datasets==2.20.0 accelerate==0.33.0
dbutils.library.restartPython()
```

---

### 15.5. Domain Training Dataset Formatting & Tokenization

#### Mechanics & Dataset Arrow Structuring
Fine-tuning requires domain text samples paired with discrete numerical labels (`label: 0, 1, 2`). 
Hugging Face `Dataset` structures data in memory using Apache Arrow tables.

#### Production Python Syntax
```python
from datasets import Dataset
from transformers import AutoTokenizer

# 1. Define enterprise labeled training data
raw_data = {
    "text": [
        "Dynamic partition pruning skips folders in ADLS storage during Delta reads.",
        "Liquid Clustering uses Hilbert space-filling curves to avoid partition skew.",
        "Adaptive Query Execution changes SortMergeJoin to BroadcastHashJoin dynamically.",
        "Photon vectorized C++ execution engine optimizes SQL CPU pipeline scans.",
        "Unity Catalog grants fine-grained column masks using dynamic SQL views.",
        "Secret scopes backed by Azure Key Vault prevent token credential exposure."
    ],
    "label": [0, 0, 1, 1, 2, 2]  # 0: Storage, 1: Compute, 2: Security
}

raw_dataset = Dataset.from_dict(raw_data)

# 2. Tokenize training dataset with padding and truncation
tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")

def preprocess_function(examples):
    return tokenizer(examples["text"], padding="max_length", truncation=True, max_length=64)

tokenized_dataset = raw_dataset.map(preprocess_function, batched=True)
split_dataset = tokenized_dataset.train_test_split(test_size=0.33, seed=42)
print("Training Dataset:", split_dataset["train"])
```

---

### 15.6. LoRA Adapter Architecture & Rank Decomposition Mathematical Theory

#### Mathematical Theory of Low-Rank Adaptation (LoRA)
Full fine-tuning updates all weights $W_0 \in \mathbb{R}^{d \times k}$ of a pre-trained model:
$$W = W_0 + \Delta W$$
This requires massive GPU VRAM to store optimizer states (AdamW tracks 1st and 2nd momentum states 
for all parameters).

LoRA freezes the base pre-trained weight matrix $W_0$ and decomposes the weight update $\Delta W$ 
into two low-rank matrices:
$$\Delta W = B \cdot A$$
where $B \in \mathbb{R}^{d \times r}$ and $A \in \mathbb{R}^{r \times k}$, with rank $r \ll \min(d, k)$.

```
                      +-------------------+
                      |   Pre-trained W0  |  (Frozen: No gradients)
                      |   (d x k matrix)  |
                      +-------------------+
                                │
   Input x ───┬─────────────────┴───────────────── (+) ───> Output h
              │                                    │
              │     +-----------------------+      │
              └───> | Matrix A (r x k)      | ─────┘
                    | (Gaussian init)       |
                    +-----------------------+
                                │
                    +-----------------------+
                    | Matrix B (d x r)      |  (Trainable adapters: r << d)
                    | (Zero init)           |
                    +-----------------------+
```

#### Scaling Factor
The forward pass scales adapter outputs by $\frac{\alpha}{r}$:
$$h = W_0 x + \frac{\alpha}{r} (B A x)$$
where $\alpha$ is a constant scaling hyperparameter. Setting $\alpha = 2r$ or $4r$ ensures numerical stability.

#### Production Python Syntax
```python
from peft import LoraConfig, TaskType, get_peft_model
from transformers import AutoModelForSequenceClassification

# 1. Base model initialization
base_model = AutoModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased",
    num_labels=3,
    id2label={0: "Storage", 1: "Compute", 2: "Security"},
    label2id={"Storage": 0, "Compute": 1, "Security": 2}
)

# 2. Configure LoRA adapter hyperparameters
peft_config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    r=8,                                       # Rank dimension (r << 768)
    lora_alpha=32,                             # Scaling factor (multiplier = alpha/r = 4.0)
    lora_dropout=0.1,                          # Dropout regularization on adapter layers
    target_modules=["q_lin", "v_lin"],         # Inject adapters into Query & Value projections
    bias="none"
)

# 3. Wrap base model into PEFT adapter container
peft_model = get_peft_model(base_model, peft_config)
peft_model.print_trainable_parameters()
# Output: trainable params: 149,763 || all params: 67,105,539 || trainable%: 0.2232%
```

---

### 15.7. Training Execution & Evaluation with Hugging Face Trainer

#### Trainer Execution Lifecycle
Hugging Face `Trainer` orchestrates batching, gradient clipping, forward passes, cross-entropy loss computation, backpropagation over the trainable adapter matrices, and epoch-end evaluation. Calling `save_pretrained()` writes only the lightweight LoRA adapter weights (<15 MB) instead of duplicating the entire base model, keeping checkpoint storage cheap and fast to swap at serving time.

#### Production Python Syntax
```python
import numpy as np
import evaluate
from transformers import TrainingArguments, Trainer

# Evaluation metric function
accuracy_metric = evaluate.load("accuracy")

def compute_metrics(eval_pred):
    predictions, labels = eval_pred
    preds = np.argmax(predictions, axis=1)
    return accuracy_metric.compute(predictions=preds, references=labels)

# Configure training arguments
training_args = TrainingArguments(
    output_dir="/tmp/practice/lora_checkpoints",
    learning_rate=3e-4,
    per_device_train_batch_size=2,
    per_device_eval_batch_size=2,
    num_train_epochs=5,
    weight_decay=0.01,
    evaluation_strategy="epoch",
    save_strategy="epoch",
    logging_steps=1,
    load_best_model_at_end=True,
    report_to="none"
)

# Instantiate Trainer and begin training loop
trainer = Trainer(
    model=peft_model,
    args=training_args,
    train_dataset=split_dataset["train"],
    eval_dataset=split_dataset["test"],
    tokenizer=tokenizer,
    compute_metrics=compute_metrics
)

trainer.train()

# Save lightweight LoRA adapter weights (<15 MB) to Unity Catalog Volume
peft_model.save_pretrained("/Volumes/catalog_prod/models/lora_distilbert_classifier")
print("LoRA adapter weights saved successfully.")
```

---

### 15.8. PEFT Production Rules & Resource Footprint Benchmark

#### Resource Footprint Comparison
| Metric | Full Fine-Tuning | LoRA Fine-Tuning ($r=8$) | QLoRA (4-bit + LoRA) |
| :--- | :--- | :--- | :--- |
| **Trainable Parameters** | 100% (e.g., 7 Billion) | **0.1% to 0.5%** (~20M) | **0.1% to 0.5%** (~20M) |
| **GPU Memory (7B Model)**| 56 GB to 80 GB (A100) | **16 GB to 24 GB** (A10G) | **< 10 GB** (T4 / RTX 4090) |
| **Storage Checkpoint Size** | 14 GB to 28 GB per epoch | **< 50 MB** per adapter | **< 50 MB** per adapter |
| **Catastrophic Forgetting**| High risk | Virtually eliminated | Virtually eliminated |

#### Production Decision Rules
* **Rank Sizing:** For classification, set $r=8$; for complex generative reasoning or coding, set $r=16$ or $r=32$.
* **Target Modules:** Always target attention query and value projection matrices (`q_proj`, `v_proj`).
* **Adapter Hot-Swapping:** Deploy a single shared base model on a Model Serving endpoint and load 
  multiple tenant-specific LoRA adapters dynamically at runtime based on incoming request headers.

</details>


---

<details>
<summary><b>Syntax Appendix C: Multi-Agent ReAct & Model Serving (from repo2)</b></summary>

# Azure Databricks Playbook: 07 Multi-Agent Systems & Model Serving
================================================================================

A comprehensive, production-grade reference guide for building autonomous multi-agent AI systems, 
packaging custom models via MLflow PyFunc (`PythonModel`), registering governed model assets in 
Unity Catalog, and deploying Serverless Model Serving endpoints with scale-to-zero and Delta 
inference auto-capture tables in Azure Databricks.

---

### Section Index & Table of Contents

#### 1. Multi-Agent Systems & Autonomous Orchestration (Section 16)
* **[16.1. Multi-Agent Tool Registry Pattern](#161-tool-registry-pattern)**
* **[16.2. LLM Router Agent & Autonomous Tool Selection](#162-router-agent-orchestration)**
* **[16.3. Closed-Loop Multi-Agent Execution & Context Assembly](#163-multi-agent-pipeline-dispatch)**

#### 2. MLflow PyFunc Packaging & Unity Catalog Governance (Section 16 Cont.)
* **[16.4. Custom MLflow PyFunc Model Class Definition](#164-mlflow-pyfunc-definition)**
* **[16.5. Model Artifact Logging & Unity Catalog Registration](#165-model-logging-unity-catalog)**
* **[16.6. Databricks Model Serving Endpoint Declarative Configuration](#166-model-serving-configuration)**
* **[16.7. Low-Latency REST & Databricks SDK Endpoint Invocation](#167-endpoint-invocation-patterns)**
* **[16.8. Enterprise Multi-Agent & Serving Production Checklist](#168-production-summary)**

---

## 1. Multi-Agent Systems & Autonomous Orchestration (Section 16)

### 16.1. Multi-Agent Tool Registry Pattern

#### Architectural Pattern & Separation of Concerns
In multi-agent systems, hardcoding conditional `if/else` logic to call tools leads to brittle 
codebases that fail to scale. The **Tool Registry Pattern** decouples specialized functions 
(vector search, SQL analytics, web search, code execution) into a centralized dictionary containing 
function references and JSON schema metadata.

#### Production Python Syntax
```python
import os
import json

# Define specialized domain tool functions
def tool_vector_search(query: str) -> str:
    """Performs semantic similarity search across enterprise documentation."""
    # In production: invokes Vector Search index or FAISS
    return f"[VectorSearch Result]: Retrieved documentation matching '{query}' with high cosine similarity."

def tool_sql_analytics(query: str) -> str:
    """Executes analytical aggregation queries against Unity Catalog Gold tables."""
    # In production: runs spark.sql or Databricks SQL Statement Execution API
    return f"[SQLAnalytics Result]: Total orders = 145,200 | Total Revenue = $12.4M for query '{query}'."

def tool_general_knowledge(query: str) -> str:
    """Fallback tool using general foundation LLM reasoning."""
    return f"[GeneralKnowledge Result]: Provided standard reasoning for '{query}'."

# Centralized Tool Registry with JSON schema metadata
TOOL_REGISTRY = {
    "vector_search": {
        "function": tool_vector_search,
        "description": "Search enterprise architecture manuals, PDFs, and technical specifications.",
        "parameters": {"query": "string search terms"}
    },
    "sql_analytics": {
        "function": tool_sql_analytics,
        "description": "Query structured business metrics, order counts, revenue, and KPIs from Gold tables.",
        "parameters": {"query": "natural language question about numbers/KPIs"}
    },
    "general_knowledge": {
        "function": tool_general_knowledge,
        "description": "General concepts, definitions, and technical syntax explanations.",
        "parameters": {"query": "general technical concept"}
    }
}
```

---

### 16.2. LLM Router Agent & Autonomous Tool Selection

#### Mechanics & Deterministic Tool Routing
The Router Agent analyzes user intent and dynamically outputs a structured JSON decision payload 
specifying the target tool name and argument. Zero-temperature generation guarantees deterministic 
routing.

#### Production Python Syntax
```python
from openai import OpenAI

def route_query_to_tool(user_query: str, client: OpenAI, tool_registry: dict) -> dict:
    """Uses LLM reasoning to determine the optimal tool from the registry."""
    tool_descriptions = "\n".join([
        f"- {name}: {meta['description']} (Params: {json.dumps(meta['parameters'])})"
        for name, meta in tool_registry.items()
    ])

    router_system_prompt = f"""You are an autonomous query router agent.
Given a user query, select EXACTLY ONE tool from the registry below.
Respond ONLY with a valid JSON object matching this schema:
{{"selected_tool": "<tool_name>", "tool_input": "<extracted_argument>"}}

AVAILABLE TOOLS:
{tool_descriptions}
"""

    response = client.chat.completions.create(
        model="databricks-meta-llama-3-1-70b-instruct",
        messages=[
            {"role": "system", "content": router_system_prompt},
            {"role": "user", "content": user_query}
        ],
        temperature=0.0
    )

    try:
        decision = json.loads(response.choices[0].message.content.strip())
        if decision.get("selected_tool") not in tool_registry:
            decision["selected_tool"] = "general_knowledge"
        return decision
    except Exception:
        # Graceful fallback to general knowledge upon parsing error
        return {"selected_tool": "general_knowledge", "tool_input": user_query}
```

---

### 16.3. Closed-Loop Multi-Agent Execution & Context Assembly

#### Orchestration Pipeline Loop
```
[ User Query ] ──> [ Router Agent ] ──> Selects tool: 'sql_analytics'
                                              │
                                              ▼
                             [ Tool Execution: tool_sql_analytics() ]
                                              │
                                              ▼
                                   [ Context Assembly ]
                                              │
                                              ▼
                             [ Synthesis Agent (LLM Generation) ]
                                              │
                                              ▼
                                 [ Final Grounded Response ]
```

#### Production Python Implementation
```python
def execute_multiagent_pipeline(user_query: str, client: OpenAI, tool_registry: dict) -> str:
    """Executes closed-loop multi-agent flow: Route -> Execute Tool -> Synthesize Answer."""
    # Step 1: Autonomous routing
    routing_decision = route_query_to_tool(user_query, client, tool_registry)
    tool_name = routing_decision["selected_tool"]
    tool_input = routing_decision["tool_input"]

    print(f"[Router Agent]: Dispatched to '{tool_name}' with input: '{tool_input}'")

    # Step 2: Tool execution
    tool_fn = tool_registry[tool_name]["function"]
    tool_output = tool_fn(tool_input)

    # Step 3: Synthesis agent integrates tool evidence into final response
    synthesis_prompt = f"""You are an enterprise AI assistant.
Answer the user's question using the specialized tool output provided below.
Be concise, accurate, and professional.

TOOL USED: {tool_name}
TOOL OUTPUT: {tool_output}
"""

    synthesis_response = client.chat.completions.create(
        model="databricks-meta-llama-3-1-70b-instruct",
        messages=[
            {"role": "system", "content": synthesis_prompt},
            {"role": "user", "content": user_query}
        ],
        temperature=0.1
    )
    return synthesis_response.choices[0].message.content
```

---

## 2. MLflow PyFunc Packaging & Unity Catalog Governance (Section 16 Cont.)

### 16.4. Custom MLflow PyFunc Model Class Definition

#### Architecture & PythonModel Subclassing
Deploying custom multi-step AI pipelines (combining vector indexes, prompt templates, and OpenAI 
clients) onto Databricks Model Serving requires wrapping the logic into a standard 
`mlflow.pyfunc.PythonModel`.

```
+-----------------------------------------------------------------------------------------+
|                              MLFLOW PYFUNC WRAPPER                                      |
|                                                                                         |
|  class RAGAgentModel(mlflow.pyfunc.PythonModel):                                        |
|    def load_context(self, context):                                                     |
|      - Unpickles FAISS vector index from context.artifacts['faiss_index']                |
|      - Initializes Databricks OpenAI client using environment variables                 |
|                                                                                         |
|    def predict(self, context, model_input, params=None):                                |
|      - Receives pandas DataFrame with input queries                                     |
|      - Dispatches through multi-agent tool pipeline                                     |
|      - Returns pandas DataFrame containing predictions                                  |
+-----------------------------------------------------------------------------------------+
```

#### Production Python Implementation
```python
import mlflow.pyfunc
import pandas as pd
from openai import OpenAI

class EnterpriseMultiAgentModel(mlflow.pyfunc.PythonModel):
    """Custom MLflow model packaging multi-agent routing and inference."""

    def load_context(self, context):
        """Executed once during container startup; loads artifacts and client."""
        import os
        workspace_url = os.environ.get("DATABRICKS_HOST", "")
        token = os.environ.get("DATABRICKS_TOKEN", "")
        
        self.client = OpenAI(
            api_key=token,
            base_url=f"https://{workspace_url}/serving-endpoints" if workspace_url else None
        )

    def predict(self, context, model_input, params=None):
        """Scoring function handling incoming JSON/DataFrame request batches."""
        if isinstance(model_input, pd.DataFrame):
            queries = model_input.iloc[:, 0].tolist()
        elif isinstance(model_input, list):
            queries = model_input
        else:
            queries = [str(model_input)]

        results = []
        for q in queries:
            # Simulate or execute multi-agent dispatch
            resp = f"Enterprise Agent Processed: {q}"
            results.append(resp)

        return pd.DataFrame({"response": results})
```

---

### 16.5. Model Artifact Logging & Unity Catalog Registration

#### Governance & 3-Level Namespace Registration
MLflow logs model artifacts, conda environment definitions, and signatures directly into Unity 
Catalog under `catalog.schema.registered_model_name`.

#### Production Python Syntax
```python
import mlflow
from mlflow.models.signature import infer_signature
import pandas as pd

# Define input/output schema contract
sample_input = pd.DataFrame({"query": ["What was Q3 revenue for EMEA?"]})
sample_output = pd.DataFrame({"response": ["EMEA Q3 revenue was $4.2M."]})
signature = infer_signature(sample_input, sample_output)

# Specify Python runtime dependencies
conda_env = {
    "channels": ["defaults", "conda-forge"],
    "dependencies": [
        "python=3.10.12",
        "pip",
        {
            "pip": [
                "mlflow==2.15.1",
                "openai==1.40.0",
                "pandas==2.2.2",
                "faiss-cpu==1.8.0"
            ]
        }
    ]
}

# Unity Catalog registered model target
registered_model_name = "catalog_prod.ai_models.enterprise_multiagent_service"

with mlflow.start_run(run_name="multiagent_pyfunc_packaging"):
    model_info = mlflow.pyfunc.log_model(
        artifact_path="multiagent_agent",
        python_model=EnterpriseMultiAgentModel(),
        conda_env=conda_env,
        signature=signature,
        registered_model_name=registered_model_name
    )
    print(f"Model logged and registered in Unity Catalog: {registered_model_name}")
```

---

### 16.6. Databricks Model Serving Endpoint Declarative Configuration

#### Serverless Endpoint Features
* **Auto-Scaling Compute:** Dynamically provisions CPU/GPU worker instances based on real-time QPS.
* **Scale-to-Zero:** Scales down to zero instances during idle periods, eliminating idle compute costs.
* **Delta Auto-Capture:** Automatically logs all incoming request payloads, outputs, and latencies 
  into a managed Delta Lake table (`<endpoint_name>_payload`) for auditing, compliance, and drift detection.

#### Declarative REST Endpoint JSON Configuration
```json
{
  "name": "enterprise-multiagent-endpoint",
  "config": {
    "served_entities": [
      {
        "name": "multiagent-prod-v1",
        "entity_name": "catalog_prod.ai_models.enterprise_multiagent_service",
        "entity_version": "1",
        "workload_size": "Small",
        "scale_to_zero_enabled": true,
        "environment_vars": {
          "DATABRICKS_HOST": "{{secrets/akv-prod/workspace-host}}",
          "DATABRICKS_TOKEN": "{{secrets/akv-prod/serving-token}}"
        }
      }
    ],
    "auto_capture_config": {
      "catalog_name": "catalog_prod",
      "schema_name": "ai_telemetry",
      "table_name_prefix": "multiagent_serving"
    }
  }
}
```

---

### 16.7. Low-Latency REST & Databricks SDK Endpoint Invocation

#### Databricks Python SDK Deployment & Scoring
The Databricks SDK lets you provision, update, and test Model Serving endpoints directly from CI/CD scripts or notebooks without hand-crafting REST requests. `create_and_wait()` blocks until the endpoint container is healthy, and `scale_to_zero_enabled=True` drops idle compute costs to zero at the trade-off of a cold-start delay on the first request.
```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import EndpointCoreConfigInput, ServedEntityInput

w = WorkspaceClient()

# 1. Create or update serving endpoint programmatically
endpoint = w.serving_endpoints.create_and_wait(
    name="enterprise-multiagent-endpoint",
    config=EndpointCoreConfigInput(
        served_entities=[
            ServedEntityInput(
                entity_name="catalog_prod.ai_models.enterprise_multiagent_service",
                entity_version="1",
                workload_size="Small",
                scale_to_zero_enabled=True
            )
        ]
    )
)
print("Endpoint status:", endpoint.state.ready)

# 2. Invoke endpoint using Python SDK
response = w.serving_endpoints.query(
    name="enterprise-multiagent-endpoint",
    dataframe_records=[{"query": "What is the status of cluster jobs?"}]
)
print("Inference Result:", response.predictions)
```

#### Raw HTTP REST Invocations
External apps, microservices, and non-Python clients invoke deployed endpoints over HTTPS using a bearer token and a JSON payload wrapped in `dataframe_records`. Always keep the payload schema aligned with the MLflow model signature logged at registration time to avoid 400 serialization errors.
```bash
curl -X POST https://<workspace-url>/serving-endpoints/enterprise-multiagent-endpoint/invocations \
  -H "Authorization: Bearer <dapi-token>" \
  -H "Content-Type: application/json" \
  -d '{"dataframe_records": [{"query": "What was total revenue in Q4?"}]}'
```

---

### 16.8. Enterprise Multi-Agent & Serving Production Checklist

* **Decouple Agent Tooling:** Centralize all tool definitions in a registry to allow dynamic updates.
* **Enable Scale-to-Zero:** Configure `scale_to_zero_enabled=True` on non-latency-critical endpoints 
  to eliminate idle cloud spend.
* **Audit Inference Streams:** Enable `auto_capture_config` to continuously monitor prediction drift 
  and log compliance audits in Delta Lake.

</details>


---

<details>
<summary><b>Syntax Appendix D: MLOps, Feature Store & Drift Governance (from repo2)</b></summary>

# 09. Azure Databricks MLOps, Feature Store & AI Governance

A production-grade guide covering **Feature Engineering Pipelines**, **Delta Lake Time Travel for ML Datasets**,
**Databricks Feature Store**, **Incremental RAG Vector Indexing**, **Model Serving Endpoints**, **Automated Drift
Detection**, and **Enterprise Responsible AI Guardrails**.

---

## INDEX

### 1. Feature Engineering Pipelines (Batch vs Streaming)
- 1.1 PySpark batch feature computation (time-window aggregations)
- 1.2 Structured Streaming real-time feature pipelines
- 1.3 Databricks Feature Store integration (`FeatureEngineeringClient`)

### 2. Dataset Versioning & Reproducibility (Delta Time Travel)
- 2.1 Delta Lake history auditing (`DESCRIBE HISTORY`)
- 2.2 Deterministic dataset loading via `VERSION AS OF` and `TIMESTAMP AS OF`
- 2.3 MLflow Dataset tracking (`mlflow.data.from_spark`)
- 2.4 Stratified time-series train/validation/test splitting

### 3. Synthetic Data Generation for Pipeline Stress Testing
- 3.1 Rule-based parameterized event synthesis (class imbalance simulation)
- 3.2 LLM-driven incident description generation with structured outputs

### 4. Incremental RAG Vector Indexing Pipelines
- 4.1 Auto Loader continuous ingestion of incident runbooks
- 4.2 Document chunking and embedding generation via Foundation Models
- 4.3 Delta Sync Vector Search index creation and freshness scheduling

### 5. Production Model Deployment & Real-Time Serving
- 5.1 MLflow Model Registry alias tagging (`challenger` vs `champion`)
- 5.2 Real-time Model Serving endpoint configuration with traffic splitting
- 5.3 Low-latency REST invocation and client-side error handling

### 6. Automated Monitoring, Observability & Drift Detection
- 6.1 Baseline vs Production feature distribution auditing (PSI calculation)
- 6.2 Concept drift tracking and automated retraining triggers
- 6.3 Databricks Lakehouse Monitoring for ML tables

### 7. Governance, Model Cards & Responsible AI Guardrails
- 7.1 Automated Model Card metadata compilation
- 7.2 AI Decision Audit Logger in Delta Lake (immutable compliance trail)
- 7.3 Adversarial red-teaming checks and PII sanitization pre-inference
- 7.4 Summary Cheatsheet & Problem-to-Pattern Lookup Table

---

## 1. Feature Engineering Pipelines (Batch vs Streaming)

Machine learning models require clean, aggregated feature vectors rather than raw event streams. A robust feature
store decouples feature computation from model training and serving, eliminating training-serving skew.

### 1.1 PySpark Batch Feature Pipeline

Batch feature pipelines run on scheduled intervals (hourly or daily) over Delta Lake silver tables to compute
historical rolling aggregations (e.g. login attempt velocity, failed authentication ratios).

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

# Read clean security authentication events from Silver Delta table
silver_events = spark.table("security_lake.silver.auth_events")

# Define rolling 24-hour and 7-day feature windows per user
feature_df = (
    silver_events
    .groupBy("user_id", F.window("event_timestamp", "1 day", "1 hour"))
    .agg(
        F.count("event_id").alias("login_count_24h"),
        F.sum(F.when(F.col("status") == "FAILED", 1).otherwise(0)).alias("failed_logins_24h"),
        F.countDistinct("source_ip").alias("distinct_ips_24h"),
        F.countDistinct("device_id").alias("distinct_devices_24h"),
        F.max("risk_score").alias("max_observed_risk_24h"),
        F.avg("session_duration_sec").alias("avg_session_duration_24h")
    )
    .withColumn(
        "failed_ratio_24h",
        F.when(F.col("login_count_24h") > 0, F.col("failed_logins_24h") / F.col("login_count_24h"))
        .otherwise(0.0)
    )
    .withColumn("feature_timestamp", F.current_timestamp())
    .select("user_id", "feature_timestamp", "login_count_24h", "failed_ratio_24h", "distinct_ips_24h")
)

# Write to batch feature store Delta table with liquid clustering
(
    feature_df.write
    .format("delta")
    .mode("append")
    .clusterBy("user_id")
    .saveAsTable("security_lake.features.user_security_features_daily")
)
```

### 1.2 Structured Streaming Real-Time Feature Pipeline

For real-time risk scoring (e.g., blocking an active credential-stuffing attack), features must be computed with
sub-second or sub-minute latency over Event Hubs or Kafka message streams.

```python
# Stream raw telemetry from Event Hubs / Kafka
stream_df = (
    spark.readStream
    .format("delta")
    .table("security_lake.bronze.stream_auth_telemetry")
)

# Apply 10-minute sliding window with 5-minute watermark for late-arriving events
realtime_features = (
    stream_df
    .withWatermark("event_timestamp", "5 minutes")
    .groupBy(
        "user_id",
        F.window("event_timestamp", "10 minutes", "1 minute")
    )
    .agg(
        F.count("event_id").alias("attempt_count_10m"),
        F.sum(F.when(F.col("status") == "FAILED", 1).otherwise(0)).alias("failed_attempts_10m"),
        F.countDistinct("country_code").alias("distinct_countries_10m")
    )
    .select(
        "user_id",
        F.col("window.end").alias("as_of_time"),
        "attempt_count_10m",
        "failed_attempts_10m",
        "distinct_countries_10m"
    )
)

# Sink to low-latency online Delta table or Cosmos DB / Redis store
query = (
    realtime_features.writeStream
    .format("delta")
    .outputMode("update")
    .option("checkpointLocation", "abfss://checkpoints@adls.dfs.core.windows.net/ml_features/online_auth")
    .table("security_lake.features.online_auth_features")
)
```

### 1.3 Databricks Feature Store Integration (`FeatureEngineeringClient`)

Databricks Feature Engineering in Unity Catalog automatically tracks feature lineage from raw tables to model
artifacts, enabling point-in-time correct lookups during offline training and online scoring.

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()

# Create feature table in Unity Catalog
fe.create_table(
    name="security_lake.features.user_threat_features",
    primary_keys=["user_id"],
    timeseries_columns=["feature_timestamp"],
    schema=feature_df.schema,
    description="Rolling 24h behavioral and authentication risk metrics per corporate user"
)

# Write features into the registered feature table
fe.write_table(
    name="security_lake.features.user_threat_features",
    df=feature_df,
    mode="merge"
)
```

---

## 2. Dataset Versioning & Reproducibility (Delta Time Travel)

In regulated enterprise environments, any deployed model must be 100% reproducible. If an audit questions an alert
decision made six months ago, data engineers must reconstruct the exact training dataset as it existed at that moment.

### 2.1 Delta Lake History Auditing

Before reproducing an older ML training run, you need to know which exact Delta commit version existed at that time. `DeltaTable.history()` returns an audit table of commit versions, timestamps, operations, and row metrics so you can pinpoint the right snapshot before loading data.

```python
from delta.tables import DeltaTable

delta_table = DeltaTable.forName(spark, "security_lake.features.user_threat_features")
history_df = delta_table.history(20)

# Display transaction history with timestamps, commit users, and operation metrics
history_df.select("version", "timestamp", "operation", "operationMetrics").show(truncate=False)
```

### 2.2 Deterministic Dataset Loading via Time Travel

Training datasets drift as new rows arrive and old rows get corrected, which breaks experiment reproducibility. Passing `versionAsOf` or `timestampAsOf` reads an immutable historical snapshot of the Delta table as long as `VACUUM` has not purged those older Parquet files.

```python
# Load exact dataset by version number
train_dataset_v4 = (
    spark.read
    .format("delta")
    .option("versionAsOf", 4)
    .table("security_lake.features.user_threat_features")
)

# Load exact dataset by historical timestamp
train_dataset_ts = (
    spark.read
    .format("delta")
    .option("timestampAsOf", "2026-10-15 00:00:00")
    .table("security_lake.features.user_threat_features")
)

print(f"Row count at Version 4: {train_dataset_v4.count():,}")
```

### 2.3 MLflow Dataset Tracking (`mlflow.data.from_spark`)

Logging training datasets directly into MLflow links every model run to its exact input Delta table name, schema, and version number. That removes guesswork during audits and makes it trivial to trace why a retrained model changed behavior.

```python
import mlflow
import mlflow.data
from mlflow.data.spark_dataset import SparkDataset

# Convert PySpark DataFrame to MLflow Spark Dataset object
mlflow_dataset: SparkDataset = mlflow.data.from_spark(
    train_dataset_v4,
    table_name="security_lake.features.user_threat_features",
    version="4"
)

with mlflow.start_run(run_name="xgboost_threat_classifier_v4"):
    # Log dataset metadata to MLflow run artifacts
    mlflow.log_input(mlflow_dataset, context="training")
    
    # Log model hyperparameters
    mlflow.log_params({
        "max_depth": 6,
        "n_estimators": 250,
        "learning_rate": 0.05,
        "delta_version": 4
    })
```

### 2.4 Stratified Time-Series Train/Validation/Test Split

Standard random splitting leaks temporal future data into past predictions. Time-series data requires chronological
window partitioning, combined with stratification for highly imbalanced threat labels.

```python
# Split chronologically by event timestamp to avoid temporal leakage
train_df = feature_df.filter(F.col("feature_timestamp") < "2026-09-01")
val_df   = feature_df.filter((F.col("feature_timestamp") >= "2026-09-01") & (F.col("feature_timestamp") < "2026-10-01"))
test_df  = feature_df.filter(F.col("feature_timestamp") >= "2026-10-01")

print(f"Train: {train_df.count():,} | Val: {val_df.count():,} | Test: {test_df.count():,}")
```

---

## 3. Synthetic Data Generation for Pipeline Stress Testing

Enterprise security datasets exhibit severe class imbalance (e.g. 99.98% benign events, 0.02% critical security
incidents). Data engineers generate synthetic edge cases to stress-test pipeline scaling and train robust detectors.

### 3.1 Rule-Based Parameterized Event Synthesis

Real security datasets are heavily skewed toward benign events, making it hard to stress-test pipelines or test alerting rules against rare attacks. This generator produces reproducible labeled telemetry with a tunable `anomaly_rate` and controlled IP/status distributions using a fixed NumPy seed.

```python
import numpy as np
import pandas as pd
from datetime import datetime, timedelta

def generate_synthetic_auth_events(num_records=100000, anomaly_rate=0.01):
    np.random.seed(42)
    user_ids = [f"USR_{i:05d}" for i in range(1000)]
    ip_pool = [f"192.168.1.{i}" for i in range(1, 255)] + [f"10.0.0.{i}" for i in range(1, 100)]
    suspicious_ips = ["203.0.113.195", "198.51.100.42", "192.0.2.1"]
    
    records = []
    base_time = datetime(2026, 11, 1, 0, 0, 0)
    
    for i in range(num_records):
        is_anomaly = np.random.rand() < anomaly_rate
        records.append({
            "event_id": f"EVT_{i:08d}",
            "user_id": np.random.choice(user_ids),
            "event_timestamp": base_time + timedelta(seconds=int(np.random.randint(0, 86400 * 7))),
            "source_ip": np.random.choice(suspicious_ips if is_anomaly else ip_pool),
            "status": "FAILED" if is_anomaly and np.random.rand() < 0.85 else "SUCCESS",
            "risk_score": float(np.random.uniform(75, 100) if is_anomaly else np.random.uniform(0, 30)),
            "is_threat": 1 if is_anomaly else 0
        })
    return pd.DataFrame(records)

synthetic_pd = generate_synthetic_auth_events(50000)
synthetic_spark = spark.createDataFrame(synthetic_pd)
synthetic_spark.write.mode("overwrite").saveAsTable("security_lake.testing.synthetic_auth_telemetry")
```

### 3.2 LLM-Driven Incident Description Synthesis (Pydantic Output)

Rule-based generators create realistic numbers, but text fields for SIEM or RAG testing still need believable log narratives. Pairing Gemini's `response_schema` with a Pydantic model forces the LLM to return strictly typed JSON objects that match your target table schema without regex cleanup.

```python
from google import genai
from google.genai import types
from pydantic import BaseModel, Field

class SecurityIncidentSample(BaseModel):
    title: str = Field(description="Short incident title")
    attack_vector: str = Field(description="MITRE ATT&CK technique e.g. T1110 Brute Force")
    raw_log_summary: str = Field(description="Simulated syslog payload")
    severity: str = Field(description="LOW, MEDIUM, HIGH, CRITICAL")

client = genai.Client()
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Generate 3 realistic cloud security telemetry incident descriptions for SIEM testing.",
    config=types.GenerateContentConfig(
        response_mime_type="application/json",
        response_schema=list[SecurityIncidentSample],
        temperature=0.7
    )
)
print(response.text)
```

---

## 4. Incremental RAG Vector Indexing Pipelines

Production RAG systems require continuous knowledge ingestion. When security teams update standard operating
procedures (SOPs) or publish new zero-day advisories, the vector index must synchronize automatically.

### 4.1 Auto Loader Continuous Ingestion

Manually tracking which PDFs or Markdown runbooks have already been indexed leads to missed updates and duplicate embeddings. Auto Loader (`cloudFiles`) with `binaryFile` format incrementally picks up only newly arrived or modified documents from ADLS Gen2 and captures raw bytes plus file metadata for downstream chunking.

```python
# Ingest new PDF/Markdown security advisories incrementally from ADLS Gen2
raw_docs_stream = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "binaryFile")
    .option("cloudFiles.schemaLocation", "abfss://checkpoints@adls.dfs.core.windows.net/rag/schema")
    .load("abfss://raw-docs@adls.dfs.core.windows.net/security_advisories/")
)

# Extract file metadata and raw text content
processed_docs = (
    raw_docs_stream
    .select(
        F.col("path").alias("doc_uri"),
        F.col("modificationTime").alias("modified_time"),
        F.col("length").alias("byte_size"),
        F.col("content").alias("binary_payload")
    )
)
```

### 4.2 Document Chunking & Delta Sync Vector Indexing

Keeping a standalone vector database in sync with source documents usually requires fragile custom upsert scripts. A Databricks Delta Sync Vector Search index automatically watches your chunked Delta table, embeds new rows via `databricks-bge-large-en`, and updates the index whenever `index.sync()` runs or continuously.

```python
from databricks.vector_search.client import VectorSearchClient

vsc = VectorSearchClient()

# Create or connect to Databricks Vector Search endpoint
endpoint_name = "security-knowledge-vector-endpoint"
# vsc.create_endpoint(name=endpoint_name, endpoint_type="STANDARD")

# Create incremental Delta Sync index that synchronizes whenever the source table appends
index = vsc.create_delta_sync_index(
    endpoint_name=endpoint_name,
    index_name="security_lake.gold.security_runbooks_index",
    source_table_name="security_lake.gold.security_runbooks_chunked",
    pipeline_type="TRIGGERED",          # Runs on scheduled trigger or Continuous
    primary_key="chunk_id",
    embedding_source_column="chunk_text",
    embedding_model_endpoint_name="databricks-bge-large-en"
)

# Trigger synchronization
index.sync()
```

---

## 5. Production Model Deployment & Real-Time Serving

Once trained and evaluated against baseline metrics, models are promoted to the MLflow Model Registry and served
behind autoscaling REST endpoints supporting zero-downtime blue/green or canary rollouts.

### 5.1 MLflow Model Registry Alias Promotion

Hardcoding numeric model versions in downstream apps forces code deployments every time you retrain. MLflow aliases like `champion` and `challenger` act as mutable pointers so you can test a new version safely and promote it instantly without touching client URLs or config.

```python
import mlflow
from mlflow import MlflowClient

client = MlflowClient()
model_name = "security_threat_detection_classifier"

# Register model from latest active run
run_id = mlflow.active_run().info.run_id if mlflow.active_run() else "RUN_ID_PLACEHOLDER"
model_uri = f"runs:/{run_id}/model"
model_version = client.create_model_version(name=model_name, source=model_uri, run_id=run_id)

# Assign 'challenger' alias for canary testing
client.set_registered_model_alias(name=model_name, alias="challenger", version=model_version.version)

# Promote to 'champion' once canary evaluation passes
client.set_registered_model_alias(name=model_name, alias="champion", version=model_version.version)
```

### 5.2 Real-Time Serving Endpoint Configuration (Traffic Splitting)

Replacing a production model all at once risks breaking live scoring if the new version behaves unexpectedly. Defining multiple `served_entities` with a `traffic_config` splits live requests (e.g., 90% champion, 10% challenger) so you can validate latency and accuracy on real traffic before cutting over.

```python
import requests

# Databricks Model Serving REST endpoint config (90% Champion, 10% Canary Challenger)
serving_config = {
    "name": "threat-detection-prod-endpoint",
    "config": {
        "served_entities": [
            {
                "name": "champion-entity",
                "entity_name": "security_threat_detection_classifier",
                "entity_version": "3",
                "workload_size": "Small",
                "scale_to_zero_enabled": False
            },
            {
                "name": "challenger-entity",
                "entity_name": "security_threat_detection_classifier",
                "entity_version": "4",
                "workload_size": "Small",
                "scale_to_zero_enabled": False
            }
        ],
        "traffic_config": {
            "routes": [
                {"served_model_name": "champion-entity", "traffic_percentage": 90},
                {"served_model_name": "challenger-entity", "traffic_percentage": 10}
            ]
        }
    }
}
```

### 5.3 Low-Latency Endpoint Invocation with Retry Logic

Real-time callers hit Model Serving endpoints over HTTPS, where transient timeouts and HTTP `429` rate limits happen under burst load. Wrapping the POST request in a tight timeout with exponential backoff retries absorbs brief hiccups without stalling the caller indefinitely.

```python
import requests
import json
import time

def query_threat_endpoint(features_dict, max_retries=3):
    url = "https://<databricks-instance>/serving-endpoints/threat-detection-prod-endpoint/invocations"
    headers = {
        "Authorization": "Bearer <DATABRICKS_TOKEN>",
        "Content-Type": "application/json"
    }
    payload = {"dataframe_records": [features_dict]}
    
    for attempt in range(max_retries):
        try:
            resp = requests.post(url, headers=headers, json=payload, timeout=2.0)
            if resp.status_code == 200:
                return resp.json()["predictions"][0]
            elif resp.status_code == 429:
                time.sleep(0.1 * (2 ** attempt))  # Exponential backoff
        except requests.exceptions.RequestException as e:
            if attempt == max_retries - 1:
                raise e
            time.sleep(0.1 * (2 ** attempt))
    return None
```

---

## 6. Automated Monitoring, Observability & Drift Detection

Data drift occurs when incoming feature distributions shift over time (e.g. users transitioning to mobile devices or
new ISP subnet ranges). Concept drift occurs when the statistical relationship between features and labels changes
(e.g. an attacker modifying behavior to bypass static thresholds).

### 6.1 Feature Distribution Drift (Population Stability Index - PSI)

$$PSI = \sum \left( (Actual\% - Expected\%) 	imes \ln\left(\frac{Actual\%}{Expected\%}
ight) 
ight)$$

* $PSI < 0.10$: No significant change; model is stable.
* $0.10 \le PSI \le 0.25$: Moderate drift; warning triggered, schedule retraining.
* $PSI > 0.25$: Severe drift; automatic fallback to rule-based engine and immediate alert.

This helper histograms baseline and live feature scores into identical bins and computes the symmetric divergence between them. Adding a tiny `eps` (`1e-4`) prevents division-by-zero and `log(0)` errors when a production bucket happens to be empty.

```python
import numpy as np

def calculate_psi(baseline, target, num_buckets=10):
    baseline_pct, bins = np.histogram(baseline, bins=num_buckets)
    target_pct, _ = np.histogram(target, bins=bins)
    
    # Normalize to probabilities with small epsilon to prevent division by zero
    eps = 1e-4
    b_prop = (baseline_pct / len(baseline)) + eps
    t_prop = (target_pct / len(target)) + eps
    
    psi_value = np.sum((t_prop - b_prop) * np.log(t_prop / b_prop))
    return float(psi_value)

baseline_scores = np.random.normal(loc=15.0, scale=5.0, size=10000)
prod_scores     = np.random.normal(loc=19.5, scale=6.2, size=10000)

psi = calculate_psi(baseline_scores, prod_scores)
print(f"Computed Population Stability Index: {psi:.4f}")
if psi > 0.25:
    print("[ALERT] Severe feature drift detected! Triggering automated retraining pipeline.")
```

### 6.2 Concept Drift Tracking via Ground Truth Reconciliation

Feature drift shows that inputs changed, but only comparing predictions against verified outcomes tells you whether accuracy actually dropped. Joining past inference logs with delayed analyst-verified incidents lets you track a 7-day rolling accuracy window and spot model degradation early.

```python
# Join historical model predictions with delayed incident confirmation from security analysts
drift_audit_df = (
    spark.table("security_lake.gold.model_inference_logs")
    .join(
        spark.table("security_lake.silver.analyst_verified_incidents"),
        on="event_id",
        how="inner"
    )
    .withColumn("is_prediction_correct", F.col("predicted_label") == F.col("verified_label"))
)

accuracy_window = (
    drift_audit_df
    .groupBy(F.window("inference_timestamp", "7 days", "1 day"))
    .agg(
        F.avg(F.when(F.col("is_prediction_correct"), 1.0).otherwise(0.0)).alias("rolling_accuracy_7d"),
        F.count("event_id").alias("sample_count")
    )
    .orderBy("window.start", ascending=False)
)
```

---

## 7. Governance, Model Cards & Responsible AI Guardrails

AI-powered security products require strict adherence to fairness, transparency, and auditability. Every decision
must be recorded in an immutable ledger, and models must be protected against prompt injection and data poisoning.

### 7.1 Automated Model Card Metadata Standard

Stakeholders and auditors need a concise summary of what a model does, what data trained it, and how it performed without digging through scattered notebooks. Storing a structured model card dictionary captures lineage (`delta_version`), evaluation metrics, and Responsible AI checks alongside the registered model artifact.

```python
model_card = {
    "model_name": "enterprise-threat-classifier-v4",
    "owner": "sec-ops-ml-team@enterprise.com",
    "model_architecture": "XGBoost Classifier + TreeSHAP",
    "training_data": {
        "source": "security_lake.features.user_threat_features",
        "delta_version": 4,
        "sample_size": "1,450,000 events",
        "time_span": "2026-01-01 to 2026-09-01"
    },
    "metrics": {
        "auc_roc": 0.984,
        "f1_score": 0.941,
        "precision": 0.962,
        "recall": 0.921,
        "latency_p99_ms": 42.5
    },
    "responsible_ai": {
        "geographic_bias_check": "PASSED (max divergence < 1.5% across APAC/EMEA/NA)",
        "adversarial_red_teaming": "PASSED (tested against 500 evasion payloads)",
        "pii_sanitization": "ENFORCED (source IPs masked with SHA-256 salts)"
    }
}
```

### 7.2 AI Decision Audit Logger in Delta Lake

When an automated model triggers high-impact actions like forcing MFA or blocking an account, regulations such as SOC 2 and ISO 27001 require an immutable trail. Appending every prediction, model version, action taken, and latency to a clustered Delta table gives compliance teams fast, queryable history.

```python
# Write immutable audit logs of all AI inferences for SOC2 / ISO27001 regulatory compliance
audit_schema = "event_id STRING, user_id STRING, model_version STRING, raw_prediction DOUBLE, final_action STRING, timestamp TIMESTAMP, latency_ms DOUBLE"

audit_record = [
    ("EVT_90218491", "USR_04921", "v4.2", 0.94, "FORCE_MFA_CHALLENGE", datetime.utcnow(), 38.2)
]

(
    spark.createDataFrame(audit_record, schema=audit_schema)
    .write
    .format("delta")
    .mode("append")
    .clusterBy("timestamp", "model_version")
    .saveAsTable("security_lake.compliance.ai_decision_audit_log")
)
```

### 7.3 Adversarial Red-Teaming & Pre-Inference PII Sanitization

Sending raw logs containing email addresses or IP addresses to external LLMs or inference tables creates privacy and compliance exposure. This pre-inference sanitizer strips emails and deterministically hashes IPv4 addresses with a secret salt so models can still group repeat offenders without ever seeing real PII.

```python
import re
import hashlib

def sanitize_telemetry_payload(raw_text: str, salt: str = "enterprise_salt") -> str:
    # Redact email addresses
    redacted = re.sub(r'[\w\.-]+@[\w\.-]+\.\w+', '[REDACTED_EMAIL]', raw_text)
    
    # Hash IPv4 addresses deterministically while preserving grouping
    def hash_ip(match):
        ip = match.group(0)
        return hashlib.sha256(f"{ip}_{salt}".encode()).hexdigest()[:12]
    
    redacted = re.sub(r'(?:\d{1,3}\.){3}\d{1,3}', hash_ip, redacted)
    return redacted

clean_sample = sanitize_telemetry_payload("User bob@corp.com failed login from 192.168.1.100")
print(f"Sanitized log: {clean_sample}")
```

---

## 8. Summary Cheatsheet & Lookup Table

| Production Problem | Root Cause | Architectural Solution | Key Syntax / API |
|---|---|---|---|
| **Training-Serving Skew** | Features computed differently in batch vs online inference | Centralized Feature Store with point-in-time joins | `fe.create_table()`, `fe.write_table()` |
| **Model Inauditability** | Unversioned datasets used during training | Delta Lake Time Travel + MLflow Dataset Logging | `spark.read.option("versionAsOf", N)`, `mlflow.log_input()` |
| **Stale RAG Context** | Knowledge base changes but vector index is static | Delta Sync Vector Search with Triggered/Continuous sync | `vsc.create_delta_sync_index()`, `index.sync()` |
| **Severe Class Imbalance** | 99.9% benign security telemetry hides 0.1% attacks | Synthetic edge case generation + Stratified splitting | `np.histogram()`, `sklearn.model_selection.train_test_split(stratify=y)` |
| **Silent Performance Drop** | User behaviors or telemetry schemas shift over time | Population Stability Index (PSI) + Lakehouse Monitoring | `calculate_psi()`, `create_monitor()` |
| **Compliance Audit Risk** | Unlogged AI automated actions in production | Immutable Delta Lake Decision Audit Table | `clusterBy("timestamp", "model_version")` |

</details>

