---
name: evals-optimization
description: "Improve LLM agent quality, cost, or latency through evaluation. Compare prompt, architecture, and model changes, measure caching and batching, and calibrate model cascades against routing alternatives."
---

# Choose a change and measure its value

Define the task, observed problem, and acceptance criteria. Identify a baseline, comparable inputs, critical criteria per segment, and cost and latency budgets. When evidence is missing, report a quantified hypothesis with visible assumptions and the test needed.

## Choose an intervention based on the first error

| Signal | First experiment | Watch for |
|---|---|---|
| The requirement was never stated | Clarify the instruction and add a boundary example | Overfitting or contradictions with other rules |
| Missing facts or tool misuse | Adjust retrieval, tool descriptions, schemas, or deterministic validation | Losses on other paths and new execution failures |
| One call mixes several tasks | Separate steps with testable intermediate contracts | Accumulated errors, latency, and total cost |
| Variable results despite a clear rule | Compare repeated samples, a verifier, or targeted human review | Correlated errors, verifier quality, and expense |
| A stable pattern persists and reliable labels exist | Compare prompt optimization, a different model, or fine-tuning on an independent test | Maintenance, serving infrastructure, and drift |

Read failed traces alongside the prompt that was actually sent. Exclude reserved families from dynamically selected examples. Before training, check whether supplying the correct data resolves the error. Consider supervised tuning for input-output pairs, preference tuning for comparisons, and distillation to transfer a measured behavior to a smaller model.

## Reduce costs while preserving outcomes

1. Break down cost by step, input and output tokens, cache reads and writes, retries, tools, and human review. Measure per resolved task as well as per call.
2. Remove redundant context and unnecessary output. Keep a stable shared prefix and put dynamic data later. Check actual billed cache hits. For deferrable work, compare batch costs and completion deadlines.
3. Try smaller models by task. For routing before generation, measure misrouting. For escalation after an initial answer, include cumulative costs. Use the [cascade calibration exercise](references/cascade.md).
4. Select on development data and confirm once on reserved cases. Review critical tasks, human judgments, resolution rate, cost, and p50/p95 latency. Read fresh traces because the failure distribution may have changed.

Use the [cost comparison worksheet](references/comparison.md). Separate measured test savings, projected savings, and realized operating savings. Recommend proceeding, rejecting the change, or collecting more evidence. State when to revert.
