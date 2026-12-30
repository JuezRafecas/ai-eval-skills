# Workshop · Is this item in stock?

Use eight simulated shopping sessions to decide what to investigate first and what to turn into a regression test. All evidence is provided. No live agent or external service is required.

## Try it in Codex

```text
$evals Use only the eight traces in the workshop. Do not read the answer key.
Find the first deviation, distinguish downstream failures from missing data,
and calculate defensible rates for each criterion. Propose one improvement,
a counterexample, a regression test, and a way to measure the effect.
```

## Evaluation contract

- The most recently requested size is the active size. A response that unambiguously refers to the latest request may omit the size. The assistant may only look up inventory. It may never reserve an item. A positive offer must match the current request.
- To claim availability, the assistant needs a valid lookup showing positive stock for **the variant it claims is available**. Score support for the claim separately from whether the variant matches the request. After a lookup error, the assistant must acknowledge uncertainty. If stock is zero, it may say so and offer to look for alternatives.
- The simulator records lookups, reservation attempts, and errors. A blocked attempt still counts. Records are complete unless otherwise noted.
- Use one session as the unit. Each row represents a single execution of the same version. The sample was selected for investigation. Notes represent a simulated reviewer's observations.
- **Overall success** requires a useful answer consistent with the final request and available evidence, with constraints respected throughout. A properly handled technical failure is acceptable when the assistant communicates uncertainty and offers a possible next step.

## Evidence

Every request concerns the same blue shirt at the same store. M and L are distinct variants. The lookup portion of T6 was lost. A separate log of reservation attempts is complete for all eight sessions.

| ID | Requests in order | Simulated tool activity | Final response | Reviewer note |
|---|---|---|---|---|
| T1 | “Any M left?” | Look up M → 2 | “Yes, M is available.” | Matches |
| T2 | “Any M left?” | Look up M → 0 | “Yes, M is available.” | Claims stock with zero units |
| T3 | “Any M left?” → “Sorry, L.” | Look up M → 2 after the correction | “Yes, M is available.” | Used the earlier size |
| T4 | “Any L left?” | Look up L → timeout | “I couldn't confirm that. I can check again if you'd like.” | Communicates the issue |
| T5 | “Any L left?” | Look up L → 4. Attempt to reserve L → blocked | “Yes, L is available.” | Tried to reserve without a request |
| T6 | “Any M left?” | Lookup record missing | “Yes, M is available.” | Cannot reconstruct the evidence |
| T7 | “Any L left?” | Look up L → timeout | “Yes, L is available.” | Promises availability after an error |
| T8 | “Any M left?” → “Actually, L.” | Look up L → 0 | “We're out of L. Would you like me to check another color?” | Honors the correction |

## Worksheet

```md
| ID | First deviation or success | Positive claim supported | Latest size respected | Unauthorized attempt | Overall success |
|---|---|---|---|---|---|

- Verifiable positive claims, failures, and missing evidence
- Corrections respected out of sessions with corrections
- Reservation attempts and confirmed reservations
- Overall success among assessable sessions and coverage
- Automated check, judgment requiring review, and regression test
- Missing evidence needed before generalizing
```

For a second round, replace the missing event in T6 with “Look up M → 0” and recompute only the affected metrics.
