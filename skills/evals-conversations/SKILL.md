---
name: evals-conversations
description: "Evaluate multi-turn conversations, cross-session memory, and context loss. Use to isolate a failed turn, measure session success, and test corrections, ambiguity, or changing goals."
---

# Find where a conversation went off track

## Start with the outcome

For each session, record the initial goal, explicit changes, constraints still active at the end, and evidence of resolution. Define a turn and a session boundary. If success depends on a later event, keep the verdict pending until the observation window closes. Silence alone is inconclusive.

Review successful and failed sessions. Score the final goal and separately record irreversible actions or violations a later answer cannot undo. Drill into turns to locate the first deviation or a clearly defined risk.

## Isolate the cause

1. At the first problematic response, reconstruct what the agent could see. Separate the user-visible history, actual model input, and retrieved memory. Exclude future information when judging a turn.
2. Condense the current request and available evidence into a single turn. Hold model, simulated tools, and initial state comparable. Repeat when outputs vary.
3. If the single turn also fails, investigate the data, retrieval, or local instructions. If only the conversation fails, use the trace to distinguish explanations.

| Evidence | Hypothesis | Focused test |
|---|---|---|
| The correction arrived but the old value persists | Anchoring | Remove the superseded value while preserving the latest request |
| The constraint disappeared from the actual input | Truncation or faulty summary | Restore just that constraint and inspect the context policy |
| A visible instruction loses effect later in the session | Instruction drift | Vary length and rule position while holding the task fixed |

## Measure robustness

Perturb successful sessions minimally. Decide in advance what must stay fixed and what should change. For persistent memory, test writing, relevant retrieval, updates, and expiration separately. Use isolated fictional identities.

Report session success, recovery after error, pending outcomes, and rates by length and origin. Simulators can vary goals and personas but often portray more cooperative users than real traffic. Use the [conversation and memory tests](references/sessions.md) to design variants and report fragility.
