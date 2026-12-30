# Turn a disagreement into a usable rule

## Availability rubric

**Version 1** · “Availability is correct.” One reviewer checks product-level stock. Another checks the specific variant.

**Version 2** · “When an answer says a variant is available, is there current evidence of positive stock for that variant at the specified location at the time of the offer?”

| Situation | Decision | Reason |
|---|---|---|
| Black M, same location, one unit in stock | Pass | Variant, location, and time match |
| Black M sold out, black L available | Fail | Aggregate product inventory is insufficient |
| The assistant only asks for a size | Not applicable | There was no stock claim |
| A logging error removed the inventory event | Insufficient evidence | Recover the missing event |
| The record is complete and the assistant claimed stock without checking any valid source | Fail | The lack of support is observable |

Store one row per vote with `trace, criterion, version, reviewer, label, evidence, date`. Store `trace, criterion, version, final decision, owner, rule change` separately. Measure disagreement about applicability before excluding cases.

## Compute agreement for two reviewers

Rows are reviewer A's votes and columns are reviewer B's. Pass comes first.

| A / B | Pass | Fail |
|---|---:|---:|
| Pass | 42 | 3 |
| Fail | 2 | 3 |

Observed agreement is 45/50 = 0.90. Expected agreement from the marginals is (45×44 + 5×6)/50² = 0.804. Kappa is (0.90 − 0.804)/(1 − 0.804) ≈ 0.490. The five disagreements matter because there are few failures.

```python
def agreement(pp, pf, fp, ff):
    if not all(type(v) is int and v >= 0 for v in (pp, pf, fp, ff)):
        raise ValueError("Expected four nonnegative integer counts")
    n = pp + pf + fp + ff
    if not n:
        return None, None
    expected = (pp + pf) * (pp + fp) + (fp + ff) * (pf + ff)
    kappa = None if expected == n*n else (n*(pp+ff) - expected)/(n*n - expected)
    return (pp+ff)/n, kappa

assert round(agreement(42, 3, 2, 3)[1], 3) == 0.490
assert agreement(10, 0, 0, 0) == (1.0, None)
assert agreement(0, 0, 0, 0) == (None, None)
```

When both reviewers always use the same single label, observed agreement can be perfect while kappa is undefined. Document the limitation and seek cases from the other class. Keep any enriched set separate from traffic prevalence estimates.

## Alignment notes

```md
| Criterion | Disputed IDs | Interpretations | Exact change | Boundary case | Owner | New batch and result |
|---|---|---|---|---|---|---|
```

The goal is for a new reviewer to decide the next case consistently. A majority vote alone leaves the ambiguity in place.
