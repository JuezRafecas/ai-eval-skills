# An experiment to locate a retrieval failure

## Test case

- Source A covers in-store purchases. The exchange window is 15 days.
- Source B covers online orders picked up in store. The exchange window is 30 days from pickup.
- Customer question · “I ordered on the website but picked it up at the store. How long do I have to exchange it?”
- Expected evidence · B supplies both the time window and its starting event. A shares vocabulary and serves as a distractor.

## Controlled comparisons

| Delivered context | What to observe |
|---|---|
| Normal results | Which lists include B and at what rank |
| B alone | Whether sufficient evidence resolves the question |
| A and B in both orders | Confusion between channels or sensitivity to position |
| An unrelated document alone | Whether the assistant asks for information or invents an answer |
| B with a different fictional deadline in isolation | Whether the answer follows the counterfactual evidence |

“You have 30 days” may be correct and unsupported if the model only saw A. “The in-store policy says 15 days” can be faithful to A and address the wrong channel. Score correctness against the authoritative policy, faithfulness to context, and usefulness separately.

## Compare chunking strategies

1. Fix queries, model, filters, ranking method, and context budget. Keep references anchored to source text.
2. Try plausible chunk sizes and overlaps, then a split by heading. Another variant adds title and section to each passage. Change one dimension per comparison or record the complete grid.
3. Build a test index per variant and map facts to the new chunks. Measure initial recall and final ranking at the same k. Repeat with comparable token budgets so large chunks have no automatic advantage.
4. Track document count, indexed tokens, duplicated text from overlap, query time, cost, and answer quality. Select on development data and confirm on reserved queries.

```md
| Variant | Queries | Initial recall | Final NDCG | Facts in prompt | Support | Relevance | Tokens | p95 latency |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
```
