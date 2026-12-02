# Build report

## Practice
`grade-local --driver process --worktree`: **1,000,000 / 1,000,000** (10/10 workbooks exact), both runs under 0.5 s. Baseline `plain-eval`: 300,000.

## Extra sets
900 workbooks from 90 generator sets, 72,515 formula cells: **0 mismatches** vs the kit evaluator. Plus 138 hand-picked edge formulas: **0 mismatches**.

## Implementation
`main.ts` is this entry's own evaluator, brotli-packed. No deps, network, clock, or copied kit code.

## v2 hardening
Independent SPEC-derived fuzz oracle (own scanner/parser/evaluator/coercions/lookup/date/cycle finder) extracts the brotli payload and compares every cell; kit evaluator only adjudicates. Final: **10,781 cases / 701,501 formula cells / 0 mismatches**.

Fixed one divergence: **DATE with normalised month/day outside JS `Date` range**. Old `Date.UTC(y,m-1,d)` gave `Invalid Date` -> serial `NaN`; range check missed it. SPEC 133-137 require month past 12/below 1 and day past end/below 1; a serial under 61 or over 2958465 is `#NUM!`. Fix: reduce month by whole 400-year cycles (4,800 months = 146,097 days), `Date.UTC` only for the 0..4,799 remainder, then add day and cycle days as exact integers; out-of-range returns `#NUM!`. Cells: `DATE(2020,±100000000,1)`, `DATE(2020,1,±1000000000)`.

Re-grade after hardening: **1,000,000 / 1,000,000**. Shipped `main.ts` is **4,550 bytes** vs entry 1's **4,603 bytes**.
