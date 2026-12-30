---
name: evals-regressions
description: "Design regression tests and monitoring for LLM applications. Build a golden set, compare model or prompt changes, define runtime checks, and distinguish agent, judge, and traffic drift."
---

# Catch regressions and discover new failures

Identify the baseline and candidate. Record code, exact model where available, rendered prompt, index, tools, parameters, evaluator, rubric, and data. For aliases, record the date and the limitation. Designing a check does not authorize running CI, deploying, or changing traffic.

## Before release

1. Curate a golden set of core tasks, reproducible incidents, edge cases, and situations where the agent should abstain. Record what each protects and which variations are valid. Start with a manageable set, for example 20–50 cases, and grow it around confirmed failures.
2. Check for duplicates and overlap with examples in agent or judge prompts. Keep the judge's held-out test separate from regressions the team sees every iteration.
3. Compare baseline and candidate on identical inputs with equivalent simulated dependencies. For each criterion, list regressions, improvements, persistent failures, and preserved successes. Keep intermittent failures and planned repeats. Avoid retrying until a case passes.
4. For a model migration, run the current prompt first. Separate cosmetic changes from broken contracts. Then test removing obsolete instructions and inspect fresh examples for new failure modes.

## On authorized traffic

- **Runtime controls.** At intermediate steps and before delivery, use fast checks for permissions, schemas, and critical constraints. Measure false blocks and latency. Define a safe fallback for errors or unavailable checks.
- **Asynchronous monitoring.** Combine inexpensive rules, calibrated judges on a traceable sample, and random human review. Choose volume based on cost and expected failures. Report coverage, rates, and uncertainty by segment alongside resolution, abandonment, and other product outcomes.
- **Drift.** Recheck fixed inputs and recent human judgments. Revalidate a changed judge. Compare within segments when query mix changes. Document what remains unexplained.

Deliver a recommendation with evidence, scope, stop conditions, a follow-up check, and a path back to the known version. Use the [regression and incident plan](references/controls.md). Turn new confirmed failures into reproducible cases and revisit the metric that missed them.
