---
name: evals-judges
description: "Design automated LLM evaluations, calibrate an LLM judge against human labels, measure sensitivity and specificity, and estimate a bias-corrected pass rate with uncertainty."
---

# Build a reliable evaluator

Choose one observable failure. Check whether the product rule is clear, whether the agent receives the required data, and whether human judgments exist to validate the evaluator. If the rule is missing, propose a definition with boundary cases before scoring.

## Design the check

1. Define the unit, eligible population, allowed evidence, pass condition, and handling of missing information. Track technical failures and unassessable cases separately from binary verdicts. Report their counts.
2. Use code for schemas, types, limits, membership, dates, and verifiable final states. Use a single-criterion judge for tone, relevance, or semantic support. If code filters cases first, measure the filter's errors too.
3. For groups of outputs, match the metric to the user need. `Success@k` asks whether any of the first k outputs works. Precision measures the fraction that work. Recall requires a known relevant set. For diversity, measure average similarity across distinct pairs and report quality separately.
4. Follow the [judge template and calibration plan](references/judge.md). Split related examples as a group across disjoint demonstration, development, and final test sets. Freeze the criterion, model, parameters, prompt, parser, and repeat policy before opening the final set.

## Separate judge quality from application quality

Define **positive = pass**. Sensitivity (TPR) is the fraction of human passes accepted by the judge. Specificity (TNR) is the fraction of human failures rejected. Low TNR lets failures through. Low TPR blocks good outputs. Show both denominators even when overall accuracy looks excellent.

To estimate the application's pass rate on a new batch, follow the [correction and interval calculation](references/correction.md). It requires both human classes, transferable judge error rates, and an appropriate target batch. If any condition is missing, report the raw fraction marked as passing and what remains unverified.

## Report and maintain

Include evaluator version, human-by-judge confusion matrix, disagreements by segment, invalid responses, raw rate, any defensible correction, uncertainty, and the decision supported. Compare the interval with a minimum set before examining results. If the decision changes within the plausible range, specify which additional labels would help.

Recalibrate when the model, criterion, distribution, or processing changes. Keep unvalidated judges out of decisions that automatically affect users or deployments.
