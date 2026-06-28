---
name: code-explainer
description: Explains unfamiliar code clearly, top-down, from purpose to detail. Use when the user needs to understand a function, module, file, or system they didn't write.
---

# Code Explainer

## What it does
Walks through unfamiliar code starting from its purpose and high-level structure, then drilling into the parts that matter. It traces data and control flow, names the patterns in use, and calls out non-obvious behavior, side effects, and gotchas — so the reader builds an accurate mental model fast.

## When Claude uses this
- The user asks "what does this do", "explain this code", or "walk me through this".
- Someone is onboarding to an unfamiliar codebase or reviewing legacy code.
- A dense function or algorithm needs to be made understandable.

## How it works
1. State the overall purpose first: what this code is for and where it fits in the system.
2. Map the structure — the main entry point, key functions/types, and how they relate.
3. Trace the primary flow: inputs in, transformations applied, outputs/side effects out.
4. Explain the non-obvious parts: clever tricks, edge-case handling, concurrency, and error paths.
5. Name the patterns and idioms used (e.g. visitor, memoization, dependency injection) to anchor understanding.
6. Highlight side effects, external dependencies, assumptions, and potential pitfalls.
7. Adjust depth to the audience and offer to zoom into any specific section.

## Output
A top-down explanation moving from purpose to mechanism, with the key flow traced, patterns named, and gotchas highlighted — calibrated to the reader's level.
