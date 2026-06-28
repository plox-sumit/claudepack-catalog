---
description: Bump the version and update the changelog (patch/minor/major)
---

Bump the project version and update the changelog. $ARGUMENTS gives the bump type — `patch`, `minor`, or `major` (or an explicit version like `2.1.0`). If it's unclear, infer the right bump from the unreleased changes per semver and confirm with me.

Steps:
1. Find the current version (package.json, pyproject.toml, Cargo.toml, VERSION file, etc.) and compute the new one per semver: patch = backward-compatible fixes, minor = backward-compatible features, major = breaking changes.
2. Update the version in every place it's declared (manifest, lockfile if the tooling updates it, `__version__`/constants, README badges if present). Keep them consistent.
3. Update CHANGELOG.md in Keep a Changelog style: move items from Unreleased into a new `## [X.Y.Z] - YYYY-MM-DD` section grouped under Added/Changed/Fixed/Removed/Deprecated/Security. If no changelog exists, generate entries from the git commits since the last version tag and create one.
4. Show me the diff. Do not commit or tag unless I confirm; when I do, use a `chore(release): vX.Y.Z` commit and a matching annotated tag.

Use today's date. Don't include trivial/internal commits in user-facing notes. Flag any breaking changes prominently.
