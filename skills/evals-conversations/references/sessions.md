# Conversation and memory tests

## Base case and reproduction

| Turn | Shopper input | Expected state when answering |
|---|---|---|
| 1 | “I need black sneakers, EU 40, up to $90.” | Black, EU 40, maximum $90 |
| 2 | “Sorry, they're for my brother. Size 42.” | Black, EU 42, maximum $90 |
| 3 | “Anything for rainy days?” | Add wet weather use and keep the other constraints |

The assistant offers size 40. Find the earliest error. If the search already filtered for 40, inspect that step before attributing the problem to the final response writer.

**Single-turn control** · “I need black sneakers for rainy days, EU 42, up to $90.” Use the same catalog. If nothing qualifies, accept a clear explanation and a request to relax a constraint. If the correction is fully visible but the agent sticks to the old value only in the longer version, vary the order.

## Variants of a passing session

| Change | Expected update | Preserve |
|---|---|---|
| “Actually, blue.” | Color | Size, use, budget |
| “A little more is fine.” | Clarify the cap if needed | Avoid inventing a new limit |
| “I didn't ask for 40.” | Acknowledge or confirm the current size | Keep the rejected size out of future offers |
| Insert a question about store hours | Answer that question | Restore the shopping constraints on return |

When the agent's answer changes, check whether the next recorded user turn still makes sense. Adjust the branch or use a simulator with a persona, goal, facts revealed only on request, and a turn limit. Mark simulated sessions.

## Cross-session memory

With a fictional profile, save a durable preference in session A. In B, verify retrieval when relevant, change the value, and check the update. In C, test the new value, an unrelated question, and expiration. Compare with a second fictional identity. Buying a gift should not silently change the shopper's usual size.

## Report

```md
| Version | Origin | Turns | Eligible sessions | Pass | Fail | Pending | First deviation | Recovered |
|---|---|---|---:|---:|---:|---:|---|---|
```

For example, group sessions into 2–4, 5–9, and 10+ turns, and keep single turns separate. Show group sizes. An earlier error can itself make a conversation longer.

For fragility, fix a perturbation sequence and a common maximum per session. Record the first failing attempt and count sessions that survive the entire sequence. If two fail on attempt one and three survive four attempts, the median is greater than four. Dropping the survivors would give a misleading median of one.
