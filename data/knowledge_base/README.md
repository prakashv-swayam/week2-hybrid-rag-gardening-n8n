# Gardening Knowledge Base (Curated 10-Record Evaluation Corpus)

This folder holds the raw, ground-truth source dataset used by **Phase 1 — Ingestion & Dual-Index Build** (`workflows/phase1_ingestion_pipeline.json`).

## Files
- **`gardening_kb_10_records.json`** — The exact array of 10 source objects (`doc_id`, `doc_type`, `title`, `text`) fed into both retrieval branches by the `Code in JavaScript` node in Phase 1.

## Schema
Each record in `gardening_kb_10_records.json` contains:

| Field | Type | Description |
| :--- | :--- | :--- |
| `doc_id` | `string` | Unique identifier used for deterministic lookup and inline citations (e.g., `CROP-001`, `PEST-003`) |
| `doc_type` | `string` | Category label (e.g., crop profile, pest/disease guide) |
| `title` | `string` | Human-readable record title extracted by `RRF Fusion` for `contextBlock` / UX readability |
| `text` | `string` | Full gardening reference content indexed for lexical and semantic search |

## How This Data Is Ingested (Phase 1 Pipeline)
1. **Load & Prepare:** The `Code in JavaScript` node reads/emits the 10 records from this dataset.
2. **Sparse Branch (Local BM25):**
   - `Build BM25 Index` tokenizes and computes term statistics over the records.
   - `Convert to File` serializes the index to JSON.
   - `Read/Write Files from Disk` writes `data/bm25_index.json` for fast offline lookup in Phase 2.
3. **Dense Branch (Pinecone):**
   - `Default Data Loader` + `Recursive Character Text Splitter` prepare document chunks and preserve metadata (`doc_id`, `doc_type`, `title`, `text`).
   - `Embeddings Ollama` (`nomic-embed-text`) generates vector embeddings locally.
   - `Pinecone Vector Store` upserts the vectors into index `gardening-kb`, namespace `gardening_v1`.

## Why 10 Curated Records?
This Week 2 submission intentionally uses a compact, deterministic 10-record corpus so reviewers can:
- Verify **exact-ID recall** (`CROP-001`), **paraphrased semantic grounding** (yellowing leaves), and **strict out-of-scope refusal** (`CROP-999` / Mars orchids) without noisy near-duplicates.
- Reproduce full ingestion and hybrid retrieval quickly on local hardware (`qwen2.5:7b` + `nomic-embed-text` via Ollama).

## Scaling Path
To expand beyond the 10-record evaluation set:
1. Append or replace records in `gardening_kb_10_records.json` (keeping `doc_id` unique).
2. Re-run `workflows/phase1_ingestion_pipeline.json` to regenerate `data/bm25_index.json` and upsert new vectors into Pinecone (using a new namespace or clean upsert strategy).
3. Benchmark `RRF Fusion` (`K = 60`, `TOP_N = 5`) latency and recall on the expanded corpus.