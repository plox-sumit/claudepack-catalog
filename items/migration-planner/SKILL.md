---
name: migration-planner
description: Plans a safe, staged data or code migration with rollback at each step. Use when the user needs to change a schema, move data, or migrate a system without downtime or loss.
---

# Migration Planner

## What it does
Designs a staged migration plan that moves data or code safely, with each stage independently deployable, verifiable, and reversible. It favors expand/contract patterns and backfill-then-cutover sequencing so the system stays correct and available throughout.

## When Claude uses this
- The user asks to "plan a migration", "change the schema", or "move this data safely".
- A breaking schema/data change must ship without downtime or loss.
- A system is being moved between stores, services, or formats.

## How it works
1. Define the start and end state precisely, plus constraints: downtime budget, data volume, and consistency needs.
2. Decompose into reversible stages using expand/contract: add new structures, dual-write, backfill, read-switch, then remove old.
3. For each stage, specify the deploy step, how to verify success, and how to roll back if it fails.
4. Plan the backfill: batched, idempotent, resumable, and throttled to protect production load.
5. Add consistency checks (counts, checksums, shadow reads) to prove old and new agree before cutover.
6. Sequence app code changes to be backward-compatible with both schemas during the transition.
7. Define the cutover and final cleanup steps, plus monitoring and a go/no-go checkpoint per stage.

## Output
A staged migration plan where every step is deployable, verifiable, and reversible — covering backfill strategy, consistency checks, cutover, rollback, and a final cleanup phase.
