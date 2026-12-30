# Ranking metrics with a reproducible example

Define the relevant unit before counting. The example counts each document once and treats any positive gain as relevant. Empty positions contribute zero if fewer than k items are returned.

| Metric | Per-query calculation | Use |
|---|---|---|
| Precision@k | Relevant items in the first k positions / k | Detect excess context |
| Recall@k | Retrieved relevant items / all known relevant items | Find missing evidence when several sources matter |
| Hit@k | 1 if any relevant item appears, 0 otherwise | Check whether at least one option was found |
| Reciprocal rank@k | 1 / position of the first hit, or 0 | Reward early access to the first useful fact |
| NDCG@k | Discounted gain / gain of the ideal order | Prioritize the most useful evidence |

Average reciprocal rank across queries to get MRR. For NDCG this example uses linear gain and a discount of `1/log2(position + 1)`. The ideal ranking considers **all** judged documents for the query. If only one possible passage is known, report retrieval of that passage and flag incomplete coverage.

## Example

Relevant documents A, B, and C have grades 3, 2, and 1. X was judged irrelevant. The returned order is X, B, A. At k = 3, precision and recall are both 2/3. Hit is 1 and reciprocal rank is 1/2. The ideal order is A, B, C.

```python
from math import log2, isclose

def ranking(ids, grades, k):
    if type(k) is not int or k < 1 or any(v < 0 for v in grades.values()):
        raise ValueError("Check k and relevance grades")
    top = ids[:k]
    if len(set(top)) != len(top):
        raise ValueError("Define the unit and resolve duplicates before scoring")
    gains = [grades[item] for item in top]  # An unjudged ID needs review.
    relevant = sum(v > 0 for v in grades.values())
    if not relevant:
        return None  # Evaluate abstention separately.
    hits = [i for i, v in enumerate(gains, 1) if v > 0]
    def dcg(values):
        return sum(v/log2(i+1) for i, v in enumerate(values, 1))
    ideal = sorted(grades.values(), reverse=True)[:k]
    return dict(precision=len(hits)/k, recall=len(hits)/relevant,
                hit=int(bool(hits)), rr=1/hits[0] if hits else 0,
                ndcg=dcg(gains)/dcg(ideal))

grades = {"A":3, "B":2, "C":1, "X":0}
r = ranking(["X","B","A"], grades, 3)
assert r["rr"] == 0.5 and r["recall"] == 2/3
assert isclose(ranking(["A","B","C"], grades, 3)["ndcg"], 1)
assert ranking(["X"], grades, 3)["rr"] == 0
print(r)
```

Document how duplicates and unjudged results were handled. If several passages support the same fact, add coverage by fact to avoid rewarding three copies of one sentence. Separate missing judgments from verified absence of an answer in the corpus.
