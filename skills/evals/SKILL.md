---
name: evals
description: "Select and combine evaluation skills for LLM applications. Use for an end-to-end evaluation plan, a practical workshop, or a question that spans multiple kinds of evaluation."
---

# Evaluate an AI application

Start with the decision the user needs to make. If they have traces, inspect a small sample. If the behavior is still unclear, define what a good outcome looks like. For a self-contained exercise, open the [eight-trace workshop](references/workshop.md).

Select the closest task below and read only the supporting files that matter. Complete the requested work. For a specific request, skip the rest of the catalog.

## Choose a task

| Question | Skill | Deliverable |
|---|---|---|
| What should we evaluate first? | [`$evals-diagnosis`](../evals-diagnosis/SKILL.md) | Competing explanations, a discriminating test, and a first metric |
| What should the prototype record? | [`$evals-prototype`](../evals-prototype/SKILL.md) | Output contract, trace format, and test cases |
| What is going wrong in real examples? | [`$evals-error-analysis`](../evals-error-analysis/SKILL.md) | Observations, product-specific categories, and failure counts |
| Why do reviewers disagree? | [`$evals-rubrics`](../evals-rubrics/SKILL.md) | Decision rules, agreement measures, and cases to resolve |
| Which checks can run automatically? | [`$evals-judges`](../evals-judges/SKILL.md) | Evaluator, calibration plan, error rates, and uncertainty |
| When did the assistant lose the thread? | [`$evals-conversations`](../evals-conversations/SKILL.md) | Session, turn, memory, and robustness tests |
| Did retrieval or generation fail? | [`$evals-rag`](../evals-rag/SKILL.md) | Retrieval, ranking, chunking, and grounding measurements |
| Why did a tool-using agent fail? | [`$evals-agents`](../evals-agents/SKILL.md) | First deviation, transition matrix, and boundary tests |
| What broke between versions? | [`$evals-regressions`](../evals-regressions/SKILL.md) | Golden cases, monitoring, and incident response |
| How can experts review more effectively? | [`$evals-human-review`](../evals-human-review/SKILL.md) | Review queue, case view, and usability test |
| What explains a pattern across thousands of sessions? | [`$evals-trace-analysis`](../evals-trace-analysis/SKILL.md) | Segmentation, SQL, and a falsifiable hypothesis |
| Which change improves quality or reduces cost? | [`$evals-optimization`](../evals-optimization/SKILL.md) | Controlled comparison, cascade threshold, and cost per resolution |

## Combine skills when the question spans tasks

- **First evaluation.** Define the decision, instrument a prototype, review traces, and agree on the rubric before validating a judge. Without human labels, prepare a review batch and mark provisional judgments.
- **Incident investigation.** Find comparable traces, locate the earliest failure, and inspect the relevant conversation, retrieval, or tool path. Turn the confirmed behavior into a regression test.
- **Model migration.** Freeze a regression baseline, compare quality and cost, inspect fresh outputs, and recalibrate affected judges.

Carry the case ID, origin, period, version, unit, evidence, criterion, and review status across tasks. Keep synthetic examples, targeted cases, and representative samples distinct. Use sanitized data within the authorized scope. Separate observed results from proposed tests.

## Example requests

```text
$evals-error-analysis Read the attached JSONL. Distinguish queries, runs, and steps.
Prepare a sheet for reviewing the first deviation in each trace. If human notes
exist, group the failures and include examples and counterexamples.
```

```text
$evals-rag I have candidates, final context, and answers. Find where each
required fact was lost and propose a test that would confirm the diagnosis.
```

```text
$evals-optimization Compare these versions on the same requests. Include
retries, cost per resolution, p95 latency, and regressions by segment.
```

For the workshop, open the [answer key](references/solution.md) only after completing the exercise or when the user asks for the worked solution.
