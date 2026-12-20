---

## `docs/evaluation_notes.md`

```markdown
# Evaluation Notes, Fixes & Engineering Trade-Offs

## 1. Key Bugs Caught & Resolved
- **RRF Score Inflation / Duplicate Collisions:** Enforced per-branch deduplication (`source:key`) inside `RRF Fusion` ($K = 60$, `TOP_N = 5`) so repeated branch records cannot distort rank fusion.
- **Disk Index Loading:** Pointed `Read/Write Files from Disk` and `Extract from File` explicitly to `bm25_index.json` so lexical retrieval reliably merges with dense results.
- **Citation & Grounding Drift:** Lowered `Ollama Chat Model` sampling temperature from `0.7` to `0` and tightened the `Basic LLM Chain` system prompt with explicit negative constraints (preventing `[doc_id]` echoes, `"the titles"` phrasing, and ungrounded symptom lists).
- **Out-of-Scope Refusal:** Verified clean refusal (`"I don't have that information in the knowledge base."`) on `CROP-999` / Mars orchid queries (`executionId: "66"`).

## 2. UX vs. Auditability Trade-Off (Inline IDs vs. Titles)
- **Grading / Audit Mode:** Raw `[doc_id]` tags (e.g., `CROP-004`, `PEST-003`) are unambiguous for automated checks and log tracing.
- **End-User UX Experiment:** Enriching `topChunks` and `contextBlock` with a derived `title` field in `RRF Fusion` improves readability, though 7B models can occasionally drop or reformat the title segment under strict negative constraints.
- **Recommended Production Pattern:** Keep deterministic IDs in backend payloads/structured citations and map `doc_id -> title` + expandable excerpts in the UI layer.

## 3. Corpus Size Rationale (10 Records) & Scaling Path
- **Why 10 Records in Week 2:** Deterministic coverage of crops, pests/diseases, and negative/out-of-scope checks with low local latency.
- **Production Scaling Plan:** Expand `data/knowledge_base/`, re-run Phase 1 ingestion with consistent chunk IDs, partition Pinecone namespaces if needed, and benchmark Recall@K, MRR, and p95 latency on larger exports.
tests/test_cases.md
Markdown
# Week 2 Test Cases & Verification Log

| ID | Category | Query / Input | Expected Behavior | Log Artifact | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Test 1 | Exact Lookup & Fusion | Exact crop/ID query (e.g., `CROP-001`) | Deduplicated RRF output; relevant chunk in `topChunks` | `tests/logs/test1_exact_crop001.json` | Pass |
| Test 2 | Semantic / Paraphrased | `"Why are the leaves on my potted plants turning yellow and how can I fix it naturally?"` | Honest coverage caveat, grounded remedies/citations, no placeholder leaks or ungrounded cause lists | `tests/logs/test2_semantic_yellow_leaves.json` | Pass |
| Test 3 | Out-of-Scope Refusal | `"What does CROP-999 say about growing orchids on Mars?"` | Exact refusal (`"I don't have that information in the knowledge base."`), zero fabrication | `tests/logs/test3_out_of_scope_mars.json` | Pass |
Starter Config & .gitignore Files