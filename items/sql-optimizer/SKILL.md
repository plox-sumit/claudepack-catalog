---
name: sql-optimizer
description: Analyzes and speeds up slow SQL queries using execution plans and indexing. Use when a query is slow, a report times out, or the user wants to tune database performance.
---

# SQL Optimizer

## What it does
Diagnoses why a SQL query is slow by reading its execution plan, then proposes targeted fixes — better indexes, rewritten predicates, reduced row scanning — and verifies the improvement. It reasons from the plan and statistics, not from guesses about what "should" be fast.

## When Claude uses this
- A query, report, or endpoint backed by SQL is slow or timing out.
- The user asks to "optimize this query", "add an index", or "speed up the DB".
- A query plan shows full scans, large sorts, or nested-loop blowups.

## How it works
1. Capture the query, the actual `EXPLAIN ANALYZE` plan, table sizes, and existing indexes.
2. Find the cost drivers in the plan: full table scans, expensive sorts, hash spills, or nested loops over large sets.
3. Check predicate sargability — functions on indexed columns, leading wildcards, and implicit type casts that defeat indexes.
4. Propose fixes: composite/covering indexes matching the filter+sort, rewritten joins, pushed-down filters, or pagination.
5. Estimate index trade-offs (write cost, storage) and avoid redundant indexes.
6. Re-run `EXPLAIN ANALYZE` after each change to confirm fewer rows read and lower cost.
7. Consider set-based rewrites, avoiding N+1 patterns, and caching when query tuning alone is insufficient.

## Output
The root cause from the execution plan, specific index or rewrite recommendations with DDL, before/after plan and timing, and notes on trade-offs.
