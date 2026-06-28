---
name: threat-model
description: Produces a STRIDE-style threat model for a feature or system. Use when designing or reviewing security for a new feature, service, or data flow.
---

# Threat Model

## What it does
Builds a structured threat model of a feature using the STRIDE framework. It maps the system's components, data flows, and trust boundaries, enumerates threats per element, and recommends prioritized mitigations — turning vague "is this secure?" questions into a concrete risk list.

## When Claude uses this
- The user asks to "threat model", "do a security design review", or "what could go wrong".
- A new feature handles auth, payments, PII, or crosses a trust boundary.
- A design needs security analysis before implementation.

## How it works
1. Scope the system: list components, data stores, external entities, and the data that flows between them.
2. Draw trust boundaries (network edges, auth boundaries, process/service splits) where privilege changes.
3. For each element and data flow, enumerate STRIDE threats: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
4. Rate each threat by likelihood and impact to prioritize what matters.
5. Propose a concrete mitigation per significant threat (authn/z, encryption, validation, signing, rate limits, least privilege).
6. Note residual risk and assumptions, and call out the highest-priority items to fix first.
7. Highlight any sensitive data handling that needs compliance attention.

## Output
A STRIDE threat table mapping threats to components and data flows, each with a risk rating and a specific mitigation, plus a prioritized remediation list and residual-risk notes.
