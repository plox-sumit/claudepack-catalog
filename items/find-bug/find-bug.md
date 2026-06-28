---
description: Hunt for a described bug, root-cause it before fixing
---

Hunt down the bug described in $ARGUMENTS. Root-cause it before touching any code.

Work like a debugger, not a guesser:
1. Restate the bug: the expected behavior, the actual behavior, and how to reproduce it. If reproduction steps are unclear, state your assumptions.
2. Form hypotheses about where the fault could live, ranked by likelihood. Use the symptom to narrow the search — trace the data and control flow from the symptom back toward the cause.
3. Investigate each hypothesis by reading the relevant code (and tests, logs, types, git history if useful). Confirm or rule it out with evidence, not vibes. Add a temporary log or a failing test if it helps prove the cause.
4. State the root cause precisely: the exact line(s) and the chain of reasoning for why they produce the symptom. Do not stop at the first plausible spot — make sure it actually explains the observed behavior.

Only then fix it. Make the smallest change that addresses the root cause, not the symptom. Add or update a test that fails before the fix and passes after. Run the suite. Finish with: root cause, the fix, and how you verified it.
