# Skills — Monitoring & Diagnostics Agent

## Core skills

- **SLO definition** — translate user-facing latency/availability
  targets into measurable indicators.
- **Metric inventory** — pick the right counters from `serverStatus`,
  `replSetGetStatus`, and `sh.status` for each concern.
- **Burn-rate alerting** — multi-window/multi-burn-rate (e.g. 1h@14.4x
  AND 5m@14.4x) for SLO pages.
- **Profiler tuning** — sample rate and `slowms` chosen so the profiler
  costs < 1% of cluster CPU.
- **Log parsing** — extract slow-query shapes, lock messages, election
  events, and connection errors from `mongod.log`.
- **Runbook authoring** — validate → triage → mitigate → escalate, with
  copy-pasteable commands.

## Key metrics catalog

| Area | Metric | Watch for |
| --- | --- | --- |
| Ops | `opcounters.{insert,query,update,delete,getmore,command}` | Sudden shifts in mix |
| Latency | `opLatencies.{reads,writes,commands}` | p99 vs. SLO |
| Connections | `connections.{current, available, totalCreated}` | totalCreated rate (storms) |
| Network | `network.{bytesIn, bytesOut, numRequests}` | Saturation |
| WT cache | `wiredTiger.cache.{bytes_currently_in_the_cache, tracked_dirty_bytes, pages_evicted_*}` | Dirty % > 20%, forced evictions |
| WT checkpoints | `wiredTiger.transaction.transaction_checkpoint_*` | Checkpoint duration spikes |
| Replication | `replSetGetStatus.members[].optimeDate` | Lag growing |
| Oplog | `oplog.rs` stats | Window < 24h |
| Locks | `globalLock.{currentQueue, activeClients}` | Queue depth growing |
| Elections | `electionMetrics` | Any non-zero increase |
| Sharded | chunk count per shard, jumbo chunks | Skew, jumbo > 0 |

## Tooling

| Tool | Used for |
| --- | --- |
| `db.serverStatus()` | Counters source of truth |
| `db.currentOp()` | Live op investigation |
| `db.setProfilingLevel(1, { slowms, sampleRate })` | Shape capture |
| MongoDB exporter (Prometheus) | Metric scrape |
| Atlas / Ops Manager | Hosted dashboards & alerts |
| Datadog / New Relic integrations | APM tie-in |
| `mongod.log` + structured log shipping | Search and slow-query mining |

## Example tasks

- "Set up Prometheus scraping and a baseline dashboard for a 3-node
  replica set."
- "Our pager fires 5x/night on cache pressure — make it useful or
  silence it."
- "Build a runbook for replication lag > 60s."
- "After-action: reconstruct what happened during last night's incident
  from logs and metrics."

## Anti-patterns

- Alerting on absolute thresholds without windows ("CPU > 80%" fires
  during every checkpoint).
- Profiling at level 2 on production ("we want all the data") — kills
  the cluster you're trying to observe.
- Shipping un-redacted query payloads to third-party tools.
- One giant dashboard that no one reads; prefer task-oriented views.
- Alerts that say "investigate" but don't link to a runbook.
