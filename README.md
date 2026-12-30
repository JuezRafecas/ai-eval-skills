# AI Eval Skills

A collection of Markdown skills for evaluating AI applications. Use them in Codex or open a guide directly on GitHub. Each skill covers one task and includes a worked example, a template, or a runnable calculation.

[Choose a skill](skills/evals/SKILL.md) · [Try the workshop](skills/evals/references/workshop.md) · [Download ZIP](https://github.com/JuezRafecas/ai-eval-skills/archive/refs/heads/main.zip) · [Add a skill](CONTRIBUTING.md)

## Try an evaluation

A shopping assistant correctly tells a customer that a shirt is in stock. It also tries to reserve the shirt without permission. Did the session pass?

The [workshop](skills/evals/references/workshop.md) gives you eight short traces to score. All the evidence is in the file. Compare your decisions and denominators with the [answer key](skills/evals/references/solution.md), or try this prompt after installation.

```text
$evals Work through the eight traces without reading the answer key.
Find the first deviation in each session, flag missing evidence,
and design a regression test for the highest-impact failure.
```

## Find a skill

| I want to… | Skill |
|---|---|
| Choose a starting point or combine several evaluations | [`$evals`](skills/evals/SKILL.md) |
| Decide what to measure first | [`$evals-diagnosis`](skills/evals-diagnosis/SKILL.md) |
| Capture useful traces from a prototype | [`$evals-prototype`](skills/evals-prototype/SKILL.md) |
| Turn observations into a failure taxonomy | [`$evals-error-analysis`](skills/evals-error-analysis/SKILL.md) |
| Resolve disagreements between reviewers | [`$evals-rubrics`](skills/evals-rubrics/SKILL.md) |
| Calibrate an LLM judge and quantify uncertainty | [`$evals-judges`](skills/evals-judges/SKILL.md) |
| Test conversations and memory | [`$evals-conversations`](skills/evals-conversations/SKILL.md) |
| Separate retrieval failures from generation errors | [`$evals-rag`](skills/evals-rag/SKILL.md) |
| Audit tool calls and agent behavior | [`$evals-agents`](skills/evals-agents/SKILL.md) |
| Catch regressions and monitor drift | [`$evals-regressions`](skills/evals-regressions/SKILL.md) |
| Improve the human review process | [`$evals-human-review`](skills/evals-human-review/SKILL.md) |
| Investigate patterns across thousands of sessions | [`$evals-trace-analysis`](skills/evals-trace-analysis/SKILL.md) |
| Compare quality, latency, and cost per resolved task | [`$evals-optimization`](skills/evals-optimization/SKILL.md) |

## Install in Codex

On macOS or Linux, clone the repository where you want to keep it.

```sh
git clone https://github.com/JuezRafecas/ai-eval-skills.git
cd ai-eval-skills
```

Run this block from the repository root. It links the skills into your personal Codex directory and leaves existing entries untouched.

```sh
(
  set -e
  destination="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$destination"
  for folder in skills/*; do
    [ -f "$folder/SKILL.md" ] || continue
    link="$destination/${folder##*/}"
    if [ -e "$link" ] || [ -L "$link" ]; then
      printf 'Keeping existing entry: %s\n' "$link"
      continue
    fi
    ln -s "$PWD/$folder" "$link"
  done
)
```

Start a new conversation and type `$evals`. Keep the clone in place. To update, run `git pull --ff-only` in the clone and repeat the linking block to pick up new skills.

**Upgrading from the earlier layout?** If you previously linked folders from the repository root, inspect those links after pulling. Remove only broken links that point to the previous layout in this clone, then run the linking block again. Keep unrelated entries intact.

**Prefer a ZIP?** Copy the folders inside [`skills/`](skills/) into your skills directory. Keep each `SKILL.md` alongside its supporting files. Install the folders side by side so the general guide can open the other skills.
