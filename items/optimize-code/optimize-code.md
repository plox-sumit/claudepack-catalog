---
description: Find and apply performance improvements in your input
---

Find and apply performance improvements in $ARGUMENTS.

First measure or reason before changing anything. Read the target code and identify the real cost drivers — do not micro-optimize what does not matter. Look specifically for:
- Algorithmic issues: nested loops over the same data, O(n^2) where a map/set gives O(n), repeated work that could be hoisted or memoized.
- Wasted I/O: queries inside loops (N+1), sequential awaits that could run in parallel, missing batching or caching, redundant reads.
- Allocation and copying: needless clones, large intermediate structures, rebuilding values every render/iteration.
- Hot-path overhead: work done eagerly that could be lazy, or inside a render/request path that could be cached.

For each issue, state the problem, its estimated impact (big-O or rough cost), and the fix. Then apply the changes that are clearly worth it, preserving behavior exactly — same inputs, same outputs, same error handling.

After editing: run the tests if available, and explain what you changed and the expected improvement. Flag any optimization you deliberately skipped because it would hurt readability for negligible gain.
