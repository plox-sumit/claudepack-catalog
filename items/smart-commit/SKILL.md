---
name: smart-commit
description: Writes a Conventional Commit message from the staged diff. Use when the user wants to commit staged changes, asks for a commit message, or runs a commit workflow.
---

# Smart Commit

## What it does
Inspects the staged diff and produces a single Conventional Commit message (type, optional scope, imperative subject, and a body that explains the why). It only describes what is actually staged, never invents changes, and flags when staging looks incomplete.

## When Claude uses this
- The user says "commit", "write a commit message", or "/commit".
- Staged changes exist and need a clear, conventional message.
- The user wants commits split into logical units before committing.

## How it works
1. Run `git diff --staged` (and `git status`) to read exactly what is staged; if nothing is staged, stop and tell the user.
2. Classify the change into a type: feat, fix, docs, style, refactor, perf, test, build, ci, chore, or revert.
3. Derive an optional scope from the dominant package/module/directory touched.
4. Write a <=50-char imperative subject ("add", not "added"/"adds"), no trailing period.
5. Add a body (wrapped ~72 cols) explaining motivation and notable decisions; reference issues as `Refs #123` when known.
6. Append `BREAKING CHANGE:` footer and `!` after type if a public contract changed.
7. If the diff mixes unrelated concerns, recommend splitting into multiple commits and propose the breakdown.
8. Present the final message in a fenced block ready to paste, and offer to run `git commit` on request.

## Output
A ready-to-use Conventional Commit message (subject + body + footers), plus any warning about unstaged or mixed changes and an optional suggested commit split.
