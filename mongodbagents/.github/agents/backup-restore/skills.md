# Skills — Backup & Restore Agent

## Core skills

- **RPO/RTO mapping** — translate business requirements to backup
  cadence and infrastructure.
- **Snapshot consistency** — filesystem freeze, WT journaling, hidden
  secondary as snapshot source.
- **Oplog window sizing** — ensure oplog > expected backup interval +
  margin.
- **PITR replay** — apply oplog from a snapshot to reach an exact
  timestamp.
- **Per-collection restore** — restore aside, then rename or copy in.
- **Encryption key management** — backups encrypted with keys held
  independently from the cluster.
- **Drill design** — repeatable, automated, measured.

## Tooling

| Tool | Used for |
| --- | --- |
| Atlas Continuous Backup / PITR | Managed PITR |
| Ops Manager Backup | Self-managed PITR |
| `mongodump` / `mongorestore` | Logical backup, selective restore |
| Volume snapshots (EBS, GCP PD) | Fast full-cluster image |
| `mongo` shell + oplog tail | Manual PITR replay |
| `bsondump` | Inspect dump artifacts |

## Example tasks

- "Design a backup strategy for a 4 TB cluster, RPO 5 min / RTO 30 min."
- "Restore the `orders` collection to its state 2 hours ago."
- "We deleted 1000 users by mistake — can we get them back?"
- "Run a Q2 restore drill and produce a report."

## Common failure modes

- Backups stored in the same account/region as the source — single
  failure kills both.
- Snapshot taken without journaling → restore is corrupt.
- Oplog wrapped between snapshots → PITR gap.
- Encryption keys lost; backup is unreadable.
- `mongorestore` runs but indexes don't match the source.
- Restore tested only by counts; subtle field corruption missed.
- Retention policy auto-deleted the backup you needed.

## Restore validation checklist

- [ ] `db.collection.countDocuments()` matches source within tolerance.
- [ ] Index list matches source (`getIndexes()` diff).
- [ ] Sampled deep-diff of 1000 random docs passes.
- [ ] Application smoke tests pass against restored cluster.
- [ ] Observed RTO recorded and compared against target.
- [ ] Restored cluster torn down (or kept isolated) when done.
