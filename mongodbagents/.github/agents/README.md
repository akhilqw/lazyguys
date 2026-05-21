# MongoDB Agents

This directory contains agent definitions for specialized MongoDB tasks. Each
agent lives in its own subfolder with three files:

- `agent.md` — identity, scope, when to invoke
- `instructions.md` — operating procedures, guardrails, output format
- `skills.md` — concrete capabilities, tools, and example tasks

## Enterprise standards (read first)

All agents operate against the cross-cutting policy in
[`ENTERPRISE.md`](../../ENTERPRISE.md) — security baseline, data
classification, HA/DR targets, change management, observability/SLOs,
cost governance, incident response. Every agent's `instructions.md`
links the sections most relevant to its scope under
**Enterprise guardrails**. When an agent's local recommendation
conflicts with `ENTERPRISE.md`, the standards doc wins.

The standards are **deployment-agnostic**: they apply to MongoDB Atlas
and self-managed clusters, with explicit callouts where the two
diverge.

## Available agents

### Database engineering

| Agent | Purpose |
| --- | --- |
| [`slow-query-optimizer`](slow-query-optimizer/agent.md) | Repo-aware fixer for slow queries — reads `schemas/` and `indexes/` |
| [`performance-tuning`](performance-tuning/agent.md) | Diagnose slow operations, CPU/IO pressure, working set issues |
| [`query-optimization`](query-optimization/agent.md) | Rewrite slow `find`/`aggregate` queries and tune predicates |
| [`index-advisor`](index-advisor/agent.md) | Recommend, consolidate, and prune indexes |
| [`schema-design`](schema-design/agent.md) | Embed vs. reference, polymorphism, bucketing patterns |
| [`aggregation-pipeline`](aggregation-pipeline/agent.md) | Build and optimize aggregation pipelines |
| [`data-migration`](data-migration/agent.md) | Plan online schema/data migrations and backfills |
| [`security-audit`](security-audit/agent.md) | Review auth, roles, network exposure, encryption |
| [`backup-restore`](backup-restore/agent.md) | Backup strategy, PITR, restore validation |
| [`replication-sharding`](replication-sharding/agent.md) | Replica sets, shard keys, chunk balancing |
| [`monitoring-diagnostics`](monitoring-diagnostics/agent.md) | Metrics, logs, profiler, alerting playbooks |

### Enterprise governance

| Agent | Purpose |
| --- | --- |
| [`compliance-officer`](compliance-officer/agent.md) | Data classification, SOC2/HIPAA/PCI/GDPR mapping, DSAR & retention, audit-log review |
| [`cost-optimizer`](cost-optimizer/agent.md) | Working-set sizing, Atlas tier selection, autoscaling, archival, query-budget enforcement |
| [`sre-incident-response`](sre-incident-response/agent.md) | Incident command, severity triage, RCA, blameless postmortems, action-item tracking |
| [`change-management`](change-management/agent.md) | Production change review — staged rollouts, rollback gates, schema/index change safety |

## Repo conventions used by some agents

The `slow-query-optimizer` agent (and optionally `index-advisor`) reads
collection metadata from:

```
schemas/<collection>.json     # $jsonSchema validator, sample docs, or a field map
indexes/<collection>.json     # getIndexes() output, a spec list, or { indexes, stats }
```

See `slow-query-optimizer/agent.md` for accepted file shapes. These
folders are not committed yet — add them as your collections are
catalogued.

## Invocation

Reference an agent by its folder name when delegating, e.g.
`@.github/agents/slow-query-optimizer`. Each `instructions.md` defines
the expected input format and output contract for that agent.
