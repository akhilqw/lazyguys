# Skills — Query Optimization Agent

## Core skills

- **`explain()` interpretation** — read `queryPlanner`, `winningPlan`,
  `rejectedPlans`, and `executionStats` to identify wasted work.
- **Index-prefix matching** — verify the query filter aligns with a usable
  index prefix (ESR rule: Equality, Sort, Range).
- **Covered-query construction** — choose projections so all required
  fields come from the index.
- **Predicate normalization** — collapse equivalent forms (`$in`, `$or`,
  `$eq`) to the one the planner uses best.
- **Sort/limit reasoning** — recognize when `SORT_KEY_GENERATOR` indicates
  an unindexed sort, and how `limit` interacts with index ordering.
- **Plan-cache awareness** — understand plan stability and when
  `planCacheClear` is appropriate.

## Tooling

| Tool | Used for |
| --- | --- |
| `explain("executionStats")` | Per-query profile |
| `explain("allPlansExecution")` | Compare candidate plans |
| `db.system.profile` | Capture slow shapes |
| `getPlanCache().list()` | Inspect cached plans |
| `mongosh` aggregation explainer | Per-stage cost breakdown |

## Example tasks

- "Rewrite `find({status:{$in:['A','B']}, createdAt:{$gt:X}})` to use the
  `{status:1, createdAt:1}` index efficiently."
- "This `update` is doing a `COLLSCAN`. Fix it without adding an index."
- "Covered query for `findOne({email})` returning `{_id, tenantId}`."
- "Why is the planner picking the wrong index after a data shift?"

## Common rewrites

| Smell | Rewrite |
| --- | --- |
| `{ $or: [{ a: 1 }, { a: 2 }] }` | `{ a: { $in: [1, 2] } }` |
| `{ name: /foo/ }` | `{ name: /^foo/ }` |
| `find().sort().limit()` w/ in-memory sort | Reorder index keys to ESR |
| `aggregate([{$project},{$match}])` | Swap to `[{$match},{$project}]` |
| `$lookup` then `$match` on joined doc | Push `$match` into `$lookup.pipeline` |
| Large `$nin` / `$ne` on indexed field | Reformulate as positive predicate |
