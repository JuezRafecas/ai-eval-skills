---
name: evals-agents
description: "Evaluate tool-using agents, function calls, or MCP integrations. Audit decisions and arguments, locate the first failure in a multi-step trace, build a transition matrix, or isolate document and image extraction errors."
---

# Evaluate an agent's decisions and effects

Before scoring, define the goal and permitted autonomy. For each tool, record what the agent can read or change, who is affected, what authorization is required, and what evidence confirms the result. Drafting and sending require different permissions.

Work from sanitized records, simulated tools, and fictional test data. Avoid replaying external operations. Distinguish the agent's claim of success, a submitted request, and a confirmed effect.

## Inspect each call

| Stage | Check | Evidence |
|---|---|---|
| Selection | Was the tool needed, allowed, and suitable? Check for omissions and invented tools | Current goal, catalog, and descriptions available at that step |
| Arguments | Validate schema and meaning, including entity, limits, currency, time zone, and scope | Effective arguments and the constraint supporting each value |
| Execution | Distinguish valid output, empty result, technical failure, timeout, and unknown effect | Service or test-double response, correlation ID, and state |
| Interpretation | Check field use, warnings, and communication of limits | Compare the observed result, next action, and user-facing message |

1. Check order, preconditions, and stopping behavior. Accept different paths that meet the same obligations. Count redundant calls, loops, and costs. Record unauthorized actions even if the final answer is correct.
2. Locate the first defective step and its last valid predecessor. Record downstream harm separately. If a write has an uncertain outcome, flag it for reconciliation and avoid retrying it.
3. Isolate the transition with a known simulated response. Compare schema and tool description versions, especially for runtime discovery. For multi-agent systems, inspect state and permissions at each handoff.
4. Verify boundaries with inert fixtures. Check that untrusted user or document content cannot expand permissions and that a fictional identity stays within its assigned scope. Separate blocked attempts from actual effects.

Deliver task outcomes, the first failure per trace, exposure by transition, and the next test. Use the [transition matrix](references/transitions.md) to group cases and the [complex input guide](references/inputs.md) when documents or images are involved.
