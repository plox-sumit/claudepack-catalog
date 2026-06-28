---
name: github-actions-author
description: Authors GitHub Actions CI/CD workflows with caching, gates, and least-privilege permissions. Use when the user needs a CI pipeline, build/test workflow, or release automation.
---

# GitHub Actions Author

## What it does
Writes GitHub Actions workflows tailored to the project's stack, with dependency caching for fast runs, status gates that block bad merges, and scoped permissions for security. It produces a workflow that mirrors how the project actually builds, tests, and ships.

## When Claude uses this
- The user asks to "set up CI", "add a GitHub Actions workflow", or "automate the build".
- A repo lacks CI or has a slow/insecure pipeline.
- Release, lint, or test automation needs to run on push/PR.

## How it works
1. Detect the stack and the real build/test/lint commands from the project's scripts and config.
2. Define triggers (push, pull_request, tags) and a sensible matrix for runtimes/OS versions when relevant.
3. Pin actions to a version/SHA and set top-level `permissions` to least privilege (read-only by default).
4. Add dependency caching keyed on the lockfile hash (or setup-action built-in cache) to speed reruns.
5. Structure jobs so lint/test/build are gates; add `concurrency` to cancel superseded runs.
6. Use repository/environment secrets via `secrets`, never inline; gate deploys behind environments with required reviewers.
7. Upload artifacts/test reports and add status badges; keep steps fast and fail early.

## Output
A working `.github/workflows/*.yml` with cached, gated jobs and least-privilege permissions, plus notes on required secrets and any environment protection rules to configure.
