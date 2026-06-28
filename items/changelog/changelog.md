---
description: Summarize recent commits into a human-readable changelog entry.
---

Generate a changelog from recent git history.

1. Run `git log --oneline -n 30`, or since the last tag: `git log $(git describe --tags --abbrev=0)..HEAD --oneline`.
2. Group commits into **Added**, **Changed**, **Fixed**, **Removed**. Drop noise (merge commits, "wip", formatting-only churn).
3. Rewrite each entry as a user-facing sentence, not the raw commit subject.
4. Output markdown under a `## <version> — <date>` heading.
