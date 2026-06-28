---
name: refactor-safely
description: Performs behavior-preserving refactors with verification at each step. Use when the user wants to clean up, restructure, or improve code without changing its observable behavior.
---

# Refactor Safely

## What it does
Restructures code to improve clarity, structure, or performance while preserving observable behavior. It anchors every change to a test or characterization check so regressions are caught immediately, and works in small reversible steps rather than one large rewrite.

## When Claude uses this
- The user asks to "refactor", "clean up", "simplify", or "extract" code.
- Code needs restructuring before adding a feature on top of it.
- Duplication, long functions, or tangled dependencies need untangling.

## How it works
1. Establish a safety net: run the existing tests; if coverage is thin, add characterization tests that pin current behavior first.
2. Confirm the target and goal (rename, extract function/module, inline, dedupe, introduce interface) with the user before touching code.
3. Apply one small refactor at a time, keeping each step independently revertible.
4. Re-run tests (and type checks/linters) after every step; stop and revert if anything goes red.
5. Keep the public API/signature stable, or document and migrate every call site if it must change.
6. Avoid mixing behavior changes into the refactor — defer those to a separate commit.
7. Summarize what moved and why, noting any follow-up cleanups deliberately left out.

## Output
Refactored code with behavior unchanged, a green test run as evidence, and a short summary of each step plus suggested follow-ups.
