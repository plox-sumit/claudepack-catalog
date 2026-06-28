---
name: readme-generator
description: Produces a clear, complete project README from the actual codebase. Use when a project lacks a README or the existing one is outdated or thin.
---

# README Generator

## What it does
Reads a project's structure, manifest, and entry points to write a README that lets a newcomer understand, install, and run it quickly. It derives every claim from real files (package manifests, scripts, configs) rather than boilerplate, and flags anything it cannot determine.

## When Claude uses this
- The user asks to "write a README" or "document the project".
- A repo has no README or an empty/stale one.
- A project is about to be shared, open-sourced, or onboarded onto.

## How it works
1. Identify the project type and stack from manifests (package.json, pyproject, go.mod, Cargo.toml, etc.).
2. Infer purpose and key features from the entry points, directory layout, and existing docs/comments.
3. Extract real install and run steps from scripts, Makefile/justfile, and CI config — do not invent commands.
4. Write the core sections: title + one-line description, features, prerequisites, install, usage/quickstart, configuration (env vars), and project structure.
5. Add testing, build/deploy, and contributing sections when the repo supports them.
6. Include a minimal working example pulled from real usage where possible.
7. Note license and badges if present; mark unresolved items as TODO for the maintainer instead of guessing.

## Output
A complete, accurate README.md with quickstart, usage, configuration, and structure sections grounded in the actual code, plus a short list of TODOs needing human input.
