---
name: evals-trace-analysis
description: "Explore large LLM trace datasets with distributions, segmentation, clustering, and semantic search. Use to find anomalies and test hypotheses before attributing failures to a change."
---

# Turn a pattern into a testable hypothesis

Establish the unit of observation. Each row may represent a session, run, turn, or call. Reconcile IDs, duplicates, retries, versions, time windows, and missing values. If a join multiplies rows, fix the granularity before calculating rates.

## Explore

1. Build one row per unit with task, version, channel, duration, turns, calls, tokens, cost, user signal, and reviewed label where available. Document each field's origin. Keep missing feedback unknown.
2. Inspect distributions and tails before relying on averages. For two peaks, read examples from both. For outliers, try the 1st and 99th percentiles or fences at 1.5 interquartile ranges below Q1 and above Q3. Use them as leads for inspection.
3. Cross-tabulate outcomes by version, language, product, channel, length, and period. Show rates and counts. Check composition changes, seasonality, and reverse causality. A bad answer can trigger extra calls.
4. Group by the representation that fits the question. Inputs often group by intent. Tool sequences expose execution paths. Reviewer notes capture specific failures. Read representative, borderline, and random examples.

## Confirm or reject

- Start with one trace and search by ID, keywords, similarity, and specific attributes. Check true matches and misleading neighbors. If a model extracts features, validate them against a human-reviewed sample.
- Read a batch from a candidate group. Define an observable criterion and look for counterexamples inside and outside. Reading about 20 cases and checking whether 70–80% share the pattern can help gauge cohesion. Then test the rule on a fresh batch and a comparable control group.
- If the pattern holds, propose a category and design a controlled change that could falsify the explanation. Otherwise split the group or discard the hypothesis. Retain a random sample as well.

Report denominators, sanitized examples, limitations, and the next comparison. Use the [SQL and traffic mix example](references/analysis.md) to check for confounding. Coding assistants can search and summarize authorized data. Verify any explanation against the underlying evidence.
