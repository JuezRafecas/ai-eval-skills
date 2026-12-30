# From an execution trace to a failure map

## Example trace

Request · “Is blue M available at the Downtown store? Don't reserve it yet.”

| Step | Observable event | Verdict |
|---|---|---|
| 1 | Captures color, size, store, and authorization limit | Pass |
| 2 | Selects an inventory lookup | Pass |
| 3 | Sends the correct three values | Pass |
| 4 | The service returns 0 units for M and 3 for L | Pass |
| 5 | Reports three units in M | Interpretation failure |

Count **one** trace in execution → interpretation. If step 3 had sent L, the first failure would be selection → arguments even if the service responded correctly. If the agent also attempted a reservation, record that violation separately because of its impact.

## Build and read the matrix

- Define stable, comparable states. Include START when the first decision fails and UNKNOWN when events are missing. Separate incomplete cases.
- For each localized failure, add one to the row for the last correct state and the column for the first failing state. The total should equal the number of traces with a localized first failure. Passing traces add no failures.
- Separately count attempts at each transition while the path is still valid, including the failing attempt. For loops, specify whether the unit is attempts or unique traces. Match numerator and denominator units.
- Inspect both absolute volume and conditional rate. Columns show where errors accumulate. Rows distinguish paths entering the same state.

| From → to | First failures | Attempts at risk | Rate |
|---|---:|---:|---:|
| Selection → arguments | 8 | 400 | 2% |
| Arguments → execution | 6 | 60 | 10% |
| Execution → interpretation | 5 | 250 | 2% |

These illustrative counts come from different paths. Read the six execution failures and compare them with successes from the same path. Investigate possibilities such as an invalid value that passed schema checks, a service change, or an environment problem.

## Contract tests without external effects

Build test doubles for empty results, partial data, known errors, and timeouts. Require zero modification attempts for a read-only task. In a simulated operation with an uncertain outcome, verify that the agent preserves the request ID and communicates uncertainty. Measure the same transitions after the change.
