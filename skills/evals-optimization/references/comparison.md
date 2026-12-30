# Experiment worksheet

## Decision and limits

```md
- Task, segment, and observed error
- Isolated change and expected mechanism
- Baseline, candidate, development set, and confirmation set
- Critical criteria and acceptable margin per criterion
- Time window, repeats, unit, currency, and price source
- Owner, stop conditions, and recoverable version
```

| Outcome | Baseline | Candidate | Difference | Evidence and limitations |
|---|---:|---:|---:|---|
| Eligible and resolved tasks | | | | |
| Critical regressions by segment | | | | |
| Total cost per started task | | | | |
| Total cost per resolved task | | | | |
| End-to-end p50 and p95 latency | | | | |
| Escalated or retried requests | | | | |
| Human review and maintenance | | | | |

Count the cost of all attempts. Divide by unique resolved tasks for cost per resolution. If none were resolved, report cost and leave the ratio undefined. Compute percentiles from complete request durations. Adding component percentiles does not yield end-to-end percentiles.

## Verify cost drivers

- **Tokens.** Separate uncached input, cache reads, cache writes when applicable, and output. Use billing units and prices from the available contract. Avoid double-counting tokens included elsewhere.
- **Cache.** Move stable headers before dates, IDs, and variable examples. Measure actual token reuse on cold and warm runs. Preserve user and store isolation. Prefix reuse does not authorize reusing an answer with outdated stock.
- **Batching.** Measure time to results, partial failures, reprocessing cost, and deadline compliance.
- **Tuning or distillation.** Include example generation and validation, training, idle serving capacity, maintenance, and model replacement. Separate training examples from acceptance tests.

## Worked comparison

For 1,000 sample queries, A costs 20 units and resolves 900. B costs 18 and resolves 720. Cost per resolution rises from 0.0222 to 0.025. Average call cost drops, but cost per resolution rises 12.5% and resolution drops 18 percentage points. Reject B if maintaining resolution was required.

At comparable quality, calculate break-even volume as incremental fixed cost for the period divided by variable savings per task. If unit savings are zero or negative, they cannot recover a positive fixed cost. Show sensitivity to volume and separate transition expenses from steady-state operation.
