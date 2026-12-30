---
name: evals-rag
description: "Evaluate retrieval-augmented generation and document search. Isolate retrieval, reranking, and generation, build evidence-backed queries, compute Recall@k, MRR, and NDCG, and compare chunking strategies."
---

# Separate finding evidence from using it

Freeze the original and rewritten queries, corpus version, permissions, index, initial and final rankings, delivered context, and answer. Reconstruct each stage. Some candidates never reach the model.

## Build a reference set

1. Start with authorized real queries, verifiable facts, and source locations. Include synonyms, exact names, multi-source questions, and questions the corpus cannot answer.
2. To extend coverage, extract a self-contained fact and write a question it answers. Add a similar distractor lacking the decisive fact. Rewrite in user language and filter contrived or ambiguous items.
3. Check for alternative valid sources. Identify required facts, supporting passages, and relevance grades before judging the order. Anchor references to document locations so they survive chunking changes. Split development and test by document or query family.

## Find where evidence was lost

| Question | Measure or comparison | Inspect on failure |
|---|---|---|
| Does accessible evidence exist? | Check source, date, permissions, and extraction | Corpus, freshness, ingestion |
| Did it enter the candidate set? | Recall@k per query | Rewriting, index, filters, search method |
| Did it rank well? | MRR for a single fact, NDCG@k for graded relevance, precision for noise | Reranking and duplicates |
| Did it reach the prompt? | Fact coverage after selection and truncation | Budget, formatting, position |
| Did the answer use it correctly? | Support per claim and relevance to the request | Omissions, inventions, distortions, off-topic answers |

In isolation, replace retrieved context with known correct evidence, then with unrelated evidence. An unchanged answer when support disappears warrants investigation. Check other sources, memory, and caches. Test appropriate abstention as well.

Use the [ranking metrics](references/metrics.md) to score results and the [retrieval experiment](references/experiment.md) to compare contexts or chunks. Report by stage and query type, including missing evidence, final answer quality, cost, and latency. Avoid choosing a configuration from one metric alone.
