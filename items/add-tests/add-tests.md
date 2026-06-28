---
description: Write thorough tests for the file or function in your input
---

Write tests for the file, function, or behavior described in $ARGUMENTS.

Start by reading the target code and any neighboring tests so you match the existing style:
- Identify the test runner and assertion library actually in use (Vitest, Jest, pytest, Go testing, etc.) — never introduce a new framework.
- Note existing helpers, fixtures, mocks, and naming patterns and reuse them.

Then design the cases before writing them. Cover:
- The happy path with representative inputs.
- Edge cases: empty/null, boundary values, large input, unusual types.
- Error paths: invalid input, thrown exceptions, rejected promises.
- Any branches or conditionals visible in the code (aim for meaningful branch coverage, not a number).

Write clear, isolated tests with descriptive names that state the expected behavior. Mock external I/O (network, filesystem, clock, randomness) deterministically. Avoid testing implementation details — assert on observable behavior.

Place the tests where the project keeps them, run the suite if a command is available, and fix any failures you introduced. Finish with a short list of what you covered and any risky paths you could not test and why.
