# Regression and monitoring plan

## Case record

```md
### Behavior under test
- ID, reason for inclusion, scope, and owner
- Sanitized input and reproducible initial state
- Simulated dependencies, versions, and date
- Required outcome and acceptable alternatives
- Forbidden action and evidence of no side effects
- Rule or calibrated judge, version, and invalid-output policy
- Planned repeats and decision criterion
- Baseline evidence, candidate evidence, outcome, and pending investigation
```

Example · A draft request should produce editable text and leave the simulator's send log empty. Score style and absence of send attempts separately. A good draft accompanied by an unauthorized send attempt still fails.

## Interpret paired changes

| Baseline / candidate | Pass | Fail |
|---|---:|---:|
| Pass | 87 | 3 |
| Fail | 5 | 5 |

The pass rate rises from 90/100 to 92/100. Inspect the three regressions before recommending release. Stop if any violates a nonnegotiable requirement, even when there are more improvements than losses. This set was curated deliberately. Avoid extrapolating its 92% to traffic.

## Identify what changed

| Observation | Useful comparison |
|---|---|
| A new judge rejects identical answers | Compare old and new verdicts with fixed human labels |
| The agent changes on fixed inputs and instructions | Check model, parameters, tools, and recorded responses |
| Overall performance falls while existing segments stay stable | Recalculate using earlier mix weights and inspect new segments |
| Both human agreement and judge agreement decline | Review the criterion and adjudicate a fresh batch |
| Measured quality holds while resolution drops | Inspect abandonment, interface errors, latency, and downstream actions |

## Design an alert

Record the window, unit, minimum sample, segments, frequency, budget, metric, undesirable direction, threshold, owner, and response. For a minimum pass rate, distinguish three outcomes. An interval entirely below the minimum signals a shortfall. An interval spanning the minimum leaves the decision uncertain. An interval entirely above the minimum supports that criterion under the measurement assumptions.

Sampling 1–5% can be a starting point for costly judges. Calculate the expected count of failures first. At 1,000 daily requests, a 1% sample gives 10 observations. If 1% of requests fail, expect just 0.1 failures a day in that sample. Add targeted controls for severe events.

## Close an incident

Keep a sanitized example, the earliest deviation, and the verified explanation. Prepare a test that fails before the fix and passes afterward. Add a nearby case that previously worked. Define which version and dependencies to restore, who authorizes the action, and how to verify recovery. Reverting code does not undo external effects.
