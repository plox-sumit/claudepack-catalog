---
name: root-cause-debugging
description: Finds the true root cause of a bug through systematic investigation instead of guess-and-patch. Use when something is broken, failing, or behaving unexpectedly.
---

# Root-Cause Debugging

## What it does
Drives a disciplined investigation that isolates the actual cause of a failure before any fix is written. It forms hypotheses, tests them against evidence, and only patches once the mechanism is understood — avoiding the cycle of speculative edits that mask symptoms.

## When Claude uses this
- A test fails, an error is thrown, or behavior diverges from expectation.
- The user says "debug this", "why is this failing", or "it's broken".
- A previous quick fix did not hold and the problem recurs.

## How it works
1. Reproduce the failure reliably and capture the exact error, stack trace, inputs, and environment.
2. State the expected vs. actual behavior precisely, and define what "fixed" means.
3. Form ranked hypotheses about the cause; pick the cheapest to confirm or refute first.
4. Narrow the search by bisecting: add logging/assertions, use a debugger, or git bisect to localize the fault.
5. Confirm the root cause by proving the mechanism — show the exact line/state that produces the wrong result.
6. Fix the cause (not the symptom), then add a regression test that fails before the fix and passes after.
7. Re-run the full suite and check for adjacent code sharing the same flaw.

## Output
A clear statement of the root cause with supporting evidence, a targeted fix, a regression test, and notes on any related risk found nearby.
