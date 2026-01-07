# Software Requirements Specification (SRS)

## Project Title

**Production-Ready RAG Chatbot for PDF and CSV Documents**

------------------------------------------------------------------------

## 1. Introduction

### 1.1 Purpose

The purpose of this system is to build a chatbot that: - Accepts **PDF
and CSV files** - Learns only from uploaded files - Answers questions
with **minimal latency** - Avoids hallucinations - Provides **exact
references (file + page/row)** for every answer

The system must be suitable for production deployment and scalable to
multi-user scenarios.

------------------------------------------------------------------------

### 1.2 Scope

The system will support: - Upload of PDF and CSV files - Background
ingestion and indexing - Semantic and lexical search - Reranked
retrieval - LLM-based answer generation - Citation generation

Out of scope (v1): - Image understanding inside documents - Handwritten
OCR - Multilingual support - Chat history across sessions

------------------------------------------------------------------------

## 2. System Objectives

  -----------------------------------------------------------------------
  Objective                           Method
  ----------------------------------- -----------------------------------
  Minimal latency                     Small models, small context, FAISS
                                      ANN

  Minimal hallucination               Hybrid retrieval + reranker +
                                      confidence gate

  Accurate citations                  Chunk metadata + deterministic
                                      citation

  Scalability                         Background workers, modular
                                      services
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. High-Level Architecture

### 3.1 Components

Client → FastAPI Backend → Job Queue → Ingestion Worker → Storage
(DuckDB + FAISS)

Query API → Retrieval Engine → LLM Answer Engine → Response + Citations

------------------------------------------------------------------------

### 3.2 Subsystems

  Subsystem            Responsibility
  -------------------- ----------------------------
  API Layer            Upload, query, status
  Ingestion Pipeline   Parse, clean, chunk, embed
  Storage Layer        File store, DuckDB, FAISS
  Retrieval Engine     Hybrid search + reranking
  Generation Engine    Prompt + LLM answer
  Workers              Background ingestion

------------------------------------------------------------------------

## 4. Technology Stack (Frozen)

### 4.1 Programming Language

-   Python 3.10+

### 4.2 Backend

  Component    Tool
  ------------ ----------------------------------
  API          FastAPI
  Workers      Python multiprocessing / asyncio
  Queue (v1)   In-memory Queue
  DB           DuckDB
  File Store   Local filesystem

### 4.3 Ingestion

  Task                 Tool
  -------------------- --------------------------------
  PDF parsing          pdfplumber
  OCR fallback         PaddleOCR or Tesseract
  CSV parsing          pandas
  Cleanup              custom rules
  Chunking tokenizer   HuggingFace tokenizer from LLM

### 4.4 Models

  Task               Model
  ------------------ --------------------------------------
  Embeddings         BAAI/bge-small-en-v1.5
  Reranker           cross-encoder/ms-marco-MiniLM-L-6-v2
  Answer LLM (GPU)   Qwen2.5-7B-Instruct
  Answer LLM (CPU)   Qwen2.5-3B-Instruct

### 4.5 Retrieval

  Method   Tool
  -------- ------------------
  Dense    FAISS
  Sparse   BM25 (rank-bm25)
  Rerank   Cross-encoder

------------------------------------------------------------------------

## 5. Data Design

### 5.1 File Registry Table

Columns: - file_id (VARCHAR) - filename (VARCHAR) - path (VARCHAR) -
status (VARCHAR) - uploaded_at (TIMESTAMP)

### 5.2 Chunk Schema

Each chunk stores:

-   chunk_id (UUID)
-   file_id (UUID)
-   file_name (string)
-   source_type (pdf/csv)
-   page (int, nullable)
-   row (int, nullable)
-   text (string)
-   token_start (int)
-   token_end (int)

### 5.3 Retrieval Output

-   chunk_id
-   score
-   method (dense/sparse/rerank)

### 5.4 API Response

-   answer (string)
-   citations:
    -   file
    -   page or row

------------------------------------------------------------------------

## 6. Functional Requirements

### 6.1 Upload

-   Accept PDF and CSV
-   Store file on disk
-   Register in DB
-   Trigger background ingestion

### 6.2 Ingestion Pipeline

Steps: 1. File fingerprint and deduplication 2. File type detection 3.
PDF: - Extract text per page - OCR if low text detected 4. CSV: - Each
row converted to sentence 5. Text cleanup 6. Token-based chunking 7.
Save chunks to DuckDB 8. Generate embeddings 9. Insert into FAISS

### 6.3 Query Processing

Steps: 1. Normalize query 2. Dense search (FAISS) 3. Sparse search
(BM25) 4. Merge candidates 5. Rerank 6. Confidence gate 7. Context
assembly 8. LLM answer generation 9. Citation mapping

### 6.4 Confidence Gate Rules

System must refuse to answer if: - Top rerank score \< 0.35 - Retrieved
chunks \< 2

------------------------------------------------------------------------

## 7. Non-Functional Requirements

### 7.1 Performance

  Operation       Target
  --------------- --------------
  Query latency   \< 2 seconds
  Ingestion       asynchronous
  Vector search   \< 50 ms

### 7.2 Reliability

-   Failed ingestion must not corrupt DB
-   Partial ingestion must be rolled back

### 7.3 Security (v1)

-   API token protection
-   No public file listing

------------------------------------------------------------------------

## 8. Team Task Distribution

### Member A --- Ingestion

-   PDF + OCR
-   CSV normalization
-   Chunking
-   Embeddings
-   FAISS indexing

### Member B --- Retrieval & LLM

-   BM25
-   Dense retrieval
-   Reranker
-   Confidence gate
-   Prompt design

### Member C --- Backend & Infrastructure

-   FastAPI
-   Workers
-   Storage
-   Deployment

------------------------------------------------------------------------

## 9. Step-by-Step Implementation Plan

### Phase 1 --- Infrastructure (Day 1--2)

1.  Create project structure
2.  Setup FastAPI
3.  Upload API
4.  File storage
5.  File registry DB
6.  Worker queue
7.  Ingestion stub

Deliverable: - Upload works - Worker updates status

### Phase 2 --- Ingestion (Day 3--5)

1.  Integrate pdfplumber
2.  OCR fallback
3.  CSV row normalization
4.  Cleanup rules
5.  Tokenizer loading
6.  Chunking logic
7.  Chunk DB insert
8.  Embedding generation
9.  FAISS index save

Deliverable: - Chunks and embeddings stored

### Phase 3 --- Retrieval (Day 6--7)

1.  Build BM25 index
2.  FAISS dense retrieval
3.  Merge candidates
4.  Reranker scoring
5.  Confidence gate
6.  Context assembly

Deliverable: - Relevant chunks returned

### Phase 4 --- LLM Integration (Day 8)

1.  Prompt template
2.  LLM inference
3.  Citation formatting

Deliverable: - Correct grounded answers

### Phase 5 --- Testing & Optimization (Day 9--10)

1.  Hallucination tests
2.  Latency profiling
3.  Chunk size tuning
4.  Threshold tuning

Deliverable: - Stable MVP

------------------------------------------------------------------------

## 10. Risks and Mitigation

  Risk                 Mitigation
  -------------------- --------------------------
  Bad PDF extraction   OCR fallback
  Hallucination        strict gate + reranker
  Latency              reduce top-k + small LLM
  Schema drift         freeze contracts

------------------------------------------------------------------------

## 11. Future Extensions

-   User-based access control
-   Cloud vector DB
-   Query caching
-   Multilingual embeddings
-   Web UI frontend
