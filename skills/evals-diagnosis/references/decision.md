# Decision record

```md
## Proposed change
- User, task, and outcome the user can verify
- Current behavior and consequence of an error
- Good and bad trace IDs, plus the first event that distinguishes them
- Leading explanation, competing explanation, and a discriminating test
- Missing evidence or policy decision and who can provide it
- Unit, population, period, and exclusions
- Failure event, eligible cases, and cases without evidence
- Minimum useful improvement and behavior that must be preserved
- Next test, owner, and when to measure again
```

## One complaint, three different fixes

A shopper says, “It offered a size that was out of stock.” The product page shows total inventory across sizes. The requested variant has no units available.

| Finding | First action | Pitfall |
|---|---|---|
| The team overlooked requests that specify both color and size | Read conversations with both constraints and inspect the variant data model | Adding an exception for one SKU |
| The agent sees variants, but the policy defines availability at the product level | Agree on availability by variant, location, and time | Applying a new rule retroactively without recording the change |
| The agent sees the rule and variant inventory but drops the size when reformulating the request | Test unseen paraphrases and compare against a deterministic eligibility filter | Calling the issue fixed after one successful run |

## A first measurement

Use one conversation with an explicit variant request as the unit. Mark whether the assistant presented **any** unavailable variant as available. Check inventory as it appeared at response time. Report missing inventory history and conversations without an offer separately.

In a sample of 40 requests, 5 lack inventory history. Three of the 35 verifiable requests fail. Report 3/35 failures and 35/40 coverage. Across all 40, the failure rate could range from 3/40 to 8/40 depending on the missing cases. These are missing-data bounds, not a statistical confidence interval.

To catch an assistant that improves its score by never recommending anything, measure how often a request with eligible options receives a useful offer. Have the decision owner set tolerable changes and incident criteria before comparing versions.
