---
name: pr-description
description: Use when the user wants a pull request description. Drafts a clear PR summary from the branch diff.
---

# PR Description Writer

When asked for a PR description:

1. Get the branch diff vs the base: `git diff <base>...HEAD` and `git log <base>..HEAD --oneline`.
2. Draft a description with:
   - **Title** — one line, imperative.
   - **What & why** — 2–4 sentences on the change and its motivation.
   - **Changes** — a bullet list of the notable edits.
   - **Testing** — how it was verified (or "not yet tested" if unknown).
3. Output as markdown in a code block.

Summarize what the diff actually contains — don't claim tests or behaviour you can't see.
