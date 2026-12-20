# Week 2 Test Cases & Verification Log

| ID | Category | Query / Input | Expected Behavior | Log Artifact | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Test 1 | Exact Lookup & Fusion | Exact crop/ID query (e.g., `CROP-001`) | Deduplicated RRF output; relevant chunk in `topChunks` | `tests/logs/test1_exact_crop001.json` | Pass |
| Test 2 | Semantic / Paraphrased | `"Why are the leaves on my potted plants turning yellow and how can I fix it naturally?"` | Honest coverage caveat, grounded remedies/citations, no placeholder leaks or ungrounded cause lists | `tests/logs/test2_semantic_yellow_leaves.json` | Pass |
| Test 3 | Out-of-Scope Refusal | `"What does CROP-999 say about growing orchids on Mars?"` | Exact refusal (`"I don't have that information in the knowledge base."`), zero fabrication | `tests/logs/test3_out_of_scope_mars.json` | Pass |