---
name: dependency-upgrader
description: Performs safe, incremental dependency upgrades with verification between steps. Use when the user wants to update packages, bump versions, or clear outdated/vulnerable deps.
---

# Dependency Upgrader

## What it does
Upgrades project dependencies in small, verifiable increments rather than one risky bulk bump. It reads changelogs and breaking-change notes, applies required migrations, and runs the test suite after each change so failures are isolated to a single package.

## When Claude uses this
- The user asks to "update dependencies", "bump versions", or "fix outdated packages".
- A security advisory requires upgrading a vulnerable dependency.
- A framework or major library needs a controlled major-version migration.

## How it works
1. Inventory current versions and what is outdated (`npm outdated`, `pip list --outdated`, etc.) and check for security advisories.
2. Group upgrades by risk: patch/minor (low) first, then majors one at a time; never batch unrelated majors.
3. For each major bump, read the changelog/migration guide and note breaking changes that affect this codebase.
4. Apply the upgrade plus any required code migrations and codemods in a single focused change.
5. Run install, build, lint, type-check, and tests; if anything breaks, fix or revert before moving on.
6. Lock the result (update lockfile) and commit each upgrade separately for easy bisecting.
7. Summarize what changed, what migrations were applied, and any deferred or blocked upgrades.

## Output
Updated manifests and lockfiles with passing builds/tests, one commit per upgrade, and a summary of versions moved, migrations applied, and anything intentionally held back.
