# Skills — Change Management Agent

## Core skills

- **Risk classification** of MongoDB changes (Low / Medium / High /
  Critical) with consistent criteria.
- **Reversibility analysis** — for every step, what's the path back.
- **Staging plan design** sized to risk and traffic.
- **Success-criteria authoring** — pre-defined observable metrics
  with rollback thresholds.
- **Pre-flight checks** per change type (schema, index, role,
  topology, version, config, destructive).
- **Coordination** with on-call, compliance, and cost owners.
- **Outcome record-keeping** as audit evidence (SOC 2 CC8).

## Change-type pre-flight checklists

### Schema validator
- [ ] New validator introduced with `validationLevel: "moderate"`,
      `validationAction: "warn"`.
- [ ] Soak period planned before promotion to `"error"`.
- [ ] Log monitoring in place for `documentValidationFailure`.

### Index add (replica set / sharded)
- [ ] Rolling build plan (replicas first; per-shard rolling).
- [ ] Disk headroom verified (index ≤ 30% of collection size is OK;
      larger flagged).
- [ ] Not overlapping an existing index (`$indexStats` checked).
- [ ] Maintenance window if peak-time / unique on existing data.

### Index drop
- [ ] ≥ 7 days of `$indexStats.accesses.ops` at zero.
- [ ] No analytical / cron / BI job uses the index (asked owner).
- [ ] Add-then-drop separation (this is a separate change from the
      add).

### Role / user changes
- [ ] Least privilege; scoped to `{ db, collection }`.
- [ ] No `anyResource`, no wildcard actions.
- [ ] Service account, not human; or time-boxed elevated access for
      a named human task.

### Topology — replica set
- [ ] `replSetReconfig` diff recorded.
- [ ] Voting member count preserves `w: "majority"` durability.
- [ ] No arbiter in production.
- [ ] Oplog window > 24 h post-change.

### Topology — sharded
- [ ] Shard key change uses `reshardCollection` (≥ 5.0).
- [ ] 2× disk headroom available during reshard.
- [ ] Balancer state managed during the operation.

### Version upgrade
- [ ] Binaries rolled (secondaries → primary stepdown → former
      primary).
- [ ] Soak post-binary, before FCV advancement.
- [ ] FCV advancement separate change.
- [ ] Downgrade path documented.

### Config edits
- [ ] Diff recorded.
- [ ] Restart required? Rolling plan.
- [ ] Atlas project change — captured via API export for audit.

### Destructive (drop, restore, mass delete, control reductions)
- [ ] Pre-change backup verified.
- [ ] Two-person execution.
- [ ] Time-boxed (where reduction of control is involved).
- [ ] Automatic restoration of controls scheduled.

## Risk-matrix examples

| Change | Risk |
| --- | --- |
| Add hidden secondary | Low |
| Add a partial index, low-write collection | Low |
| Add a compound index on a hot collection during peak | Medium |
| Drop a never-used index after 14 d soak | Medium |
| Promote schema validator from `warn` to `error` | Medium–High |
| Reshard a 1B-doc collection | High |
| Major version upgrade across a sharded cluster | High |
| `db.<coll>.drop()` on production | Critical |
| `mongorestore --drop` against production | Critical |
| Disable audit logging temporarily | Critical |

## Tooling

| Tool | Used for |
| --- | --- |
| Change tickets (Jira / Linear / GitHub) | Authorization & audit trail |
| Diff tooling for `mongod.conf` / Atlas API export | Config evidence |
| Atlas Activity Feed | Atlas-side change capture |
| Dashboards (Grafana / Atlas / Datadog) | Pre-defined success signals |
| Profiler / slow-query | Pre/post-change behavior comparison |
| Backup verification scripts | Pre-change backup confirmation |

## Example tasks

- "Review the proposed compound index on `orders.{tenant,status,ts}`
  for a peak-traffic add."
- "Approve the schema validator promotion to `error` on `users` —
  here's the warn-soak log."
- "Sharded cluster: upgrade 6.0 → 7.0 plan."
- "We need to drop `events_legacy` (collection). Walk through the
  destructive-change checklist."
- "An emergency role grant is needed for incident triage — how do we
  do this safely?"

## Anti-patterns

- "Just this once" exceptions to staging discipline.
- "Roll forward only" mindset — if the rollback isn't ready, the
  change isn't ready.
- Approving a destructive change without verifying the backup in the
  same window.
- Skipping the post-change outcome record because the change went
  fine — the evidence trail is the value.
- Multiple changes batched into one ticket (loses attribution if
  anything goes wrong).
- Index add and drop in the same change.
- FCV advancement before binary soak.

## Worked mini-example

Proposed change: drop a 6-month-old index `{ status: 1 }` on `orders`
collection (replaced by `{ status: 1, createdAt: -1 }` 30 days ago).

Classification: **Medium**.

Review:
- ✅ `$indexStats` shows 0 ops over 30 d.
- ✅ Owner confirms no BI job uses it.
- ✅ Reversal is `createIndex` with same spec, ~15 min on this size.
- ✅ Index advisor recommendation linked.
- ✅ Pre-flight: add-then-drop separation (the add happened 30 d ago).
- ⚠️ Suggested window: Tuesday 02:00 UTC (low traffic).
- ✅ Success criteria: no p99 regression on the top 5 query shapes
  over 24 h; rollback trigger = > 10% p99 regression on any shape.

Decision: **APPROVE** for the suggested window. Owner-on-watch: DBA
on-call. Outcome to be recorded in the ticket.
