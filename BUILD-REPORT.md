# Build report

## Practice
`grade-local --driver process --worktree`: **1,000,000 / 1,000,000** (10/10 workbooks exact, every formula cell). Both executions were under 0.5 s against the 60 s budget. House baseline `plain-eval`: 300,000.

## Extra sets
90 random generator sets = 900 workbooks, 72,515 formula cells, **0 mismatches** against the kit evaluator at 1e-9 relative tolerance. Also 138 hand-picked edge formulas (dates, coercions, comparisons, lookup modes, INDEX, errors, cycles): **0 mismatches**.

## Implementation
`main.ts` is this entry's own evaluator, packed as a brotli stream to fit the size cap. It has no dependencies, no network, no clock and no code copied from the kit evaluator.
