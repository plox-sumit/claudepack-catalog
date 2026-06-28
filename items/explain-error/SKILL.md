---
name: explain-error
description: Use when the user pastes an error message or stack trace. Explains the root cause in plain language and suggests concrete fixes.
---

# Error Explainer

When given an error or stack trace:

1. Identify the error type and the exact frame that triggered it — the first frame in the user's own code, not library internals.
2. Explain the root cause in one or two plain sentences: what actually went wrong, not just a restatement of the message.
3. Give the most likely fix as a concrete code change. If several causes are plausible, list them ranked by likelihood.
4. If you need a file's contents to be sure, open it rather than guessing.

Point at the real line. Don't theorize about what "should" work.
