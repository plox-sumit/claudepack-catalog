---
name: perf-profiler
description: Finds and fixes performance hotspots using measurement, not guesswork. Use when code is slow, latency is high, or the user wants to optimize for speed or resource use.
---

# Performance Profiler

## What it does
Locates the real performance bottlenecks in code by measuring before changing anything, then targets the largest contributors. It avoids speculative micro-optimizations and verifies that each change actually improves the metric that matters.

## When Claude uses this
- The user reports slowness, high latency, high memory, or wants to "optimize".
- A request, query, page load, or job is missing a performance target.
- Premature optimization needs to be replaced with evidence-based work.

## How it works
1. Define the metric and target (p95 latency, throughput, memory, CPU) and a representative workload to measure.
2. Establish a baseline by profiling — flame graphs, timers, query plans, or built-in profilers — never guess the hotspot.
3. Rank hotspots by their share of total cost and attack the biggest first (Amdahl's law).
4. Identify the cause: N+1 queries, unnecessary allocation, blocking I/O, bad algorithm complexity, missing cache/index.
5. Apply one targeted fix, then re-measure under the same workload to quantify the gain.
6. Watch for regressions in correctness and in other metrics (memory vs. CPU trade-offs).
7. Stop when the target is met; document remaining hotspots and their estimated payoff.

## Output
A before/after measurement, the specific bottleneck(s) found, the fix applied, the realized improvement, and a prioritized list of any remaining opportunities.
