---
description: Summarize the current diff for a reviewer
---

Summarize the current changes so a reviewer can understand them quickly. $ARGUMENTS may specify a range (e.g. `main..HEAD`, a PR, a path); default to the uncommitted diff plus staged changes, or `main..HEAD` if the working tree is clean.

Read the full diff (`git diff` / `git diff --staged` / `git diff <range>`) and the surrounding code as needed to understand intent. Then produce a review-ready summary:

- **What changed and why** — one short paragraph stating the goal of the change.
- **Key changes** — a bullet per meaningful change, grouped by area or file, describing behavior (not just "edited X"). Note new dependencies, schema/migration changes, API or config changes, and anything user-facing.
- **Risk and review focus** — call out the parts most likely to contain bugs, breaking changes, security/perf implications, and anything reviewers should scrutinize hardest.
- **Testing** — what tests were added/changed and what still needs manual verification.

Keep it scannable and honest — flag TODOs, debug code, and gaps. Order points by importance. Do not paste the raw diff; synthesize it. Aim for something a reviewer reads in under a minute.
