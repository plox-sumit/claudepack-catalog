---
description: Scaffold a new UI component with its file, test, and story
---

Scaffold a complete new UI component named (and described by) $ARGUMENTS.

First, inspect the repo to match existing conventions before writing anything:
- Detect the framework (React, Vue, Svelte, Solid) and language (TS/JS) from package.json and existing files.
- Find where components live (e.g. `src/components/`) and copy the folder layout, naming case, and export style already in use.
- Detect the test runner (Vitest, Jest, Testing Library) and whether Storybook/Histoire is present.

Then create, in the correct directory:
1. The component file with typed props (if TS), sensible defaults, and accessible markup (labels, roles, keyboard handling where relevant).
2. A colocated test file covering render, the main prop variations, and one interaction.
3. A story/example file if a story system exists; otherwise skip it and say so.
4. Update the nearest barrel/index export if the project uses one.

Keep the component focused and idiomatic — no inline styles if the project uses a styling system, no new dependencies without asking. After writing, list every file you created or changed with one-line summaries, and show the import snippet a consumer would use.
