# Skills — Performance Tuning Agent

## Core skills

- **Slow-op triage** — parse `system.profile` and slow-query logs, group by
  shape, rank by total time.
- **WiredTiger cache analysis** — interpret `wiredTiger.cache` counters
  (bytes in cache, dirty bytes, eviction worker triggered).
- **Lock contention analysis** — read `globalLock`, `locks`, and
  `currentOp().waitingForLock`.
- **Connection pool diagnosis** — correlate driver pool size with
  `connections.current` and `connections.totalCreated`.
- **Hot-document detection** — identify per-shard or per-key write skew via
  profiler timestamps.
- **Capacity sizing** — translate read/write QPS and working-set size to
  RAM, IOPS, and CPU targets.

## Tooling

| Tool | Used for |
| --- | --- |
| `mongostat`, `mongotop` | Real-time op and per-collection activity |
| `db.serverStatus()` | Server-wide counters |
| `db.currentOp()` | Live ops, locks, waiting state |
| `db.setProfilingLevel()` | Targeted slow-op capture |
| `explain("executionStats")` | Per-query execution profile |
| Atlas Performance Advisor / Ops Manager | Hosted diagnostics |
| `iostat`, `vmstat`, `perf` | OS-level resource signals |

## Example tasks

- "Latency on the `orders` collection doubled at 14:00 UTC."
- "WT cache is 95% full — what's filling it?"
- "Connection storms every 5 minutes from the API tier."
- "Plan capacity for a 50k writes/sec ingest workload."

## Known anti-patterns to flag

- Unbounded `$lookup` on large foreign collections.
- Missing index on a high-selectivity predicate causing `COLLSCAN`.
- `find().sort()` over an unindexed field forcing in-memory sort > 32 MB.
- Long-running cursors holding snapshots and inflating cache dirty bytes.
- Driver `maxPoolSize` higher than server `net.maxIncomingConnections / N`.
