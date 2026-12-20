# Week 2 — Hybrid RAG Gardening Agent (n8n + Ollama + Pinecone + BM25)

An end-to-end, reproducible Hybrid Retrieval-Augmented Generation (RAG) system for home container gardening, built in **n8n** with **local Ollama inference**, **Pinecone** dense retrieval, a **local BM25 index**, **Reciprocal Rank Fusion (RRF)**, and **sub-workflow execution logging**.

## Highlights & Engineering USP
- **Zero-Cloud-LLM Inference:** Runs `qwen2.5:7b` (`temperature: 0` for deterministic grading/citations) and `nomic-embed-text` locally via Ollama.
- **Dual-Index Phase 1 → Phase 2 Architecture:** Offline ingestion builds both lexical (`bm25_index.json`) and semantic (`Pinecone`) artifacts from one pipeline; online RAG fuses them in parallel.
- **Hardened RRF Fusion:** Deduplicates chunks per retrieval branch (`source:key`) at $K = 60$, extracts clean chunk `title` metadata for UX experiments, and assembles a structured `contextBlock`.
- **Verified Grounding & Refusal Discipline:** Tested across exact-ID retrieval, paraphrased semantic queries (eliminating ungrounded cause lists and placeholder leaks), and strict out-of-scope refusal.
- **Auditability + Telemetry:** Persists sanitized workflow JSONs, canvas screenshots, and `Success Logger` execution records.

## Repository Structure
```text
week2-hybrid-rag-gardening/
├── README.md
├── .gitignore
├── workflows/
│   ├── phase1_ingestion_pipeline.json
│   ├── phase2_online_hybrid_rag.json
│   └── success_logger_subworkflow.json
├── data/
│   ├── knowledge_base/
│   └── bm25_index.json
├── config/
│   ├── pinecone_schema.md
│   ├── ollama_models.md
│   └── system_prompts.md
├── tests/
│   ├── test_cases.md
│   └── logs/
│       ├── test1_exact_crop001.json
│       ├── test2_semantic_yellow_leaves.json
│       └── test3_out_of_scope_mars.json
└── docs/
    ├── phase1_ingestion.png
    ├── phase2_hybrid_rag.png
    └── evaluation_notes.md