---
name: commit-message
description: Use when the user wants a commit message for their changes. Generates a Conventional Commits message from the staged diff.
---

# Commit Message Writer

When the user asks for a commit message:

1. Run `git diff --staged` to read the staged changes. If nothing is staged, run `git diff` and note you are describing unstaged changes.
2. Write a single Conventional Commits subject line: `<type>(<scope>): <description>`, ≤72 chars, imperative mood.
   - types: feat, fix, docs, style, refactor, perf, test, build, ci, chore
3. For a non-trivial change, add a body: a blank line, then 1–3 bullets on what changed and why (not how).
4. Output ONLY the commit message in a code block — nothing else.

Describe what the diff actually does; never invent changes that aren't there.
