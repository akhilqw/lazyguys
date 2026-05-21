# Skills — Slow Query Optimizer Agent

## Core skills

- **Repo-grounded analysis** — read `schemas/<coll>.json` and
  `indexes/<coll>.json` before reasoning. Never guess fields or indexes.
- **ESR matching** — match query shape to existing compound indexes by
  Equality, Sort, Range prefix.
- **Selectivity estimation** — combine field cardinality hints from
  schema with predicate constants to predict `keysExamined`.
- **Plan prediction** — say what `explain()` will look like *before*
  the user runs it; then verify.
- **Covered-query construction** — choose projections so all required
  fields come from the index.
- **Multikey reasoning** — detect array fields, use `$elemMatch` to
  preserve element-level semantics.
- **Pagination rewriting** — convert `skip/limit` to range-based
  (`{ _id: { $gt: lastSeen } }`) for deep pagination.
- **Pipeline shortening** — reorder/eliminate stages in short
  aggregations; defer long pipelines to `aggregation-pipeline`.

## Index-file shape detection

| Top-level shape | Interpretation |
| --- | --- |
| `[ { v, key, name, ... }, ... ]` | Raw `getIndexes()` output |
| `[ { key, options }, ... ]` | Spec list |
| `{ indexes: [...], stats: [...] }` | Indexes + `$indexStats` results |
| `{ <collection>: [...] }` | Multi-collection bundle; pick by collection name |

The agent normalizes all of these into a list of
`{ name, key, options, ops? }` internally.

## Schema-file shape detection

| Top-level shape | Interpretation |
| --- | --- |
| `{ "$jsonSchema": { ... } }` | Validator-form |
| `{ "bsonType": ..., "properties": ... }` | Bare `$jsonSchema` body |
| `{ "samples": [ doc, doc, ... ] }` | Inferred from sample docs |
| Single doc `{ ... }` | One sample doc |
| `{ "fields": { "<path>": { type, cardinality? } } }` | Explicit field map |

## Diagnosis cheat sheet

| Symptom in `explain()` | Likely cause | Typical fix |
| --- | --- | --- |
| `COLLSCAN` | No index on leading predicate | Add/align index prefix |
| `IXSCAN` with `keysExamined >> nReturned` | Leading key low-cardinality, or wrong ESR order | Reorder index keys; add a more selective leading key |
| `SORT_KEY_GENERATOR` | In-memory sort | Add sort field to index (ESR: after equality) |
| `FETCH > IXSCAN`, projection of few fields | Not covered | Add fields to projection list, ensure all are in index |
| `OR > [IXSCAN, IXSCAN]` | `$or` over different fields | Often fine; if both branches scan a lot, redesign |
| Multikey index, huge `keysExamined` | Array predicate fanout | Use `$elemMatch`; consider redesigning array shape |
| Plan flips between runs | Two plans tied; cache instability | Investigate, possibly `planCacheClear` then re-warm |
| `executionTimeMillis` ≫ explain estimate | Working set not in cache | Hand off to `performance-tuning` |

## Common rewrites

| Smell | Rewrite |
| --- | --- |
| `{ $or: [{ a: 1 }, { a: 2 }] }` | `{ a: { $in: [1, 2] } }` |
| `{ name: /foo/ }` | `{ name: /^foo/ }` (anchored, case-sensitive) |
| `find({...}).sort({ts:-1}).limit(20)` w/ in-memory sort | Add `ts` to the index as the last (sort) key in matching direction |
| `find({...}).skip(10000).limit(20)` | Range cursor: `find({..., _id:{$gt:lastSeen}}).sort({_id:1}).limit(20)` |
| `{ a: { $ne: x } }` on indexed field | Reformulate positively (`$in` of valid values) when domain is small |
| `{ a: { $nin: [...100 vals...] } }` | Same — reformulate; `$nin` is non-selective |
| `find({...})` returning whole doc when caller needs `_id, name` | Add projection `{ _id: 1, name: 1 }`, then ensure index covers it |
| `{ "arr.x": 1, "arr.y": 2 }` over an array | `{ arr: { $elemMatch: { x: 1, y: 2 } } }` |
| `aggregate([{$project},{$match}])` | Swap: `[{$match},{$project}]` |
| `aggregate([..., {$lookup}, {$match: { "joined.x": 1 }}])` | Push `$match` into `$lookup.pipeline` |
| `find({ ts: { $gt: ISODate(...) } })` no index | Add index `{ ts: 1 }` (or compound with tenant) |
| `findOneAndUpdate({...}, ..., {sort: {...}})` with unindexed sort | Add the sort to the index |

## Tooling reference

| Command | Use |
| --- | --- |
| `db.<c>.find(q).explain("executionStats")` | Per-query profile |
| `db.<c>.find(q).explain("allPlansExecution")` | Compare candidate plans |
| `db.<c>.getIndexes()` | Confirm current indexes match `indexes/<c>.json` |
| `db.<c>.aggregate([{ $indexStats: {} }])` | Usage per index |
| `db.<c>.stats()` / `.collStats` | Size, avg doc size |
| `db.setProfilingLevel(1, { slowms: 500, sampleRate: 0.1 })` | Capture shapes after rollout |
| `db.system.profile.find({ ns: "...", millis: { $gt: 500 } })` | Post-rollout slow ops |

## Example tasks (the things you'd ask this agent)

- "This query on `orders` takes 4s — fix it."
- "Why is this `findOneAndUpdate` on `jobs` slow during the morning spike?"
- "We added a `sort` on `createdAt` and it got slow — rework it."
- "Our deep pagination on `events` (skip 50000) is timing out — fix."
- "Audit this list of 12 slow shapes from yesterday and group them by
  the smallest set of index changes that would fix them all."

## Anti-patterns this agent will refuse

- Adding an index with the same key spec as an existing one (would be
  rejected by the server anyway, but worth flagging in review).
- Adding an index per slow shape without checking for compound
  consolidation opportunities.
- Suggesting `hint()` to mask a planner mismatch instead of fixing the
  underlying selectivity issue.
- Recommending `allowDiskUse: true` to "fix" a memory-spilling sort or
  group.
- Schema "fixes" that are really just throwing data into another shape
  to dodge the query problem — escalate to `schema-design` if the
  schema is the actual root cause.

## Worked mini-example

Input:

```js
db.orders.find({
  tenantId: "T1",
  status: { $in: ["NEW", "PROCESSING"] },
  createdAt: { $gt: ISODate("2026-05-01") },
}).sort({ createdAt: -1 }).limit(50)
// observed: 4.1s, COLLSCAN
```

`schemas/orders.json` says `tenantId` is high cardinality, `status` is
low (5 values), `createdAt` is a Date.

`indexes/orders.json` shows only `{ _id: 1 }` and `{ status: 1 }`.

Diagnosis: leading equality is `tenantId` (high cardinality), but no
index starts with it. `{ status: 1 }` is too low-cardinality to help.
COLLSCAN of a large collection is the 4s.

Rewrite: query is already well-formed; no rewrite suffices alone.

New index: `{ tenantId: 1, status: 1, createdAt: -1 }`
- ESR: `tenantId` (eq), `status` (eq, low-card but acceptable as
  secondary), `createdAt` (sort + range).
- Covers the sort in the requested direction.
- Drop `{ status: 1 }` after a 7-day soak with `$indexStats`.

Expected plan: `IXSCAN` on the new index, `keysExamined ≈ 50`, no
`SORT` stage, `executionTimeMillis < 50`.
