---
name: api-docs-writer
description: Generates accurate API reference documentation from real code and signatures. Use when the user needs reference docs for an HTTP API, library, or set of public functions.
---

# API Docs Writer

## What it does
Produces precise reference documentation for an API by reading the actual implementation — routes, handlers, types, and signatures — rather than inventing endpoints. It documents parameters, responses, errors, and auth exactly as the code behaves.

## When Claude uses this
- The user asks to "document the API", "write API docs", or "generate a reference".
- A new endpoint, SDK, or public function set needs reference material.
- Existing docs have drifted from the implementation and need correcting.

## How it works
1. Discover the surface: enumerate routes/handlers or exported functions and their input/output types.
2. For each endpoint, capture method, path, path/query/body params with types, defaults, and required flags.
3. Document authentication, headers, content types, rate limits, and pagination where present.
4. Specify success responses with status codes and a real example payload derived from the schema.
5. List error responses with codes, meanings, and example bodies.
6. Add a concise, copy-pasteable request example (curl or SDK call) per endpoint.
7. Note versioning and any deprecations; flag anything in code you could not resolve instead of guessing.

## Output
Structured reference docs (Markdown or OpenAPI-aligned) per endpoint/function with params, responses, errors, auth, and working examples, plus a list of anything that needs human confirmation.
