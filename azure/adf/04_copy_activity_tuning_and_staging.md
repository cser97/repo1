# 04 — Copy Activity Tuning, Staging & Fault Tolerance

Visual-first guide to maximizing ADF Copy Activity throughput with DIUs, partitioned parallel reads, ADLS staging, and row-level fault tolerance.

---

## 1. DIU Sizing & Parallel Copy Throughput

```mermaid
flowchart TD
    IN[/"Large Source Table / Folder"/] --> P{{"Split Read into Partitions"}}
    P -->|"Numeric ID / Date range"| R1["Slice 1..N read in parallel"]
    R1 --> DIU["Data Integration Units (DIUs)<br/>(CPU + RAM + Network per copy)"]
    DIU -->|"Raise DIUs + degree of copy parallelism"| OUT[("ADLS Gen2 / SQL Sink")]
```

**DIUs** measure the cloud compute power assigned to one Copy Activity; leaving DIUs on Auto works well for normal jobs, while setting a fixed cap prevents one non-critical job from over-spending. Always combine higher DIUs with **source partitioning** (splitting reads by ID or date) so multiple connections actually pull data in parallel instead of reading sequentially.

---

## 2. ADLS Staging for Bulk SQL / Synapse Loads

```mermaid
flowchart TD
    SRC[/"On-Prem / Oracle / S3"/] -->|"Slow direct path"| DIRECT["Row-by-row INSERTs<br/>(Bottleneck + heavy tx log)"]
    SRC -->|"Staging enabled!"| STG[("Temp Staging Folder in ADLS Gen2")]
    STG -->|"COPY INTO / PolyBase"| SINK[("Synapse / Dedicated SQL Pool")]
```

When loading millions of rows into Synapse or large SQL targets from non-Azure sources, enable **ADLS Staging** inside the Copy Activity. ADF compresses and lands the batch into a temporary ADLS folder first, then triggers ultra-fast bulk `COPY INTO` or PolyBase loads—cutting load times from hours down to minutes.

---

## 3. Binary Copy vs Schema Mapping & Fault Tolerance

```mermaid
flowchart TD
    CPY[["Copy Activity Mode"]]
    CPY -->|"Exact file move (zip/csv/parquet)"| BIN["Binary Copy<br/>(Fastest: skips parsing/schema)"]
    CPY -->|"Convert CSV -> Parquet / SQL"| PAR["Parsed Copy + Fault Tolerance"]
    PAR -->|"Bad row / type mismatch"| FT{"Skip incompatible rows?"}
    FT -->|"Yes"| LOG[("Log skipped rows to ADLS")]
    FT -->|"No"| FAIL(["Fail activity immediately"])
```

Use **Binary Copy** when moving files as-is (e.g., landing raw CSVs or images into Bronze) because skipping parsing slashes DIU cost and preserves exact byte fidelity. When parsing into Parquet or SQL tables, turn on **Fault Tolerance (`Skip incompatible rows`)** to quarantine bad rows in ADLS while allowing millions of valid records to finish cleanly.
