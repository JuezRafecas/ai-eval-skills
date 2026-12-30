# Estimate a pass rate with an imperfect judge

Use paired human and judge verdicts from a held-out test plus predictions from the same judge on a new batch. Keep the definition of pass and the unit of analysis fixed. Check whether conditional error rates transfer across versions, languages, difficulty levels, and channels. If they differ substantially, recalibrate or analyze groups separately.

## Worked example

| Human / judge | Pass | Fail |
|---|---:|---:|
| Pass | 90 | 10 |
| Fail | 20 | 80 |

The judge has TPR = 90/100 = 0.90 and TNR = 80/100 = 0.80. In another batch the judge passes 760/1,000 = 0.76. The expected observed fraction is `TPR × true_rate + (1 − TNR) × (1 − true_rate)`.

Solving for `true_rate` gives `(observed + TNR − 1) / (TPR + TNR − 1)`, or 0.80. This estimates a proportion. Individual labels remain uncertain.

## Reproducible calculation

This standard-library Python example applies the Rogan–Gladen correction and a percentile bootstrap conditional on the observed batch. It holds the new batch's observed proportion fixed and resamples human and judge verdicts **as pairs**. This implementation assumes independent pairs sampled without fixed class quotas. For repeated observations per user or session, resample whole groups. For fixed class quotas, preserve those counts in each replicate.

```python
from random import Random
from statistics import quantiles

def correct_rate(pp, pf, fp, ff, passed, total, replicates=5000, seed=17):
    # Human verdict first, judge verdict second. P = pass, F = fail.
    counts = (pp, pf, fp, ff)
    if any(type(x) is not int or x < 0 for x in (*counts, passed, total, replicates)):
        raise ValueError("Invalid counts")
    if not total or passed > total or replicates < 100:
        raise ValueError("Check the batch and replicate count")
    observed = passed / total

    def estimate(a, b, c, d):
        if a+b == 0 or c+d == 0:
            return None
        tpr, tnr = a/(a+b), d/(c+d)
        margin = tpr + tnr - 1
        if margin < 0.05:
            return None
        return (observed + tnr - 1) / margin

    def clip(x):
        return max(0.0, min(1.0, x))

    point = estimate(*counts)
    if point is None:
        raise ValueError("Missing class or insufficient judge discrimination")
    rng = Random(seed)
    samples = []
    for _ in range(replicates):
        votes = rng.choices(range(4), weights=counts, k=sum(counts))
        rate = estimate(*(votes.count(i) for i in range(4)))
        if rate is not None:
            samples.append(clip(rate))
    if len(samples) < 2:
        raise ValueError("Too few usable bootstrap samples")
    q = quantiles(samples, n=1000, method="inclusive")
    return dict(raw=observed, unclipped=point, corrected=clip(point),
                interval95=(q[24], q[974]), discarded=replicates-len(samples))

result = correct_rate(90, 10, 20, 80, 760, 1000)
assert abs(result["corrected"] - 0.8) < 1e-9
print(result)
```

With these inputs the approximate 95% interval is 73.6% to 88.1%. A minimum target of 79% is inside the interval. The point estimate clears it, but the lower bound does not.

The 0.05 cutoff avoids an unstable division. Passing it alone does not establish reliability. Retain the value before clipping to [0, 1]. If it falls outside those bounds, a class is missing, or many replicates are discarded, investigate before deciding.

This interval reflects calibration uncertainty under the stated assumptions. To extrapolate to future traffic, also resample the target batch independently according to its design and check for drift and dependence. With sparse data or zero observed errors, bootstrapping can understate risk.
