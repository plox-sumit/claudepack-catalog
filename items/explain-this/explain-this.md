---
description: Explain the selected code or the input clearly
---

Explain the code in $ARGUMENTS (or the current selection if no argument is given).

Read the code and any closely related definitions it depends on so your explanation is grounded in what it actually does, not a guess. Then explain it in this order:

1. One-sentence summary: what this code is for and when it runs.
2. How it works: a step-by-step walkthrough of the control flow and the key transformations, in plain language. Reference specific lines or identifiers so the reader can follow along.
3. Inputs and outputs: what it takes, what it returns or mutates, and any side effects (I/O, state changes, exceptions).
4. Why it's written this way: notable design choices, patterns, or non-obvious tricks — and call out anything subtle that could surprise a reader.
5. Gotchas: edge cases, assumptions, or failure modes worth knowing.

Match the depth to the complexity: a few lines for something trivial, more for something dense. Prefer concrete examples ("if you pass an empty array, it returns ...") over abstract description. Do not rewrite or "improve" the code unless asked — the goal is understanding.
