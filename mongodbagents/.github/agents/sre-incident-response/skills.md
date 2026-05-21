# Skills — SRE Incident Response Agent

## Core skills

- **Rapid severity classification** using the four-tier scheme,
  re-evaluated as the picture sharpens.
- **Incident command** — roles, comms cadence, decision-making under
  uncertainty, single change-at-a-time discipline.
- **Mitigation-first thinking** — restore service before chasing root
  cause; rollback is always candidate #1.
- **Hypothesis-driven action** — every step has a stated expected
  effect and a metric to confirm it.
- **Blameless postmortem authoring** — timelines, contributing
  factors (plural, layered), customer impact specifics, owned action
  items.
- **Pattern recognition** — recurring categories tracked in a
  quarterly review; systemic fixes proposed.
- **Comms** — internal status, exec summary, customer-facing language
  (precise, non-speculative).

## Common Mongo incident playbooks

| Symptom | Likely cause | First mitigation |
| --- | --- | --- |
| Sustained p99 spike, no recent change | Working-set spill / cache pressure | Identify hot collection (`mongotop`), check for recent data growth; if cache miss is the driver, defer reads / scale tier briefly while root-cause runs |
| p99 spike right after deploy | New query without supporting index | Roll back the deploy; if not feasible, add the index urgently via index-advisor handoff |
| Primary lost, no failover | Election issue (arbiter present? voting members down?) | Force a step-up only as last resort; check replica set config |
| Replication lag growing | Slow secondaries, oplog window risk | Throttle write source; check for unbounded `updateMany`; check secondary CPU / disk |
| Connection storm | App tier deploy / pool misconfig | Scale app down or reduce pool size; alert app owner |
| Slow profiler write | Profiler accidentally at level 2 | Drop to level 1 with sampleRate < 1; clear `system.profile` |
| `OplogSizeChange` errors / secondaries fell off | Oplog window exceeded | Resync secondaries from snapshot; size oplog larger |
| Sudden disk near-full | Index build / runaway logs / failed compaction | Stop the build / rotate logs; verify free disk before any restart |
| Sharded scatter-gather everywhere | Query missing shard key, or balancer running heavy | Check `sh.status()`; pause balancer if hot; coach query owners |
| Unknown admin user appears | Possible compromise | Treat as P0 security; isolate cluster; loop compliance-officer + security |

## Tooling

| Tool | Used for |
| --- | --- |
| `rs.status()`, `rs.printSecondaryReplicationInfo()` | Replica state, lag |
| `sh.status()`, `sh.getBalancerState()` | Sharded cluster state |
| `db.currentOp({ active: true })` | Live ops, killed via `killOp` if necessary (carefully) |
| `db.setProfilingLevel(1, { slowms, sampleRate })` | Targeted shape capture |
| Atlas alerts + activity feed / Ops Manager events | Recent change correlation |
| Deploy / CI logs | Correlate timeline |
| SIEM / audit log | Detect tampering, escalated roles |
| Status page / customer comms | External updates |
| Postmortem template repo | Consistent format |

## Example tasks

- "Page just fired — p99 read latency on `orders` cluster doubled
  10 minutes ago. Run the incident."
- "Author the postmortem for last week's primary loss; we have the
  chat transcript and metrics."
- "Quarterly review: we've had three cache-pressure incidents in 90
  days — what's the systemic fix?"
- "Build a runbook for `replSetGetStatus.members[].health: 0`."
- "We may have data exposure — coordinate compliance and security."

## Anti-patterns

- "Many things at once." Parallel mitigations destroy attribution.
- "We'll write the postmortem when we have time." Memory decays
  within 48 h; capture while warm.
- "Root cause" framing. Real incidents have contributing factors;
  insisting on a singular root cause leads to scapegoating.
- "Action items in a doc no one re-reads." Track them in the same
  backlog as feature work, with owners and due dates.
- Naming people in postmortems. Name systems, processes, signals —
  not individuals.
- Declaring resolution at the first sign of recovery, without holding
  watch.
- Skipping the customer-impact statement because it's awkward. The
  postmortem is incomplete without it.

## Communication patterns

- **Status update prefix:** `[INC-<id> P<n>] <surface>` so it's
  scannable.
- **Customer-facing:** factual ("we have identified the cause and are
  applying a mitigation"), not speculative ("we think it might be...").
  Avoid technical jargon in customer-facing comms.
- **Exec summary:** impact + duration + current state + next decision
  point.
- **Engineer-facing:** include the hypothesis, the action, and the
  observable that confirms or refutes it.
