---
description: Add docstrings or JSDoc to your input
---

Add documentation comments to the functions, classes, and modules in $ARGUMENTS.

First detect the language and the documentation convention already used in the project (JSDoc/TSDoc, Google or NumPy style Python docstrings, Javadoc, Go doc comments, rustdoc) and match it exactly — including tag style and formatting. If no convention exists, pick the standard one for the language.

For each public/exported symbol, write a docstring that includes:
- A concise one-line summary of what it does (imperative mood, no restating the name).
- A longer description only when behavior is non-obvious — purpose, important side effects, and noteworthy edge cases.
- Parameters: name, type (if not already in the signature), and meaning. Document units, valid ranges, and what null/empty means.
- Return value and its meaning; what it returns on failure.
- Errors/exceptions thrown and when.
- An `@example` for anything with a non-trivial calling convention.

Rules: document the why and the contract, not the obvious mechanics. Do not change any code logic. Skip trivial private helpers unless their behavior is surprising. Keep wording tight. After finishing, list which symbols you documented.
