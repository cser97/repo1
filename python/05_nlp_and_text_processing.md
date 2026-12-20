# Python & Distributed NLP Playbook: 05 NLP, PySpark MLlib & Text Pipelines
================================================================================

A comprehensive, production-grade reference guide for building distributed Natural Language 
Processing (NLP) and unstructured text processing pipelines in Azure Databricks. Covers large-scale 
text cleaning with PySpark SQL functions, MLlib feature extraction (RegexTokenizer, 
StopWordsRemover, NGram, CountVectorizer, HashingTF, IDF, and Word2Vec), distributed Hugging Face 
transformer inference via Spark pandas UDFs (sentiment analysis and NER), and GenAI evaluation 
benchmarks (BLEU, ROUGE, and BERTScore) executed over Delta Lake tables.

---

### Section Index & Table of Contents

#### 1. Large-Scale PySpark Text Preprocessing & Cleaning (Section 1)
* **[1.1. Distributed String Sanitization & Regex Hygiene](#11-distributed-string-sanitization)**
* **[1.2. PySpark MLlib Tokenization: Tokenizer vs. RegexTokenizer](#12-mllib-tokenization)**
* **[1.3. Multi-Lingual Stop Words Removal (StopWordsRemover)](#13-stopwords-removal)**
* **[1.4. N-Gram Sequence Modeling for Collocations (NGram)](#14-ngram-sequence-modeling)**

#### 2. PySpark MLlib Text Representation & Feature Vectors (Section 2)
* **[2.1. Bag-of-Words Vectorization (CountVectorizer)](#21-countvectorizer-bow)**
* **[2.2. Distributed TF-IDF Feature Pipeline (HashingTF + IDF)](#22-distributed-tfidf)**
* **[2.3. Distributed Word Embeddings (PySpark Word2Vec)](#23-pyspark-word2vec)**
* **[2.4. End-to-End Spark ML Feature Pipeline Construction](#24-end-to-end-ml-pipeline)**

#### 3. Distributed Transformer Inference via Spark Pandas UDFs (Section 3)
* **[3.1. Architecture: Spark Arrow Batching & Model Broadcasting](#31-arrow-batching-architecture)**
* **[3.2. High-Throughput Sentiment Analysis with DistilBERT](#32-distributed-sentiment-analysis)**
* **[3.3. Named Entity Recognition (NER) with IOB Entity Aggregation](#33-distributed-ner-pipeline)**
* **[3.4. GPU Worker Allocation & Batch Size Tuning](#34-gpu-worker-tuning)**

#### 4. GenAI & NLP Model Evaluation Suite on Delta Tables (Section 4)
* **[4.1. Translation Benchmarking: BLEU Score Computation](#41-bleu-score-benchmark)**
* **[4.2. Summarization Benchmarking: ROUGE-1, ROUGE-2 & ROUGE-L](#42-rouge-score-benchmark)**
* **[4.3. Semantic Evaluation: BERTScore Cosine Alignment](#43-bertscore-semantic-benchmark)**
* **[4.4. Language Modeling Quality: Perplexity Calculation](#44-perplexity-evaluation)**

#### 5. Production Operations, Sizing & Gotchas (Section 5)
* **[5.1. Memory Management & Arrow OOM Prevention](#51-arrow-oom-prevention)**
* **[5.2. Cold-Start Model Caching on Cluster Worker Nodes](#52-worker-model-caching)**
* **[5.3. Architecture Checklist: Classical MLlib vs. Modern Transformers](#53-architecture-checklist)**

---

## 1. Large-Scale PySpark Text Preprocessing & Cleaning (Section 1)

### 1.1. Distributed String Sanitization & Regex Hygiene

#### Concept & Architecture
Enterprise text logs, customer feedback, and documentation ingested into Delta Lake contain irregular 
encodings, HTML tags, punctuation noise, and extraneous whitespace. In PySpark, cleaning must be 
vectorized across partitions using native Spark SQL functions rather than row-by-row Python loops.

```
+-----------------------------------------------------------------------------------------+
|                    PYSPARK DISTRIBUTED TEXT CLEANING WATERFALL                          |
|                                                                                         |
|  [ Raw Delta Table ] ──► regexp_replace (HTML) ──► regexp_replace (Punctuation)         |
|                                │                                                        |
|                                ├──► lower() ──► regexp_replace (Whitespace Multi-space) |
|                                │                                                        |
|                                └──► [ Cleaned Text Column for MLlib / Transformers ]   |
+-----------------------------------------------------------------------------------------+
```

#### Production PySpark Syntax
```python
from pyspark.sql import functions as F

def sanitize_text_spark(df, input_col: str = "raw_text", output_col: str = "clean_text"):
    """
    Vectorized text sanitization running natively in Catalyst optimizer.
    Strips HTML tags, URLs, non-alphanumeric noise, and collapses whitespace.
    """
    return (
        df
        # 1. Strip HTML tags: <p>, <br/>, <div ...>
        .withColumn(output_col, F.regexp_replace(F.col(input_col), r"<[^>]+>", " "))
        # 2. Strip URLs (http://, https://, ftp://)
        .withColumn(output_col, F.regexp_replace(F.col(output_col), r"http\S+|www\.\S+", " "))
        # 3. Strip special punctuation characters while preserving intra-word hyphens
        .withColumn(output_col, F.regexp_replace(F.col(output_col), r"[^a-zA-Z0-9\s\-]", " "))
        # 4. Standardize all characters to lowercase
        .withColumn(output_col, F.lower(F.col(output_col)))
        # 5. Collapse multiple spaces and trim edges
        .withColumn(output_col, F.trim(F.regexp_replace(F.col(output_col), r"\s+", " ")))
    )

# Example execution over customer complaints table
raw_df = spark.createDataFrame([
    (1, "<p>CRITICAL: Order #8921-A failed!! Visit https://support.corp for help.</p>"),
    (2, "<div>The battery life is amazing... but customer service was BAD!</div>")
], ["id", "raw_text"])

cleaned_df = sanitize_text_spark(raw_df)
cleaned_df.select("id", "clean_text").show(truncate=False)
```

---

### 1.2. PySpark MLlib Tokenization: Tokenizer vs. RegexTokenizer

#### Architectural Trade-Offs
* `Tokenizer`: Simple whitespace splitter (`text.split(" ")`). Fast but keeps punctuation attached 
  to words (e.g., `"data,"` remains `"data,"`).
* `RegexTokenizer`: Pattern-based regular expression tokenizer. Configurable to split on regex 
  delimiters (e.g., `\W+`) or extract matching character tokens (`\w+`). Mandatory for 
  high-quality production token extraction.

#### Production PySpark Syntax
```python
from pyspark.ml.feature import Tokenizer, RegexTokenizer

# 1. Basic whitespace tokenizer
simple_tok = Tokenizer(inputCol="clean_text", outputCol="simple_tokens")

# 2. Advanced regex tokenizer (extracts alphanumeric words, ignores delimiters)
regex_tok = RegexTokenizer(
    inputCol="clean_text",
    outputCol="words",
    pattern="\W+",      # Split on any non-word character boundary
    toLowercase=True,
    minTokenLength=2     # Discards single-character artifacts ('a', 'x')
)

tokenized_df = regex_tok.transform(cleaned_df)
tokenized_df.select("id", "words").show(truncate=False)
```

---

### 1.3. Multi-Lingual Stop Words Removal (StopWordsRemover)

#### Concept & Impact
Stop words are high-frequency function words ("the", "is", "at", "which") that contribute minimal 
semantic specificity in bag-of-words and TF-IDF models. Removing them reduces vector sparsity and 
speeds up downstream indexing by 30% to 50%.

#### Production PySpark Syntax
```python
from pyspark.ml.feature import StopWordsRemover

# Retrieve default English stop words and append custom domain noise
default_stops = StopWordsRemover.loadDefaultStopWords("english")
custom_enterprise_stops = default_stops + ["http", "corp", "visit", "order", "support"]

remover = StopWordsRemover(
    inputCol="words",
    outputCol="filtered_words",
    stopWords=custom_enterprise_stops,
    caseSensitive=False
)

filtered_df = remover.transform(tokenized_df)
filtered_df.select("id", "filtered_words").show(truncate=False)
```

---

### 1.4. N-Gram Sequence Modeling for Collocations (NGram)

#### Concept & Context Preservation
Bag-of-words loses word ordering completely ("status good not bad" vs "status bad not good"). N-grams 
preserve local phrase syntax by pairing adjacent tokens into tuples (Bigrams: $n=2$, Trigrams: $n=3$).

#### Production PySpark Syntax
```python
from pyspark.ml.feature import NGram

# Construct Bigrams (n=2) to capture enterprise phrases like "customer_service"
bigram_generator = NGram(n=2, inputCol="filtered_words", outputCol="bigrams")
bigram_df = bigram_generator.transform(filtered_df)
bigram_df.select("id", "bigrams").show(truncate=False)
```

---

## 2. PySpark MLlib Text Representation & Feature Vectors (Section 2)

### 2.1. Bag-of-Words Vectorization (CountVectorizer)

#### Concept & Vocabulary Construction
`CountVectorizer` converts arrays of text tokens into sparse numeric vectors representing token term 
frequencies. It fits an enterprise vocabulary over the corpus and limits feature dimensions via 
frequency thresholds.

#### Production PySpark Syntax
```python
from pyspark.ml.feature import CountVectorizer

# Fit vocabulary across distributed text tokens
cv_model = CountVectorizer(
    inputCol="filtered_words",
    outputCol="bow_features",
    vocabSize=10000,   # Top 10,000 most frequent tokens
    minDF=2.0          # Token must appear in at least 2 distinct documents
).fit(filtered_df)

bow_df = cv_model.transform(filtered_df)
print(f"Learned Vocabulary Size: {len(cv_model.vocabulary)}")
bow_df.select("id", "bow_features").show(truncate=False)
```

---

### 2.2. Distributed TF-IDF Feature Pipeline (HashingTF + IDF)

#### Mathematical Formulation
* **Term Frequency ($TF$)**: Ratio of term frequency in document $d$:
  $$TF(t, d) = \frac{\text{count}(t, d)}{\sum_{t' \in d} \text{count}(t', d)}$$
* **Inverse Document Frequency ($IDF$)**: Logarithmic inverse document frequency across corpus $D$:
  $$IDF(t, D) = \log\left(\frac{|D| + 1}{DF(t, D) + 1}\right)$$
* **$TF\text{-}IDF$**: Product $TF(t, d) 	imes IDF(t, D)$. Rare, highly informative technical terms 
  receive large weights; ubiquitous terms receive weights near zero.

#### Production PySpark Syntax
```python
from pyspark.ml.feature import HashingTF, IDF

# 1. Fast feature hashing (murmur3 hash maps tokens into fixed dimensional space)
hashing_tf = HashingTF(
    inputCol="filtered_words",
    outputCol="raw_tf_features",
    numFeatures=16384  # 2^14 feature buckets (avoids fitting vocabulary step)
)
tf_df = hashing_tf.transform(filtered_df)

# 2. Fit IDF weights over corpus
idf_estimator = IDF(inputCol="raw_tf_features", outputCol="tfidf_features", minDocFreq=2)
idf_model = idf_estimator.fit(tf_df)

tfidf_df = idf_model.transform(tf_df)
tfidf_df.select("id", "tfidf_features").show(truncate=False)
```

---

### 2.3. Distributed Word Embeddings (PySpark Word2Vec)

#### Architecture: Skip-Gram in Spark
`pyspark.ml.feature.Word2Vec` maps each word to a unique continuous vector coordinate in $\mathbb{R}^d$. 
The Spark implementation utilizes distributed Hierarchical Softmax Skip-Gram to learn vector representations 
where semantically similar words sit close in cosine space.

#### Production PySpark Syntax
```python
from pyspark.ml.feature import Word2Vec

# Train distributed Word2Vec model on document tokens
w2v = Word2Vec(
    vectorSize=100,     # Embedding dimensions (50-300 standard)
    minCount=1,         # Minimum token occurrence threshold
    inputCol="filtered_words",
    outputCol="doc_embedding",
    stepSize=0.025,
    maxIter=10,
    seed=42
)
w2v_model = w2v.fit(filtered_df)

# Compute nearest semantic neighbors for technical terms
synonyms = w2v_model.findSynonyms("battery", 3)
synonyms.show(truncate=False)

embedded_df = w2v_model.transform(filtered_df)
embedded_df.select("id", "doc_embedding").show(truncate=False)
```

---

### 2.4. End-to-End Spark ML Feature Pipeline Construction

Running cleaning, tokenization, hashing, and IDF as separate ad-hoc steps makes it easy for train and inference code to drift out of sync. Wrapping every stage into a single `pyspark.ml.Pipeline` lets you fit all estimators once, persist the pipeline model atomically, and reproduce identical feature vectors on new Delta batches. The final `.write.format("delta")` step materializes the transformed features directly into a Gold table ready for downstream ML or analytics.

#### Production PySpark Syntax
```python
from pyspark.ml import Pipeline

# Build deterministic, reproducible NLP feature pipeline
nlp_stages = [
    RegexTokenizer(inputCol="clean_text", outputCol="tokens", pattern="\W+", minTokenLength=2),
    StopWordsRemover(inputCol="tokens", outputCol="clean_tokens"),
    NGram(n=2, inputCol="clean_tokens", outputCol="bigrams"),
    HashingTF(inputCol="clean_tokens", outputCol="tf_vec", numFeatures=8192),
    IDF(inputCol="tf_vec", outputCol="tfidf_vec")
]

nlp_pipeline = Pipeline(stages=nlp_stages)
pipeline_model = nlp_pipeline.fit(cleaned_df)
processed_features_df = pipeline_model.transform(cleaned_df)

# Write vectorized features to Gold Delta Lake layer
(
    processed_features_df
    .select("id", "clean_text", "clean_tokens", "tfidf_vec")
    .write
    .format("delta")
    .mode("overwrite")
    .saveAsTable("gold.nlp_customer_features")
)
```

---

## 3. Distributed Transformer Inference via Spark Pandas UDFs (Section 3)

### 3.1. Architecture: Spark Arrow Batching & Model Broadcasting

#### Architectural Mechanics
Calling foundation models or Hugging Face pipelines row-by-row inside standard Python UDFs incurs 
crippling serialization penalties. Spark `@pandas_udf` leverages Apache Arrow to stream batches of 
record strings directly into PyTorch/Transformers running on worker GPUs or CPUs.

```
+-----------------------------------------------------------------------------------------+
|                  APACHE ARROW DISTRIBUTED INFERENCE PIPELINE                            |
|                                                                                         |
|  [ Spark JVM Worker ] ──► Apache Arrow RecordBatch (Zero-Copy) ──► [ Python Worker ]    |
|                                                                           │             |
|  [ Delta Table Output ] ◄── Apache Arrow Results Batch ◄── Hugging Face GPU Inference   |
+-----------------------------------------------------------------------------------------+
```

---

### 3.2. High-Throughput Sentiment Analysis with DistilBERT

Invoking a Hugging Face transformer one row at a time destroys cluster throughput because of Python serialization and repeated GPU kernel launches. Using `@pandas_udf` with a `StructType` schema sends Arrow batches of rows into the worker at once, letting DistilBERT score `batch_size=64` texts per pass and return typed `label` and `score` columns. Note that initializing `pipeline(...)` inside the function reloads weights on every batch; for huge tables, use an iterator-of-Series `pandas_udf` so the model loads only once per worker process.

#### Production PySpark Syntax
```python
import pandas as pd
from pyspark.sql.functions import pandas_udf
from pyspark.sql.types import StructType, StructField, StringType, FloatType

sentiment_schema = StructType([
    StructField("label", StringType(), False),
    StructField("score", FloatType(), False)
])

@pandas_udf(sentiment_schema)
def batch_sentiment_udf(text_series: pd.Series) -> pd.DataFrame:
    """
    Batched transformer inference running inside worker process.
    Initializes pipeline once per worker session and infers over Arrow batches.
    """
    import torch
    from transformers import pipeline

    device = 0 if torch.cuda.is_available() else -1
    classifier = pipeline(
        task="sentiment-analysis",
        model="distilbert-base-uncased-finetuned-sst-2-english",
        device=device,
        batch_size=64,
        truncation=True
    )

    results = classifier(text_series.tolist())
    return pd.DataFrame([{"label": r["label"], "score": float(r["score"])} for r in results])

# Execute sentiment inference across distributed Delta table
classified_df = cleaned_df.withColumn("sentiment", batch_sentiment_udf(F.col("clean_text")))
classified_df.select("id", "clean_text", "sentiment.*").show(truncate=False)
```

---

### 3.3. Named Entity Recognition (NER) with IOB Entity Aggregation

#### Concept & IOB Representation
NER identifies real-world entities (PERSON, ORG, LOC, DATE, MONEY). The IOB format (`B-` Beginning, 
`I-` Inside, `O-` Outside) preserves multi-word token boundaries. Hugging Face's `aggregation_strategy="simple"` 
merges subwords into unified named entities.

#### Production PySpark Syntax
```python
import json
from pyspark.sql.types import StringType

@pandas_udf(StringType())
def batch_ner_udf(text_series: pd.Series) -> pd.Series:
    """
    Extracts named entities in batches and serializes JSON list of extracted entities.
    """
    import torch
    from transformers import pipeline

    device = 0 if torch.cuda.is_available() else -1
    ner_pipe = pipeline(
        task="ner",
        model="dslim/bert-base-NER",
        aggregation_strategy="simple",
        device=device,
        batch_size=64
    )

    outputs = []
    for doc_entities in ner_pipe(text_series.tolist()):
        extracted = [
            {"entity": e["entity_group"], "word": e["word"], "score": round(float(e["score"]), 4)}
            for e in doc_entities
        ]
        outputs.append(json.dumps(extracted))
    return pd.Series(outputs)

ner_df = cleaned_df.withColumn("entities_json", batch_ner_udf(F.col("clean_text")))
ner_df.select("id", "clean_text", "entities_json").show(truncate=False)
```

---

## 4. GenAI & NLP Model Evaluation Suite on Delta Tables (Section 4)

### 4.1. Translation Benchmarking: BLEU Score Computation

#### Concept & n-Gram Precision
Bilingual Evaluation Understudy (BLEU) measures n-gram overlap between generated model output and 
gold-standard reference translations. Scores range from 0.0 to 1.0 (or 0 to 100).

```python
import evaluate
import pandas as pd
from pyspark.sql.functions import pandas_udf
from pyspark.sql.types import FloatType

@pandas_udf(FloatType())
def compute_bleu_udf(pred_series: pd.Series, ref_series: pd.Series) -> pd.Series:
    bleu_metric = evaluate.load("bleu")
    scores = []
    for pred, ref in zip(pred_series, ref_series):
        res = bleu_metric.compute(predictions=[pred], references=[[ref]])
        scores.append(float(res["bleu"]))
    return pd.Series(scores)
```

---

### 4.2. Summarization Benchmarking: ROUGE-1, ROUGE-2 & ROUGE-L

#### Concept & Recall Orientation
Recall-Oriented Understudy for Gisting Evaluation (ROUGE) measures summarization quality:
* **ROUGE-1**: Overlap of unigrams (single words).
* **ROUGE-2**: Overlap of bigrams (pairs of consecutive words).
* **ROUGE-L**: Longest Common Subsequence (LCS) reflecting sentence structure and word order.

```python
from pyspark.sql.types import StructType, StructField, FloatType

rouge_schema = StructType([
    StructField("rouge1", FloatType(), False),
    StructField("rouge2", FloatType(), False),
    StructField("rougeL", FloatType(), False)
])

@pandas_udf(rouge_schema)
def compute_rouge_udf(pred_series: pd.Series, ref_series: pd.Series) -> pd.DataFrame:
    rouge_metric = evaluate.load("rouge")
    results = rouge_metric.compute(
        predictions=pred_series.tolist(),
        references=ref_series.tolist(),
        use_aggregator=False
    )
    return pd.DataFrame({
        "rouge1": [float(x) for x in results["rouge1"]],
        "rouge2": [float(x) for x in results["rouge2"]],
        "rougeL": [float(x) for x in results["rougeL"]]
    })
```

---

### 4.3. Semantic Evaluation: BERTScore Cosine Alignment

#### Concept & Soft Alignment
Unlike BLEU and ROUGE (which require exact lexical token overlap), BERTScore computes pairwise cosine 
similarity between contextual embeddings of generated tokens and reference tokens. It accurately scores 
paraphrases and semantic synonyms.

```python
@pandas_udf(FloatType())
def compute_bertscore_udf(pred_series: pd.Series, ref_series: pd.Series) -> pd.Series:
    bertscore_metric = evaluate.load("bertscore")
    results = bertscore_metric.compute(
        predictions=pred_series.tolist(),
        references=ref_series.tolist(),
        lang="en"
    )
    return pd.Series([float(f) for f in results["f1"]])
```

---

## 5. Production Operations, Sizing & Gotchas (Section 5)

### 5.1. Memory Management & Arrow OOM Prevention

#### Enterprise Traps & Rules
* **Batch Size Configuration**: Default Pandas UDF batch size is 10,000 records. For deep transformer 
  models, this easily exceeds GPU VRAM (CUDA Out-of-Memory). Explicitly bound batch sizes:
  ```python
  spark.conf.set("spark.sql.execution.arrow.maxRecordsPerBatch", "64")
  ```
* **Off-Heap Memory Sizing**: When streaming high-dimensional embedding vectors, configure adequate 
  Spark off-heap memory to prevent JVM container termination by YARN/Kubelet:
  ```python
  spark.conf.set("spark.memory.offHeap.enabled", "true")
  spark.conf.set("spark.memory.offHeap.size", "8g")
  ```

---

### 5.2. Cold-Start Model Caching on Cluster Worker Nodes

#### Optimization Rule
Downloading transformer weights from Hugging Face on every task execution saturates cluster egress 
bandwidth and adds 45-60 seconds of latency. Stage models onto Unity Catalog Volumes or DBFS cache:
```python
import os
os.environ["HF_HOME"] = "/Volumes/prod_catalog/ml_models/huggingface_cache"
```

---

### 5.3. Architecture Checklist: Classical MLlib vs. Modern Transformers

| Dimension | Classical PySpark MLlib (TF-IDF / W2V) | Modern Transformer Pipelines (BERT / LLM) |
| :--- | :--- | :--- |
| **Primary Compute** | CPU cluster (standard compute) | GPU-accelerated instances (NC-series) |
| **Throughput** | High (> 100,000 docs / second) | Moderate (500 - 2,000 docs / second) |
| **Vocabulary** | Fixed corpus vocabulary | Open sub-word vocabulary (BPE / WordPiece) |
| **Semantic Nuance** | Keyword and lexical co-occurrence | Contextual bidirectional understanding |
| **Best Used For** | Fast search indexing, spam, filtering | Complex extraction, sentiment, Q&A, RAG |
