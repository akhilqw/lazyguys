# Skills — Aggregation Pipeline Agent

## Core skills

- **Stage ordering** for cost minimization.
- **Index-eligible `$match`** placement.
- **Pipeline-form `$lookup`** with inner `$match` / `$project`.
- **`$setWindowFields`** for running totals, rankings, moving averages.
- **`$bucket` / `$bucketAuto`** for histograms.
- **`$facet`** for multi-aggregate dashboards.
- **`$graphLookup`** for recursive lookups (with `maxDepth`).
- **Materialization** via `$merge` (idempotent upserts) and `$out`
  (full replace).
- **Time-series collections** and their native rollups.

## Stage reference (frequently used)

| Stage | Purpose | Watch out for |
| --- | --- | --- |
| `$match` | Filter | Must be first to use indexes |
| `$project` | Reshape | Use early to shrink doc size |
| `$group` | Aggregate | Memory; group key cardinality |
| `$lookup` | Join | Needs index on foreignField |
| `$unwind` | Explode arrays | Doc count multiplies |
| `$sort` | Order | Index-backed sort is ideal |
| `$limit` / `$skip` | Paginate | `$skip` is O(N) |
| `$facet` | Parallel sub-pipelines | Memory per facet |
| `$setWindowFields` | Window analytics | 5.0+ |
| `$merge` | Idempotent write-back | Target index for `on` |
| `$out` | Replace target | Destructive |

## Example tasks

- "Top 10 customers by revenue per month for the last year."
- "Join orders to users, keeping only active users, fast."
- "Build a nightly rollup of events into `events_daily`."
- "Detect sessions: gaps > 30 min between events for the same user."
- "Histogram of response times bucketed at 50ms intervals."

## Common rewrites

| Smell | Rewrite |
| --- | --- |
| `$match` after `$lookup` filtering joined fields | Push `$match` into `$lookup.pipeline` |
| `$project` then `$match` on projected field | `$match` first |
| `$group` then `$sort` then `$limit` for top-N | Add `$sort` and `$limit` inside the group strategy if possible; otherwise ensure indexed sort |
| `$unwind` then `$group` back to array | Use `$map` / `$reduce` in `$project` |
| `$lookup` on hot path | Embed via `extended reference` (schema-design) |
