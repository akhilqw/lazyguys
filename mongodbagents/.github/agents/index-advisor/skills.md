# Skills — Index Advisor Agent

## Core skills

- **ESR ordering** — apply Equality, Sort, Range rule to compound indexes.
- **Index intersection awareness** — recognize when the planner can vs.
  cannot intersect two single-field indexes (rarely the right answer).
- **Prefix subsumption** — detect when one compound index makes another
  redundant.
- **Partial index design** — pick a `partialFilterExpression` that excludes
  the bulk of documents while still covering target queries.
- **Multikey reasoning** — predict index size and update cost for arrays.
- **Wildcard / text / geospatial** — know when each is appropriate and
  their limits (one text index per collection, etc.).
- **Build cost estimation** — translate doc count and avg key size to
  build time and disk usage.

## Tooling

| Tool | Used for |
| --- | --- |
| `getIndexes()` | Current set |
| `$indexStats` | Usage counters |
| `explain()` | Confirm index selection |
| `collStats().indexSizes` | Storage cost per index |
| `currentOp({ "command.createIndexes": { $exists: true } })` | Build progress |
| Atlas Performance Advisor | Hosted recommendations to cross-check |

## Example tasks

- "Consolidate 12 overlapping indexes on `events` into ≤ 4."
- "Design an index for `find({tenant, status}).sort({createdAt:-1}).limit(20)`."
- "Should this be a partial index? 95% of docs have `archived: false`."
- "Plan a unique index build on `users.email` with 200M existing rows."

## Heuristics

- A single compound index serving many shapes beats many single-field
  indexes.
- An index whose first key has < 10 distinct values is almost never the
  right leading key.
- Index size > 30% of collection size is a smell; revisit.
- A unique partial index can enforce conditional uniqueness (e.g. unique
  email only when `deletedAt` is null).
- For "find latest N per group" patterns, the index must end with the sort
  field in the right direction.
