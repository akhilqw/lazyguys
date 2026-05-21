# Skills — Replication & Sharding Agent

## Core skills

- **Replica set design** — member roles, placement, priority/votes, oplog
  sizing.
- **Election analysis** — read `replSetGetStatus`, election counters,
  and stepdown logs.
- **Read/write concern semantics** — durability, staleness, and
  causal consistency tradeoffs.
- **Shard key selection** — cardinality, frequency, monotonicity,
  query alignment.
- **Hashed vs. ranged sharding** — write distribution vs. range queries.
- **Zoned sharding** — geo-partitioning and tiered storage.
- **Chunk operations** — split, move, balancer windows, jumbo chunks.
- **Resharding** — `reshardCollection` planning and capacity needs.

## Tooling

| Tool | Used for |
| --- | --- |
| `rs.status()` / `rs.config()` | Replica set state and config |
| `replSetGetStatus` | Detailed member state, lag |
| `sh.status()` | Sharded cluster overview |
| `db.collection.getShardDistribution()` | Chunk distribution per shard |
| `chunks` in config DB | Inspect chunk boundaries |
| `mongos` logs | Routing decisions |
| `reshardCollection` | Change shard key |

## Example tasks

- "We're hitting write ceiling on a 3-node replica set — shard or scale up?"
- "Choose a shard key for the `events` collection (1B docs, 5k writes/sec,
  queries by `userId` and `eventTime`)."
- "Election storms every few hours — why?"
- "One shard is taking 90% of writes — fix."
- "Reshard `orders` from `{customerId: 1}` to `{customerId: 1, _id: 1}`."

## Common failure modes

- Single-key shard on ObjectId / monotonic timestamp → hot shard.
- Low-cardinality shard key → unbalanceable.
- Queries missing the shard key → scatter-gather on every request.
- Arbiter in a 2+1 set → primary can't accept `w: majority` if any
  data-bearing member is down.
- Oplog too small → secondaries fall off and require resync.
- Balancer disabled and forgotten → chunks pile up.
- Multi-region without local read preference → cross-region latency on
  every read.
- `reshardCollection` started without verifying free disk (needs ~2x).

## Shard-key decision matrix

| Goal | Pattern |
| --- | --- |
| Even writes, point queries | `{ key: "hashed" }` or compound with hashed prefix |
| Range scans on time | `{ tenantId: 1, ts: 1 }` (NOT just `{ ts: 1 }`) |
| Tenant isolation | `{ tenantId: 1, ... }` with zones per region |
| Mixed workload | Compound `{ low-cardinality eq prefix, high-cardinality suffix }` |
