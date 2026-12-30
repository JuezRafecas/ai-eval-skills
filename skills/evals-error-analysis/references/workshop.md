# Trace workshop

## Generate inputs before traffic exists

| Dimension | Example values |
|---|---|
| Task | Recommend, substitute, compare |
| Shopper | Buying for themselves, buying a gift, repeat buyer |
| Challenge | No constraint, exact budget cap, correction, incomplete catalog |

Choose combinations that force different decisions. Prioritize plausible requests with a clear consequence. Keep rare, high-impact cases in a separate challenge set.

```text
Turn each row into a natural customer message. Preserve all constraints.
Vary wording and length without naming the category or suggesting an answer.
Flag inconsistent rows for review. Return the row ID and message.
```

Example · Substitute × gift × exact budget becomes “That one's sold out. It's for my brother and I can spend up to $40 including shipping.” Decide how the assistant should handle unknown shipping costs. Check whether the test environment lets the agent look them up.

## Record observations before suggesting categories

```md
| Query | Run | Source | Version | First problematic step | Reviewer's exact note | Impact | Open question |
|---|---|---|---|---|---|---|---|
```

Include successes. Avoid telling reviewers which failure you expect. When using a model to organize notes, ask it to cite supporting IDs for each grouping, leave uncertain items unassigned, and flag groups that may require different fixes.

## Define a failure dictionary

- **B · Over budget.** Include offers presented as suitable when the known total exceeds the cap. Exclude alternatives explicitly marked as over budget when policy allows them. Use a separate criterion for unknown shipping.
- **S · Unsupported stock claim.** Include positive availability claims without current evidence in a complete trace. Exclude “I'll check.” Mark a truncated record as unassessed.

A missing shipping quote and an arithmetic error can both produce an expensive offer. Split the labels if the fixes belong in different components.

## Check what relabeling changes

Suppose reviewers checked both B and S in four complete, eligible traces from a targeted sample.

| Trace | Observation | B | S |
|---|---|---:|---:|
| T1 | Exceeds the cap, then promises availability | 1 | 1 |
| T2 | Promises availability without checking | 0 | 1 |
| T3 | Offers a valid option | 0 | 0 |
| T4 | Exceeds the cap | 1 | 0 |

Recording only the first failure would put S at 1/4. Checking S in every trace gives 2/4. Three of four traces have at least one failure, with four positive labels in total. Do not sum prevalence rates or extrapolate this targeted sample to traffic.
