# Adding an evaluation skill

Start with a request someone would actually make. If an existing skill already handles it, add the missing example or decision rule there. Create a new folder when the task has a distinct purpose and output.

## Structure

```text
skills/
  evals-<task>/
    SKILL.md
    references/       optional examples, worksheets, or calculations
```

Use a short lowercase name with hyphens. Match the folder and frontmatter names exactly. Keep the description specific enough to distinguish the skill from its neighbors.

```markdown
---
name: evals-<task>
description: Describe the decision this skill supports and when to use it.
---

# Name the task

Identify the required inputs and what to do when evidence is missing.
Explain the checks that change the decision.
Specify the expected output and link to any supporting material.
```

## Before opening a pull request

- Add the skill to the [public catalog](README.md) and the [selection guide](skills/evals/SKILL.md). Use relative links.
- Try a realistic request and a boundary case. Confirm that someone can verify the result using the supplied evidence.
- Use synthetic or sanitized examples. Separate observed results from assumptions. For rates, specify the unit, denominator, exclusions, and missing cases.
- Run any code examples, check calculations, and follow the links from a clean checkout. Keep the core workflow usable without unrelated dependencies.

Keep examples in English and give each supporting file a descriptive name. The installation loop picks up new folders automatically when rerun.
