# Calibrate a model cascade

A cascade pays for an inexpensive model on every request. When confidence is too low, it also pays for a reference model. A router selects the model up front. A routing mistake may get no second chance.

## Validate offline

1. Evaluate both models on the same calibration cases in an authorized environment. For discrete classes, define exact matches. For open answers, define task equivalence before comparing and validate the criterion.
2. When available, use label probabilities for simple classification. Check tokenization variants and missing probabilities. In open generation, treat self-reported confidence as a candidate signal. Check its empirical relationship with correctness.
3. Sort by confidence and group ties. Find the threshold with the most coverage that still meets the required agreement **among cases accepted by the inexpensive model**. Inspect sample size, uncertainty, and critical groups. If no useful threshold exists, compare against using the reference model directly.
4. Freeze the threshold. On a separate sample, measure coverage, escalation, disagreements, and quality against human labels. The reference model can also be wrong. Track shared failures and the latency of requests that use both models.

## Worked example

```python
def choose_threshold(bands, target):
    # Each tuple contains confidence, count, and matches with the reference.
    if not 0 <= target <= 1:
        raise ValueError("Target out of range")
    groups = {}
    for confidence, n, matches in bands:
        if not 0 <= confidence <= 1 or not 0 <= matches <= n or n <= 0:
            raise ValueError("Invalid band")
        prev_n, prev_ok = groups.get(confidence, (0, 0))
        groups[confidence] = prev_n+n, prev_ok+matches
    accepted = agreed = 0
    best = None
    for threshold in sorted(groups, reverse=True):
        n, ok = groups[threshold]
        accepted += n
        agreed += ok
        if agreed/accepted >= target:
            best = (threshold, accepted, agreed/accepted)
    return best

bands = [(0.95,40,40), (0.80,30,28), (0.60,30,22)]
assert choose_threshold(bands, 0.95) == (0.8, 70, 68/70)
assert choose_threshold([(0.9,1,1), (0.9,1,0)], 0.95) is None
```

With a 95% target, the inexpensive model handles 70/100 requests and matches the reference on 68/70. The remaining 30 escalate. If the second model returns exactly the reference answer, overall agreement appears to be 98/100. That includes all 30 escalations. Scoring the accepted subset avoids overstating the first model's performance.

Suppose each first call costs 0.002 units and each reference call costs 0.020. Expected variable cost per request is 0.002 + 0.30 × 0.020 = 0.008. The projected reduction is 60% against 0.020. Include infrastructure, calibration, different response lengths, retries, and latency before making a decision. This example selects a point estimate without a statistical guarantee.
