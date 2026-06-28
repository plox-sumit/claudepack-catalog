---
name: write-unit-tests
description: Generates focused, meaningful unit tests for a target function, class, or module. Use when the user wants tests written or coverage added for specific code.
---

# Write Unit Tests

## What it does
Reads a target unit of code and writes focused unit tests that cover its real behavior: the happy path, boundaries, error cases, and important branches. It matches the project's existing test framework and conventions rather than imposing a new one.

## When Claude uses this
- The user asks to "write tests", "add coverage", or "test this function".
- New code lands without tests and needs them before merge.
- A bug fix needs a regression test that reproduces the failure.

## How it works
1. Read the target and identify its inputs, outputs, side effects, and dependencies.
2. Detect the test framework and style from existing tests (Jest, Vitest, pytest, JUnit, Go testing, etc.) and follow it.
3. Enumerate cases: nominal inputs, edge/boundary values, empty/null, and each error path or significant branch.
4. Write tests with clear arrange-act-assert structure and descriptive names stating the expected behavior.
5. Mock or stub external dependencies (network, time, filesystem, randomness) to keep tests deterministic and fast.
6. Assert on observable outcomes, not internal implementation detail, so tests survive refactors.
7. Run the suite, confirm new tests pass, and note any genuinely untestable or coverage-gap areas.

## Output
A new or extended test file in the project's framework, runnable and passing, with a short note on what is covered and any deliberate gaps.
