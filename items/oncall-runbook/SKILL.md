---
name: oncall-runbook
description: Generates an on-call runbook for a service or incident type. Use when the user needs operational documentation for responding to alerts, outages, or recurring incidents.
---

# On-call Runbook

## What it does
Produces an actionable on-call runbook that a responder can follow under pressure. It documents how to detect, diagnose, mitigate, and recover from a specific failure mode, with exact commands, dashboards, and escalation paths — optimized for speed at 3am, not background reading.

## When Claude uses this
- The user asks for a "runbook", "on-call doc", or "incident response guide".
- A service is going to production and needs operational coverage.
- A recurring incident needs a documented, repeatable response.

## How it works
1. Define the service/alert in scope: what it does, its dependencies, and the symptom that triggers this runbook.
2. List detection signals — the alert, key dashboards, log queries, and the metrics that confirm the problem.
3. Provide a triage flow: quick checks to confirm severity, scope, and blast radius first.
4. Give step-by-step diagnosis with the exact commands/queries and what each expected output means.
5. Document mitigation/rollback actions (restart, scale, failover, feature-flag off) with their risks and how to verify recovery.
6. Add escalation: who/what team to page, when to declare an incident, and required comms.
7. Close with post-incident steps and links to related runbooks and dashboards.

## Output
A structured runbook with detection signals, triage, copy-pasteable diagnosis/mitigation commands, verification checks, and escalation/comms steps — ready for the on-call rotation.
