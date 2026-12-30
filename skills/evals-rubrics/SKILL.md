---
name: evals-rubrics
description: "Write rubrics for human review of AI outputs, align annotators, and measure inter-rater agreement with kappa or alpha. Use to resolve disagreements or create human reference labels."
---

# Make a rubric reproducible

Identify who has authority over each criterion. A single expert can be enough when they know the domain, can make decisions, and can handle the volume. Document scope and repeat anchor cases to detect drift. Use collaborative review when perspectives differ or several people share the workload.

## Calibrate human judgments

1. Assign reviewers, a facilitator, and an owner for exceptions. Write one binary question per failure. Define allowed evidence, a pass, a fail, a boundary case, and how to handle insufficient information.
2. Choose a shared pilot of representative and borderline traces. A practical starting range is 20–50. Have reviewers label independently, without seeing peer votes, shared model suggestions, or reference labels. Preserve original votes.
3. Match by ID, rubric version, and criterion. Measure agreement for each criterion **before discussion**. Include the contingency table, sample size, each reviewer's label distribution, coverage, and specific disagreements. Aggregating criteria can hide ambiguity.
4. Group disagreements by ambiguous rule. Have the facilitator identify what evidence each person used, which phrase admits both readings, and which example or exception resolves them. Escalate policy questions to the owner. Keep unresolved cases pending.
5. Propose revised wording and test it on a fresh independent batch. Keep version, date, rationale, and adjudicated labels separate from individual votes. Revisit cases affected by changed criteria.

## Choose a measure

| Design | Measure |
|---|---|
| Two reviewers, same items, unordered categories | Cohen's kappa plus raw agreement |
| Several reviewers, fixed number of interchangeable ratings per item | Fleiss' kappa |
| Two reviewers, ordered categories with justified distances | Weighted kappa with documented weights |
| Uneven coverage or missing labels | Krippendorff's alpha with an appropriate distance function and missingness report |

Use the [agreement worksheet](references/agreement.md) for a numerical example. A kappa around 0.6 can serve as a starting point for discussion. Consider prevalence, error costs, and sample size before treating a criterion as reliable. For an automated judge evaluated against adjudicated labels, measure sensitivity and specificity.

Deliver the versioned rubric, human reference set, unresolved changes, and agreement report. Include a plan to reassess anchor cases blindly over time.
