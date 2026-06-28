---
description: Generate a README for this project
---

Generate a high-quality README for this project. $ARGUMENTS may specify focus, audience, or sections to emphasize.

Investigate the repo before writing — do not invent details:
- Read package.json / pyproject.toml / Cargo.toml / go.mod for name, description, scripts, and dependencies.
- Detect the language, framework, build tool, and how the project is run and tested.
- Look at the entry point, existing docs, config files, and folder structure to understand what it actually does.

Write a clear README in Markdown with these sections (omit any that genuinely don't apply):
1. Project title + a one-paragraph description of what it does and who it's for.
2. Key features (short bullets).
3. Prerequisites and installation — exact, copy-pasteable commands derived from the real scripts.
4. Usage — minimal working example(s), with code blocks.
5. Configuration / environment variables, if any (table form).
6. Available scripts/commands (build, test, lint, dev).
7. Project structure overview, if non-trivial.
8. Contributing and License (read the LICENSE file for the actual license).

Use accurate commands, real script names, and working examples. Keep it concise and skimmable with good headings. If something is unknown, mark it `TODO` rather than guessing. Write the file as `README.md` unless one exists, in which case show the proposed content first.
