---
name: evals-human-review
description: "Design a human review workflow for AI traces. Use to allocate expert time, choose examples for review, reduce annotation friction, and turn findings into tests and improvements."
---

# Make each review produce useful evidence

Identify who reviews, what they decide, which information they need side by side, and where the verdict goes. Observe a batch using the existing tool. Track time spent finding context, screen switches, labeling errors, and decisions reviewers cannot make. Tie interface changes to observed problems.

## Design the queue

1. Reserve random cases to uncover blind spots, likely failures, and cases with evaluator uncertainty or disagreement. Record selection reason, period, population, and overlap. For blind review, hide the signal that selected a case.
2. Adjust the mix to capacity and purpose. Prioritize severity when investigating incidents. For population estimates, use a sample with known selection probabilities. Keep targeted queues separate from prevalence calculations.
3. Let reviewers move from group to case and back without losing filters or position. Group by task, version, criterion, segment, and cost. Include ID lookup, text search, and similar cases.

## Design the individual decision

- Present the request, constraints, and response in the reviewer's domain language. Keep decisive evidence visible. Allow access to sanitized events, arguments, and complete results. For agents, include sequence, calls, latency, and cost.
- Offer free text for discovery, defined labels for classification, and exact turn or span selection for evidence. Distinguish failure, insufficient data, not applicable, and defer.
- Support shortcuts, previous, next, undo, progress, save status, and error recovery. Let reviewers revisit decisions when the rubric evolves. Preserve history.
- Show the affected scope before applying a bulk label. Separate human adjudication from automated suggestions. Hide peers' votes during independent rounds.

Deliver a proposed queue, case view, annotation schema, and usability test. Adapt the [review session](references/workflow.md) to the available time. Give each finding a traceable destination, such as a proposed regression case, a policy clarification, or a judge disagreement for recalibration.
