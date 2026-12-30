---
name: evals-diagnosis
description: "Diagnose failures in an LLM application and decide what to evaluate first. Use when the goal is vague, a failure has several plausible causes, or the team is considering a model change without a baseline."
---

# Decide what to measure first

Start with a product decision. What would the team do differently tomorrow if the result were poor? When several decisions compete, prioritize the error users would find hardest to detect or reverse.

## Locate the first divergence

1. Reconstruct a concrete task. Identify who asked, what they knew, what they delegated, what they can verify, and what harm might go unnoticed. Include application steps that can change the agent's output before the user sees it.
2. Compare one acceptable run and one failed run of the same task. Check the request, available data, instructions, action, and outcome. Identify the earliest observable difference that could account for the failure. If traces are missing, specify what to capture.
3. Test the following explanations. Several may apply. For each, state the supporting evidence, what would rule it out, and the cheapest test that separates it from the alternatives.

| Possible gap | Observable signal | Test |
|---|---|---|
| Understanding the task | The team is surprised by a real input or how users act on the output | Read ordinary and unusual cases with a user. Look for the same pattern in successes |
| Specifying the behavior | Two reasonable people could follow the instructions and take different actions | Write a rule for the boundary case. Compare it with the instructions and tools the agent actually received |
| Generalizing to new cases | The rule is explicit and the relevant data arrived, yet the agent sometimes breaks it | Try paraphrases, unseen cases, and repeated runs in isolation with fixed versions. Count successes too |

If a field disappeared during serialization, record the integration defect. Changing the model would leave the field missing.

## Plan one evaluation cycle

- **Analyze.** Name the behavior that harms users and the evidence needed to recognize it. List any unresolved policy decisions and who can settle them.
- **Measure.** Define the unit, eligible cases, failure event, exceptions, time window, and baseline. Add a check against trivial solutions such as always abstaining.
- **Improve.** Propose one small change, how to isolate its effect, and what result would rule it out. Inspect fresh cases after the change.

Distinguish diagnostics, regression comparisons, monitoring alerts, and controls that can block a response. For a blocking control, account for false alarms, latency, and a safe fallback.

Return one [decision record](references/decision.md) per priority, including open questions. A model benchmark alone cannot establish the quality of the application.
