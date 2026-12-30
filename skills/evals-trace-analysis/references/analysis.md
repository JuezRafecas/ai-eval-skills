# Investigate an apparent regression

## Example session counts

| Version | Task | Failures | Sessions | Rate |
|---|---|---:|---:|---:|
| A | Simple lookup | 9 | 900 | 1% |
| A | Exchange with multiple constraints | 10 | 100 | 10% |
| B | Simple lookup | 1 | 100 | 1% |
| B | Exchange with multiple constraints | 90 | 900 | 10% |

A has 19 failures per 1,000 sessions and B has 91. With A's task mix, B would also have a 1.9% failure rate. Task composition explains the aggregate difference in this example. This neither proves equivalence nor rules out differences in finer segments.

## Local query

Run this SQLite example on an authorized extract with one row per session and columns `session_id`, `version`, `task`, and `verdict`. The first query should return no rows. If it returns any, inspect duplicate IDs, missing keys, and granularity before proceeding.

```sql
SELECT session_id, COUNT(*) AS row_count
FROM sessions
GROUP BY session_id
HAVING session_id IS NULL OR COUNT(*) <> 1;

WITH summary AS (
  SELECT version, task, COUNT(*) AS n,
         SUM(CASE WHEN verdict IN ('pass','fail') THEN 1 ELSE 0 END) AS assessed,
         SUM(CASE WHEN verdict = 'fail' THEN 1 ELSE 0 END) AS failures
  FROM sessions
  GROUP BY version, task
)
SELECT version, task, n, assessed, n - assessed AS missing_verdict,
       failures, 1.0 * failures / NULLIF(assessed, 0) AS failure_rate
FROM summary ORDER BY version, task;
```

For composition adjustment, fix common weights and sum `task weight × task failure rate`. Report tasks missing from a version. Leave their rates unknown.

## Search for a specific mechanism

Hypothesis · “The bot drops the store location when rewriting a query.” Start with a confirmed trace and inspect semantic neighbors. Check for the location in three places, the request, the search query, and the response. Read examples of each combination. Add controls matched on store type, version, and length where the bot preserved the location.

A question about opening hours may rank as a close neighbor without exhibiting the failure. A brief “What about there?” may show it only in conversation context. If topical similarity is unhelpful, filter by a state change or a missing argument.

```md
| Hypothesis | Data and cutoff | Falsifiable criterion | Observed group | Comparison | Counterexample | Confounders | Next test |
|---|---|---|---|---|---|---|---|
```
