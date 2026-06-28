---
name: release-notes-writer
description: Turns a range of commits into grouped, human-readable release notes. Use when cutting a release, drafting a changelog entry, or summarizing what changed since a tag.
---

# Release Notes Writer

## What it does
Reads the commit history between two points and produces release notes grouped by change type, written for the people who consume the release. It translates terse commit subjects into clear user-facing entries and surfaces breaking changes prominently.

## When Claude uses this
- The user asks for "release notes", a "changelog entry", or "what changed since vX".
- A version is being tagged or published.
- A sprint/milestone needs a summary of shipped work.

## How it works
1. Determine the commit range (e.g. `git log <last-tag>..HEAD`) and read subjects, bodies, and merged PR titles.
2. Parse Conventional Commit types where present; otherwise infer intent from the message and diff scope.
3. Group entries into Features, Fixes, Performance, Docs, and Internal/Chore; drop noise like merge commits.
4. Rewrite each entry in clear, user-facing language describing the impact, not the implementation.
5. Pull breaking changes to the top under a clear heading, with migration guidance when available.
6. Link PRs/issues and credit contributors; add the version number and date.
7. Keep internal-only churn in a collapsed or final section so user-relevant changes lead.

## Output
Release notes grouped by type with a prominent breaking-changes section, user-facing wording, PR/issue links, and a version header — ready to paste into a changelog or release.
