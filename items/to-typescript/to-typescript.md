---
description: Convert the JavaScript in your input to typed TypeScript
---

Convert the JavaScript in $ARGUMENTS to well-typed TypeScript.

Before converting, check the project: is there a tsconfig.json, what strictness is set, and how are existing TS files written? Match that. If no TS setup exists, mention what minimal config is needed but do not add it unless asked.

Conversion rules:
- Rename `.js`/`.jsx` to `.ts`/`.tsx` and update imports/exports and any references to the old paths.
- Add precise types to function params, return values, variables, and class members. Infer from usage — read call sites to get types right.
- Replace `any` with real types wherever possible. Use unions, generics, `unknown` (not `any`) for truly dynamic values, and `readonly`/`as const` where appropriate.
- Define `interface`/`type` for object shapes, API payloads, and props. Reuse existing types instead of duplicating.
- Type async code (`Promise<T>`), errors, and external library calls (use @types if available).
- Preserve runtime behavior exactly — this is a typing pass, not a refactor.

After converting, run the type-checker (`tsc --noEmit` or the project's command) and fix every error. Report any spots where you had to use `any`/`unknown` or a cast, and why.
