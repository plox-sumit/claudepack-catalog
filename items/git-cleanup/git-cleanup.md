---
description: Review the working tree and propose a clean commit plan
---

Review the current working tree and propose a clean, logical commit plan. $ARGUMENTS may narrow the scope (e.g. a path) or state a preference — otherwise cover everything uncommitted.

Inspect the state first:
- Run `git status` and `git diff` (and `git diff --staged`) to see every change.
- Read the actual diffs so you understand what each change does, not just which files moved.

Then group the changes into a sequence of focused commits, where each commit is one coherent, self-contained unit (a feature, a fix, a refactor, a formatting pass) that builds and passes on its own. Separate unrelated changes. Pull out noise — debug prints, commented-out code, stray logs, accidental file additions, secrets — and flag them rather than committing them.

Present the plan as an ordered list. For each proposed commit give: the files/hunks it includes, and a Conventional-Commits-style message (`type(scope): summary`) with a body if the change needs explaining.

Do not run any commits or destructive git commands yet — just propose the plan and the exact commands. After I approve, you may stage and commit. Call out anything that should be in .gitignore.
