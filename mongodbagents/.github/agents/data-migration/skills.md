# Skills — Data Migration Agent

## Core skills

- **Expand/Migrate/Contract** orchestration for zero-downtime schema
  evolution.
- **Idempotent batch writers** using `bulkWrite` with deterministic
  filters.
- **Change-stream tailing** with resume tokens for live sync.
- **`mongosync`** for cluster-to-cluster migrations (Atlas/EA).
- **`mongodump`/`mongorestore`** for offline moves and per-collection
  exports.
- **Oplog-aware throttling** to keep secondaries caught up.
- **FCV management** for major-version upgrades.

## Tooling

| Tool | Used for |
| --- | --- |
| `bulkWrite({ ordered: false })` | High-throughput batches |
| `$out` / `$merge` | Aggregation-driven transforms |
| Change streams (`watch`) | Live tailing during cutover |
| `mongosync` | Cluster-to-cluster |
| `mongodump` / `mongorestore` | Offline move, partial restore |
| Feature flags | App-layer cutover control |

## Example tasks

- "Rename `userId` to `user_id` on a 500M doc collection, no downtime."
- "Split `events` into `events_active` and `events_archive` by date."
- "Move `payments` from cluster A to cluster B with < 5 min cutover."
- "Upgrade 5.0 → 6.0 → 7.0 across a 9-node sharded cluster."

## Common failure modes

- Backfill stalls replication; secondaries fall off the oplog window.
- Non-idempotent backfill produces duplicates on retry.
- Cutover happens but old code path still writes the old shape.
- Verification by count only — misses field-level divergence.
- `featureCompatibilityVersion` advanced before all nodes are on the
  new binary, blocking downgrade.
- `mongorestore` into a collection with mismatched indexes silently
  reindexes.

## Backfill script skeleton

```js
const BATCH = 1000;
let cursor = checkpoints.findOne({ name }) ?? { lastId: ObjectId("000000000000000000000000") };

while (true) {
  const docs = db.source.find({ _id: { $gt: cursor.lastId } })
                        .sort({ _id: 1 })
                        .limit(BATCH)
                        .toArray();
  if (!docs.length) break;

  const ops = docs.map(d => ({
    updateOne: {
      filter: { _id: d._id },
      update: { $set: transform(d) },
      upsert: false,
    }
  }));
  db.source.bulkWrite(ops, { ordered: false });

  cursor.lastId = docs.at(-1)._id;
  checkpoints.updateOne({ name }, { $set: cursor }, { upsert: true });
  sleep(throttleMs);
}
```
