---
name: evals-error-analysis
description: "Analyze LLM errors from traces, design synthetic inputs when logs are scarce, and turn human observations into a measurable failure taxonomy. Use before choosing metrics or automating labels."
---

# Find failures the team can fix

Distinguish a query (the input), a trace (one complete execution), and a step (one action). A repeated query can produce several traces. Keep their shared ID to measure variation without overstating the number of independent cases.

## Build the sample

- With logs, draw a sample that reflects actual use. Separately collect difficult cases, rephrasings, complaints, and abandoned sessions. Record source, version, and period. Keep denominators separate.
- Without logs, combine task, user profile, and difficulty. Turn each combination into a plausible request, remove duplicates and impossible cases, and write down the expected outcome before running it. A written request becomes a trace only after execution. Use an authorized, isolated environment.
- Around 100 traces can be a useful starting point. Start smaller for narrow tasks. Track the number of new failure types in each batch to judge when discovery is slowing down.

## Turn observations into categories

1. **Open coding.** Give a domain expert the request and full sequence of events. Ask for a plain-language description of the first observable problem, where it occurred, and why it matters. Keep successes. If human notes are missing, prepare the review sheet and distinguish tentative observations from confirmed findings.
2. **Axial coding.** Group existing observations by behavior. Split similar errors if they require different fixes. For each group record a definition, inclusions, exclusions, a typical case, a counterexample, and a source trace. A model can propose groupings from existing notes.
3. **Relabeling.** Return to the original sample with the new definitions. Allow multiple labels per trace. Distinguish present, verified absent, unreviewed, and out of scope. To measure a later failure, look for it explicitly in every eligible trace.
4. **Counting.** For each category, report affected cases over reviewed eligible cases, coverage, and unknowns. Prioritize by harm, frequency, and feasibility of intervention. Label causal explanations as hypotheses until tested.
5. **Iteration.** Revisit boundary cases and miscellaneous labels. Roughly 20 problematic traces and few new failure types can signal that grouping is useful. Keep checking for missed segments. Version definitions and return with fresh data.

Deliver the notes, failure dictionary, and count matrix. Use the [trace workshop](references/workshop.md) to design requests, guide reviewers, and avoid undercounting failures that occur late in a trace.
