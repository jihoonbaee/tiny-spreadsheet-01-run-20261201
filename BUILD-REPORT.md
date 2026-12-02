# Build report

## Practice
`grade-local --driver process --worktree`: **1,000,000 / 1,000,000** (10/10 workbooks exact, every formula cell). Both executions were under 0.5 s against the 60 s budget. House baseline `plain-eval`: 300,000.

## Extra sets
90 random generator sets = 900 workbooks, 72,515 formula cells, **0 mismatches** against the kit evaluator at 1e-9 relative tolerance. Also 138 hand-picked edge formulas (dates, coercions, comparisons, lookup modes, INDEX, errors, cycles): **0 mismatches**.

## Implementation
`main.ts` is this entry's own evaluator, packed as a brotli stream to fit the size cap. It has no dependencies, no network, no clock and no code copied from the kit evaluator.

## v2 hardening

Added a differential fuzz harness (`fuzz.mjs`) with an independent SPEC-derived oracle (own scanner, precedence-climbing parser, evaluator, coercions, function set, lookup rules, date arithmetic and reference-graph/cycle finder). It extracts the actual brotli payload from `main.ts` and compares every formula cell against the oracle; the kit evaluator is imported only as an adjudicator. Final run: **10,781 cases / 701,501 formula cells / 0 mismatches** (and 0 oracle-vs-reference mismatches).

One divergence family was found and fixed: **DATE with a normalised month/day outside JavaScript's `Date` range**. The old evaluator used `Date.UTC(y,m-1,d)`; huge month/day values produced `Invalid Date`, the serial became `NaN`, and the range check missed it, writing `NaN` instead of an error. SPEC lines 133-137 require the month to run past 12 / below 1 and the day past its end / below 1, and that "A serial under 61 or over 2958465 (the last day of 9999) is `#NUM!`." Fix: reduce the month by whole 400-year Gregorian cycles (4,800 months = 146,097 days), use `Date.UTC` only for the remaining 0..4,799 month offset with the original year, then add the day and cycle days as exact integers; out-of-range values now return `#NUM!`. Representative cells: `DATE(2020,±100000000,1)`, `DATE(2020,1,±1000000000)`, plus their sweeps.

Re-grade after hardening: `grade-local --driver process` **1,000,000 / 1,000,000**. Shipped `main.ts` is **4,550 bytes**, versus entry 1's **4,603 bytes**.
