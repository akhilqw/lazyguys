# Skills — Cost Optimizer Agent

## Core skills

- **Working-set sizing** — translate index sizes, hot-doc volumes, and
  access patterns into a RAM target.
- **Atlas tier modeling** — map workload (QPS, doc size, working set)
  to M-tier (M10..M700), storage class, and autoscaling bounds.
- **Self-managed node sizing** — VM shape, EBS / Premium SSD class,
  IOPS provisioning, NVMe vs. network-attached tradeoffs.
- **Connection budget planning** — driver pool × app instances vs.
  server max, with mongos fan-out for sharded.
- **Storage lifecycle design** — TTL indexes, Online Archive policies,
  archive collections via `$merge`, cold export to object storage.
- **Index cost analysis** — write amplification, storage cost, build
  cost; identify consolidation candidates.
- **Expensive-query leaderboard** — rank by `total millis = calls ×
  per-op cost` from the profiler.
- **Non-prod cost hygiene** — pause schedules, dev/stage right-sizing,
  shared dev clusters.

## Atlas tier heuristics

| Working set | Suggested floor tier | Notes |
| --- | --- | --- |
| < 2 GB | M10 | Dev / small production only |
| 2–8 GB | M20–M30 | Small production |
| 8–32 GB | M40–M50 | Medium production |
| 32–128 GB | M60–M80 | Large production |
| > 128 GB | M140+ or shard | Consider sharding before vertical limit |

These are starting points, not gospel — verify with the workload's
QPS and saturation profile.

## Tooling

| Tool | Used for |
| --- | --- |
| Atlas billing / invoice export | Line-item cost attribution |
| Cloud cost explorer (AWS / Azure / GCP) | Self-managed cost attribution |
| `db.stats()` / `db.collection.stats()` | Storage and index size |
| `db.collection.aggregate([{$indexStats:{}}])` | Index usage |
| `db.serverStatus().wiredTiger.cache` | Working-set fit signal (eviction, dirty bytes) |
| Atlas Performance Advisor | Hosted index + slow-query suggestions |
| Atlas Online Archive | Managed warm tier |
| Profiler (`system.profile`) | Expensive-query inventory |
| `$merge` to archive collection | Self-managed warm tier pattern |

## Example tasks

- "Atlas bill jumped 40% last month with the same QPS — explain and
  fix."
- "Plan the working-set fit for a new 200M-doc collection at 2k writes/s."
- "Should we shard or upgrade to M140? Working set is 95 GB."
- "Archive `events` older than 90 days from primary to Online Archive
  without breaking the dashboards that query the last 6 months."
- "Build a query-budget leaderboard and route top 10 for optimization."
- "Dev clusters cost $4k/mo — get it to $1k."

## Heuristics

- A cluster whose CPU sits ≤ 30% steady-state is over-tiered; check
  before bumping.
- A cluster whose WT cache dirty % is consistently > 20% is
  under-RAMed (or under-IOPSed) — tier-bump is justified.
- Index size > 30% of collection size is a smell; ask `index-advisor`
  for a consolidation pass.
- A query budget that retires < 50% of the top-10 in a quarter means
  optimization tickets aren't getting prioritized — escalate.
- Online Archive pays for itself when > 70% of a collection's bytes
  are accessed < 10% of the time.
- Autoscaling without a ceiling is a budget incident waiting to
  happen.

## Anti-patterns

- Scaling tier to mask a missing index. (Pay forever to avoid a 15-min
  ticket.)
- Cold compliance data sitting on primary's hot tier "in case Audit
  asks." Move it to cold; keep the query path documented.
- Spot / preemptible primaries.
- Dev cluster on the same tier as prod "to keep parity," with 5%
  utilization.
- Unbounded log retention masquerading as "for debugging."
- Atlas Search indexes on collections that don't actually use search.
- One mega-collection forcing a tier-up where bucketing or per-tenant
  splitting would solve it (handoff to `schema-design`).

## Worked mini-example

Cluster: M60 Atlas, $X/mo. Working set 28 GB; M60 = 64 GB RAM. CPU
22% steady, p99 read latency well within SLO. `$indexStats` shows 4
zero-ops indexes over 14 days on the largest collection.

Recommendations:
1. **[HIGH] Downsize to M50** (32 GB RAM) — working set fits with
   headroom; savings ≈ 40%. Rollback in < 1 h. Verify: WT cache dirty
   % < 20%, p99 holds for 7 d.
2. **[MEDIUM] Drop 4 unused indexes** — handoff to `index-advisor`;
   savings on storage modest, write throughput improves.
3. **[MEDIUM] Online Archive** for `events` docs older than 60 d
   (largest collection by storage; 80% never queried).
4. **[LOW] Set autoscale ceiling at M60** — current change keeps M50
   as floor, M60 as ceiling.

Re-review in 30 days.
