# Run a review session

## Time budget

For a 45-minute session, reserve five minutes for open questions. If the measured median is two minutes per case, plan for about 20 and check the actual pace. Try 10 alerts, six disagreements, and four random cases. If the team already inspects every flagged failure, spend more time outside the alerts.

Draw the random sample from the full population first. Preserve membership even when an alert overlaps and fill the remaining queues without duplicate work. Reserve a shared sample for independent ratings when measuring agreement.

## Recommendation review screen

```text
Case T-018                 7 of 20                    Saved
Request                    | Response and product cards
Black M, up to $50         | Black M, $46. Estimated delivery tomorrow.
Available evidence         | Select text or open variant details
Variant, stock, deadline   | Lookup sequence and results
---------------------------------------------------------------
Current criterion and boundary example
[P] Pass    [F] Fail    [I] Insufficient evidence    [D] Defer
Optional label · Free-text note · Selected evidence
Previous · Undo · Next · Back to group
```

Disable labeling shortcuts while typing notes. Use visible control names alongside color. If saving fails, keep the edit visible and allow a retry without duplicating the vote.

## Annotation structure

```md
| Case ID | Turn or field | Reviewer alias | Rubric version | Vote | Note | Evidence | Supersedes | Date |
|---|---|---|---|---|---|---|---|---|
```

Keep sampling origin and judge predictions in a separate view. When a rule changes, identify affected cases without overwriting original votes.

## Usability test

Ask a reviewer to assess an obvious case, find a similar one, defer an ambiguous decision, revise a previous label, and return to the group. Compare time and mistakes against the existing tool using equivalent cases in alternating order.

Measure median and p90 review time, fraction lacking evidence, lost saves, agreement on shared items, and fraction of findings with follow-up. If speed improves but consistency drops, investigate suggestion bias or lost context. For prompt refinement, group original notes, propose an edit, and show paired outputs on reserved cases.
