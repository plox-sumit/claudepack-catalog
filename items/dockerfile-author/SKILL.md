---
name: dockerfile-author
description: Writes small, secure, well-cached Dockerfiles for an application. Use when the user needs to containerize an app or improve an existing Dockerfile's size, security, or build speed.
---

# Dockerfile Author

## What it does
Authors a Dockerfile tuned for small image size, fast cached rebuilds, and a reduced attack surface. It picks an appropriate base, orders layers for cache efficiency, uses multi-stage builds to drop build-time bloat, and runs the app as a non-root user.

## When Claude uses this
- The user asks to "containerize", "write a Dockerfile", or "dockerize" an app.
- An existing image is too large, slow to build, or runs as root.
- A build needs better layer caching in CI.

## How it works
1. Detect the language/runtime and how the app is built and started, from the project's manifests and scripts.
2. Choose a minimal, pinned base image (slim/alpine/distroless) appropriate to the runtime.
3. Use a multi-stage build: a builder stage for compilation/deps, a lean final stage with only runtime artifacts.
4. Order instructions so dependency manifests are copied and installed before app source, maximizing layer cache reuse.
5. Add a `.dockerignore` to keep the build context (and image) small and free of secrets.
6. Harden: run as a non-root `USER`, drop unneeded packages, set `WORKDIR`, and add a `HEALTHCHECK`.
7. Set a correct `ENTRYPOINT`/`CMD`, expose ports, and document required build args and env vars.

## Output
A multi-stage, non-root Dockerfile plus a matching .dockerignore, optimized for size and cache, with notes on base-image choice and any build/runtime configuration needed.
