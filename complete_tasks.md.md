# ✅ PHASE 0 — PLANNING & FREEZE (DO NOT SKIP)

### 0.1 Finalize Requirements

* Confirm supported formats: PDF, CSV
* Confirm goals: low latency, low hallucination, citations

### 0.2 Freeze Architecture

* API → Worker → Ingestion → Storage → Retrieval → LLM

### 0.3 Freeze Models

* Embedding: `BAAI/bge-small-en-v1.5`
* Reranker: `cross-encoder/ms-marco-MiniLM-L-6-v2`
* LLM: `Qwen2.5-7B-Instruct` or `3B` (CPU)

### 0.4 Freeze Chunking Strategy

* Token-based
* 400 tokens, 60 overlap
* LLM tokenizer

### 0.5 Freeze Data Schemas

* `files` table
* `chunks` table
* embedding metadata

**Exit criteria:** SRS + schema approved.

---

# ✅ PHASE 1 — INFRASTRUCTURE & API

### 1.1 Create Project Structure

* Modules: app, ingestion, retrieval, storage, workers

### 1.2 Setup FastAPI App

* main.py
* health endpoint

### 1.3 Upload API

* Accept file
* Save to disk
* Register in DB
* Enqueue job

### 1.4 File Storage Module

* Local file save
* Directory management

### 1.5 File Registry DB

* DuckDB initialization
* `files` table
* status update functions

### 1.6 Job Queue (v1: in-memory)

* enqueue
* dequeue

### 1.7 Ingestion Worker Skeleton

* Poll queue
* Update file status
* Stub processing

**Exit criteria:**
File upload works, worker updates status.

---

# ✅ PHASE 2 — DOCUMENT INGESTION

## PDF Pipeline

### 2.1 PDF Text Extraction

* pdfplumber per page

### 2.2 Detect Scanned Pages

* low text threshold

### 2.3 OCR Fallback

* PaddleOCR or Tesseract
* merge OCR text

## CSV Pipeline

### 2.4 CSV Parsing

* pandas read

### 2.5 Row → Text Conversion

* sentence format
* preserve row number

## Shared

### 2.6 File Type Routing

* pdf vs csv

**Exit criteria:**
Raw text extracted correctly with page/row metadata.

---

# ✅ PHASE 3 — TEXT CLEANUP & NORMALIZATION

### 3.1 Remove Headers/Footers

* repeated lines detection

### 3.2 Fix Line Breaks

* merge broken sentences

### 3.3 Preserve Tables and Lists

* avoid flattening

### 3.4 Unicode Normalization

**Exit criteria:**
Readable continuous text blocks.

---

# ✅ PHASE 4 — TOKENIZER-BASED CHUNKING

### 4.1 Load LLM Tokenizer

* HF AutoTokenizer

### 4.2 Paragraph-Aware Pre-Split

* split by blank lines

### 4.3 Token Buffer Builder

* accumulate to 400 tokens

### 4.4 Overlap Sliding Window

* shift by 60 tokens

### 4.5 Metadata Attachment

* chunk_id
* file_id
* page or row
* token offsets

### 4.6 Chunk Validation

* no empty chunks
* correct size

**Exit criteria:**
Chunk objects ready for storage.

---

# ✅ PHASE 5 — DATABASE INSERTION

### 5.1 DuckDB Chunk Insert

* batch insert

### 5.2 Transaction Safety

* rollback on failure

### 5.3 Update File num_chunks

**Exit criteria:**
Chunks persisted and linked to file.

---

# ✅ PHASE 6 — EMBEDDING & VECTOR INDEX

### 6.1 Load Embedding Model

* bge-small-en-v1.5

### 6.2 Batch Embedding

* normalize vectors

### 6.3 FAISS Index Creation

* IndexFlatIP or IVF

### 6.4 ID Mapping Store

* vector_id → chunk_id

### 6.5 Save Index to Disk

### 6.6 Embedding Metadata Insert

**Exit criteria:**
FAISS size == chunk count in DB.

---

# ✅ PHASE 7 — SPARSE INDEX (BM25)

### 7.1 Load All Chunk Texts

* from DuckDB

### 7.2 Build BM25 Index

* rank-bm25

### 7.3 Save ID Mapping

**Exit criteria:**
Sparse search operational.

---

# ✅ PHASE 8 — RETRIEVAL PIPELINE

### 8.1 Query Normalization

### 8.2 Dense Retrieval (FAISS)

* top-k

### 8.3 Sparse Retrieval (BM25)

* top-k

### 8.4 Candidate Union

### 8.5 Fetch Chunk Text + Metadata

### 8.6 Reranker Scoring

### 8.7 Sort by Relevance

**Exit criteria:**
Top relevant chunks returned reliably.

---

# ✅ PHASE 9 — CONFIDENCE GATE & CONTEXT BUILDING

### 9.1 Define Score Threshold

* default 0.35

### 9.2 Min Chunk Count Rule

* at least 2

### 9.3 Refusal Path

* “Not found in documents”

### 9.4 Context Token Budgeting

* pack chunks until limit

**Exit criteria:**
System refuses weak answers.

---

# ✅ PHASE 10 — LLM ANSWER GENERATION

### 10.1 Prompt Template

* strict context-only rule

### 10.2 LLM Loader

* local inference or API

### 10.3 Answer Generation

### 10.4 Citation Assembly

* from chunk metadata

**Exit criteria:**
Answers always cite files.

---

# ✅ PHASE 11 — QUERY API INTEGRATION

### 11.1 Connect Query Endpoint

### 11.2 Error Handling

### 11.3 Logging Retrieval Scores

**Exit criteria:**
End-to-end query works.

---

# ✅ PHASE 12 — TESTING & OPTIMIZATION

### 12.1 Hallucination Tests

* ask absent facts

### 12.2 Latency Profiling

### 12.3 Chunk Size Tuning

### 12.4 Reranker Threshold Tuning

### 12.5 OCR Edge Case Testing

**Exit criteria:**
Stable, predictable behavior.

---

# ✅ PHASE 13 — HARDENING (OPTIONAL FOR MVP)

### 13.1 API Authentication

### 13.2 Disk Cleanup Policies

### 13.3 Index Rebuild Script

### 13.4 Monitoring Logs

---

# CRITICAL DEPENDENCY ORDER (SUMMARY)

You **cannot skip ahead** in this chain:

```
Upload → Parsing → Cleanup → Chunking → DB → Embedding → Index → Retrieval → Rerank → LLM
```

If chunking or parsing is wrong, **everything above fails**, no matter how good the LLM is.


