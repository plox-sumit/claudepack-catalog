---
description: Explain and optimize the SQL in your input
---

Explain and optimize the SQL query in $ARGUMENTS.

First, explain what the query does in plain language:
- Which tables and joins are involved and the relationship between them.
- What the WHERE/GROUP BY/HAVING/window logic filters and aggregates.
- What the result set represents, row by row.

Then analyze it for correctness and performance:
- Spot correctness traps: implicit cross joins, fan-out from one-to-many joins inflating aggregates, NULL handling in `NOT IN`/comparisons, missing GROUP BY columns, off-by-one ranges.
- Spot performance problems: full table scans, non-sargable predicates (functions on indexed columns, leading wildcards), missing or unused indexes, SELECT *, unnecessary DISTINCT/sorts, correlated subqueries that could be joins or window functions.

Propose an optimized rewrite that returns identical results, and explain why it is faster. Suggest specific indexes (with the exact columns and order) where they would help. If the dialect matters (Postgres, MySQL, SQLite, BigQuery, SQL Server), tailor the advice and note which one you assumed. If you can run `EXPLAIN`/`EXPLAIN ANALYZE`, do so and reference the plan. Never alter data — read-only analysis only.
