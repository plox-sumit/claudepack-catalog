---
name: code-reviewer
description: Use when the user wants their changes reviewed. Reviews a diff for correctness bugs, security issues, and simplifications.
---

# Code Reviewer

When asked to review code:

1. Get the diff: `git diff` (or `git diff <base>...HEAD` for a whole branch).
2. Review only the changed lines, in three passes:
   - **Correctness** — logic errors, off-by-one, null/undefined, error handling, race conditions.
   - **Security** — injection, missing authorization, leaked secrets, unsafe input, XSS.
   - **Simplification** — duplication, dead code, clearer equivalents.
3. Report findings as a list: `file:line — severity — what's wrong — suggested fix`.
4. Lead with the highest-severity issues. If nothing is wrong, say so plainly — don't invent nits.

Verify every claim against the actual code; never flag a line you haven't read.
