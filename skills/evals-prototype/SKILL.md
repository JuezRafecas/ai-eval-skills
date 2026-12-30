---
name: evals-prototype
description: "Build an evaluable LLM prototype. Use to design an initial prompt, a trace format, a baseline, or a comparison using references, independent criteria, or paired preferences."
---

# Make a prototype easy to evaluate

Start with the simplest path that completes the task. For an existing agent, reconstruct its current behavior before proposing a different architecture.

## Capture what happened

1. Map decisions made by code and by the model. Identify inputs, intermediate outputs, state changes, and the final consumer. Consider enforcing mandatory sequences in code.
2. Version the prompt template. Specify role, goal, rules, delimited data, expected output, examples, and behavior when information is missing or inconsistent. Keep retrieved text distinct from instructions. Inspect the rendered message too.
3. Capture only the components in use. Store sanitized evidence and versions sufficient to reconstruct each observable decision.

| Component | Capture | Vary in a test |
|---|---|---|
| Single call | Model, parameters, template, effective input, response, parser result | Paraphrases and repeated runs |
| Conversation | Ordered roles, history actually sent, summaries, truncation | A correction to a fact from an earlier turn |
| Retrieval | Query, index, ranked candidates, passages sent to the model | Exact identifier vs. synonym, with a lexical search baseline |
| Tools | Runtime catalog, schemas, arguments, results, errors | Unnecessary call, missing field, changed tool definition |
| Loop or delegation | Step, actor, transferred state, accumulated cost, stop reason | Lack of progress, incomplete handoff, early exit |

Use recordings or local test doubles for external effects. Distinguish reaching a limit from completing a task. Exclude credentials, identifying data, and private model reasoning.

## Choose a comparison

- **Single reference.** For an unambiguous answer, compare values after a predefined normalization. Retain the original value for diagnosis.
- **Independent criteria.** When multiple outputs are valid, score observable properties separately. A small human-labeled sample can validate an evaluator even when there is no unique reference answer.
- **Paired preference.** Hold input and context fixed, hide version identity, alternate presentation order, allow ties, and record whether both outputs fail. For more than two options, specify who compares what and by which criterion.

Return an output contract, minimal trace, and test table. Adapt the [catalog prototype](references/prototype.md). Distinguish planned, executed, and verified tests. Offline preference alone cannot establish an effect on real users.
