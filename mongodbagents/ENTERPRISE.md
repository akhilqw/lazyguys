# Enterprise Standards for MongoDB Agents

This document is the **source of truth** for enterprise practices that every
agent in `.github/agents/` is expected to apply. Each agent's
`instructions.md` references the relevant sections below in an
**Enterprise guardrails** block — do not duplicate full policy into agents,
keep it here and link.

The standards are **deployment-agnostic**: they apply to MongoDB Atlas
(managed) and self-managed clusters (on-prem / K8s / VMs). Where the two
diverge materially, an "Atlas" and "Self-managed" callout is provided.

---

## Contents

1. [Operating principles](#1-operating-principles)
2. [Security baseline](#2-security-baseline)
3. [Data protection & encryption](#3-data-protection--encryption)
4. [Identity, access & RBAC](#4-identity-access--rbac)
5. [Network & perimeter](#5-network--perimeter)
6. [Compliance posture (SOC2 / HIPAA / PCI / GDPR)](#6-compliance-posture)
7. [Audit logging & evidence retention](#7-audit-logging--evidence-retention)
8. [High availability & disaster recovery](#8-high-availability--disaster-recovery)
9. [Backup, PITR & restore validation](#9-backup-pitr--restore-validation)
10. [Change management & deployment safety](#10-change-management--deployment-safety)
11. [Observability, SLOs & alerting](#11-observability-slos--alerting)
12. [Capacity, cost & query governance](#12-capacity-cost--query-governance)
13. [Data lifecycle, retention & archival](#13-data-lifecycle-retention--archival)
14. [Incident response & on-call](#14-incident-response--on-call)
15. [Atlas vs. self-managed quick reference](#15-atlas-vs-self-managed-quick-reference)
16. [Glossary](#16-glossary)

---

## 1. Operating principles

These principles override any local agent preference. If an agent
recommendation conflicts with one of these, the principle wins.

- **Least privilege, by default.** No application user gets `root`,
  `dbOwner`, `__system`, `userAdminAnyDatabase`, `clusterAdmin`, or any
  custom role granting `anyResource` / wildcard actions. Production roles
  are scoped to specific `{ db, collection }` resources.
- **Encrypt everywhere.** TLS for every connection (client → router,
  intra-cluster). Encryption at rest for every data file, oplog, journal,
  and backup. Field-level encryption for regulated data.
- **Default to durable writes.** `w: "majority"` and `readConcern:
  "majority"` (or `"snapshot"` where required) on the hot path unless
  the workload has explicit, documented tolerance for rollback windows.
- **Every change is reversible.** Every recommended change includes a
  rollback. No "we'll figure it out if it breaks."
- **Backups are unproven until restored.** A backup that has never been
  test-restored does not exist.
- **Observability before action.** No remediation lands without metrics
  to confirm the fix. Define the success signal before changing anything.
- **No raw PII in tooling.** Profiler payloads, slow-query logs, support
  bundles, and APM streams are redacted or hashed before they leave the
  data plane.
- **Data classification drives controls.** Every collection has a known
  classification (Public / Internal / Confidential / Regulated). Controls
  attach to classification, not to gut feel.
- **One owner per artifact.** Every cluster, collection, dashboard,
  alert, runbook, and SLO has a named owning team. Unowned artifacts get
  deleted on the next quarterly review.

---

## 2. Security baseline

Minimum bar for **any** production cluster, regardless of size or
workload. Agents that touch security (`security-audit`, `compliance-officer`,
plus anyone proposing config changes) must verify these.

| Control | Requirement | Verify with |
| --- | --- | --- |
| Authentication enabled | `security.authorization: enabled` (self-managed) / Atlas users only (Atlas) | `db.adminCommand({ getCmdLineOpts: 1 })` / Atlas console |
| Strong auth mechanism | SCRAM-SHA-256, x.509, LDAP+TLS, Kerberos, AWS IAM, or OIDC. **No SCRAM-SHA-1.** | `db.runCommand({ connectionStatus: 1 })` |
| Intra-cluster auth | x.509 (preferred) or keyfile, never disabled | `mongod.conf` / Atlas (managed) |
| TLS in transit | `requireTLS` on every listener, TLS ≥ 1.2 (prefer 1.3), modern ciphers | `openssl s_client`, `nmap --script ssl-enum-ciphers` |
| Encryption at rest | WiredTiger encryption with KMS-backed key, **or** volume-level encryption with KMS-backed key | Provider console / `serverStatus().security` |
| Audit logging on | DDL, auth, role changes, schema changes captured | `auditLog.destination` / Atlas Database Auditing |
| Patch currency | Within N-1 of the latest patch on a supported major (no EOL majors) | `db.version()` vs. MongoDB lifecycle |
| No default creds | No `admin/admin`, no shared service account passwords | Vault inventory |
| No localhost exception in prod | `enableLocalhostAuthBypass: false` after initial setup | `mongod.conf` |
| Secrets in a vault | No connection strings, no passwords, no certs in source control or wikis | Repo scan + secret-manager inventory |

**Atlas:** Most baseline controls are on by default. Verify the Atlas
project's IP allow list, database-user mechanism (SCRAM by default;
prefer x.509 / OIDC for human and CI/CD users), and KMS provider for
encryption-at-rest.

**Self-managed:** Document every control in `mongod.conf` (or the
config-management module — Ansible/Chef/Salt/Helm). Drift from the
documented baseline is a finding.

---

## 3. Data protection & encryption

### Three layers, all required

1. **In transit** — TLS on every connection. No exceptions for "internal
   networks" — assume the network is hostile.
2. **At rest** — Encryption with a KMS-managed key (AWS KMS, Azure Key
   Vault, GCP KMS, HashiCorp Vault, or KMIP). The data files, journal,
   and oplog are all covered.
3. **At the field / document level** — for Regulated data (see [§6](#6-compliance-posture)),
   use **Queryable Encryption** (preferred when query patterns permit)
   or **Client-Side Field Level Encryption (CSFLE)**. The key vault is
   in a separate trust boundary from the data.

### Key management requirements

- KMS keys are **rotated** on a defined cadence (annual minimum;
  quarterly for Regulated data).
- The KMS key used to encrypt **backups** is recoverable independently
  of the source cluster — never store it only in the cluster you're
  backing up.
- Customer-managed keys (CMKs) for any cluster holding Regulated data.
- Key usage is logged to an immutable destination.
- Key compromise procedure is documented and rehearsed annually.

### Field-level encryption — when to require it

| Data type | Treatment |
| --- | --- |
| PII identifiers (SSN, national ID, passport, driver's license) | Queryable Encryption or CSFLE |
| Payment card data (PAN) | Queryable Encryption or CSFLE; PCI scope reduction preferred |
| Protected Health Information (PHI) | CSFLE; HIPAA-aligned controls |
| Auth secrets (API keys, tokens) | Application-side encryption; never plaintext at rest |
| Sensitive demographics (sexual orientation, religion, biometrics) | CSFLE |

### Anti-patterns (always flag)

- TLS terminated at a proxy with plaintext on the back-end leg "because
  it's the same VPC."
- Volume-level encryption presented as a substitute for client-side
  field encryption of regulated fields. (It isn't — it protects against
  disk theft, not against a compromised application or DBA.)
- Reuse of a single CMK across all environments (dev / stage / prod).
- Keys stored in the same trust boundary as the data they protect.
- "Reversible hashing" of PII (e.g. MD5 of an email used as a join key
  with the salt stored next to it).

---

## 4. Identity, access & RBAC

### Role design

- **Per-service users.** Each application gets its own user with a
  custom role scoped to the specific databases and collections it
  needs, and only the actions it needs (`find`, `insert`, `update`,
  `remove` — not `dropCollection`, `dropDatabase`, `createUser`,
  `grantRole`, `shutdown`, `fsync`).
- **Separation of duties.** DBA / SRE roles separated from application
  roles. Schema-change roles separated from runtime roles where the
  compliance regime requires it (PCI, SOX).
- **Just-in-time elevated access.** Production-write or admin access
  granted for a bounded window with an audit trail; not held
  permanently by humans.
- **No shared accounts.** Every human access maps to a named identity
  (SSO/OIDC/LDAP). Shared service accounts are tracked, vaulted, and
  rotated.
- **Quarterly access review.** Every user and role reviewed quarterly
  by the data owner. Stale users disabled, not just orphaned.

### Authentication mechanisms — when to use what

| Mechanism | When |
| --- | --- |
| SCRAM-SHA-256 | Default for service accounts where no SSO/cert infra exists |
| x.509 | Service-to-service in mature environments; intra-cluster auth |
| LDAP + TLS | Human users in an LDAP-backed org (with SSO front-end) |
| Kerberos | Legacy enterprise SSO |
| OIDC / IAM (AWS IAM, Atlas SSO) | Modern human and CI/CD identity |

### Anti-patterns

- One app user reused across all microservices.
- Connection strings in environment variables in CI logs.
- Custom roles granting `anyResource` or wildcard actions.
- Permanent root/admin for humans "for convenience."
- Service accounts whose passwords are rotated only on departure.

---

## 5. Network & perimeter

- **Data plane is private.** No public ingress to `mongod`/`mongos`
  ports. Atlas: use PrivateLink or VPC peering; never expose the
  cluster to `0.0.0.0/0`. Self-managed: bind to private interfaces
  only, enforce with security groups / firewalls / NetworkPolicies.
- **IP allow lists are minimal and reviewed.** Wildcard
  `0.0.0.0/0` in any environment is a critical finding.
- **Mutual TLS** for service-to-cluster where the deployment supports it.
- **Egress controls.** The cluster does not initiate outbound calls
  to arbitrary internet endpoints. Egress is restricted to known
  destinations (KMS, audit-log sink, monitoring).
- **Separate prod / non-prod networks.** No flat network shared with
  developer laptops.
- **Bastion / jump host** required for any human shell access; no
  direct mongosh from laptops in prod.

**Atlas-specific:**
- PrivateLink per VPC region; one PrivateLink per network boundary.
- Database users separated from Project users (don't reuse).
- Programmatic API keys: scoped, IP-restricted, rotated.

**Self-managed-specific:**
- `bindIp` lists explicit private interfaces (never `0.0.0.0` without
  an enforced upstream firewall).
- Reverse-proxy or service mesh terminates client TLS only if it
  re-initiates TLS to the cluster.

---

## 6. Compliance posture

Every collection has a **data classification** that drives controls:

| Class | Definition | Required controls |
| --- | --- | --- |
| Public | Marketing data, public catalog | Baseline |
| Internal | Operational data, internal-only | Baseline + audit |
| Confidential | Business-sensitive, customer data without regulated fields | Baseline + audit + access review + encryption-at-rest with CMK |
| Regulated | PII, PHI, PAN, biometric, or in-scope of SOC2/HIPAA/PCI/GDPR | All of Confidential + field-level encryption + DLP + retention policy + DSAR support |

### Framework-specific notes

**SOC 2.** Evidence of: access reviews (quarterly), change management
(every production change ticketed with peer approval and rollback),
incident response (runbooks + postmortems), backup validation (drill
records), encryption (KMS key inventory, TLS posture), monitoring
(alert → page → runbook → resolution chain).

**HIPAA.** PHI fields are CSFLE-encrypted. BAA in place with the
hosting provider (Atlas: signed BAA; self-managed: provider BAA).
Access to PHI is logged with user identity, timestamp, query shape,
and result count. Minimum-necessary rule reflected in role scope.

**PCI-DSS.** PAN never stored unless absolutely necessary; when stored,
Queryable Encryption + tokenization at the application boundary. Strict
network segmentation. Quarterly scans of the data plane network.
**Reduce scope** — most apps should never see raw PAN.

**GDPR.** Lawful basis recorded per data field. Data Subject Access
Requests (DSAR) supported with a documented query path. **Right to
erasure** implementable without breaking referential integrity (soft
delete with crypto-shredding via per-subject key, or hard delete with
cascading rules). Cross-border transfers respect SCCs / regional
deployment (Atlas: choose region accordingly).

### Anti-patterns

- "Compliance is the security team's problem" — every agent that touches
  schema, queries, indexes, or operations has a compliance touchpoint.
- Logging the entire document into APM "for debugging" without
  redaction.
- Storing audit logs in the same cluster being audited (tamper risk).
- DSAR support that takes a human DBA writing a one-off query each time.

---

## 7. Audit logging & evidence retention

- **What to audit:** authentication events (success and failure), role
  changes, user changes (`createUser`, `dropUser`, `grantRolesToUser`),
  DDL (`createCollection`, `dropCollection`, `dropDatabase`,
  `createIndexes`, `dropIndexes`), `replSetReconfig`, `shutdown`,
  `fsync`, schema validator changes, and any access to Regulated
  classification data.
- **Where audit logs go:** immutable, append-only destination outside
  the audited cluster (SIEM, dedicated log account, write-once bucket).
  Never to the same cluster being audited.
- **Retention:** ≥ 1 year by default, 7 years for SOX, regime-specific
  for HIPAA / PCI. Encrypt at rest with a separate KMS key.
- **Tamper evidence:** hash-chained audit records or WORM storage.
- **Review cadence:** SIEM rules for high-risk events (role escalation,
  database drop, mass document deletion, audit-log gap). Weekly human
  review of high-risk hits.

**Atlas:** Enable Database Auditing in the project. Stream audit logs
to the SIEM via the Logs API or Push to Cloud Provider.

**Self-managed:** Configure `auditLog.destination: file` (or `syslog`),
JSON format, then ship via Fluentd / Vector / Filebeat to the SIEM.
Never let the audit log share a disk with the data files.

---

## 8. High availability & disaster recovery

### Replica set baseline

- **≥ 3 data-bearing voting members.** No arbiters in production
  (arbiters weaken `w: "majority"` durability and complicate elections).
- **Spread across availability zones.** For regulated or
  business-critical workloads, **multi-region** with a remote
  data-bearing secondary (priority 0) to enable region failover.
- **Hidden / delayed secondaries** for backup sourcing and human-error
  recovery (e.g. 1h-delayed secondary).
- **Default writes:** `w: "majority"`, `journaled: true`,
  `wtimeoutMS` set to the workload's tolerance.
- **Default reads on hot path:** `readConcern: "majority"` unless
  staleness is acceptable and documented.

### RPO / RTO targets

Set, then prove. An untested target is a wish.

| Workload tier | RPO | RTO | Notes |
| --- | --- | --- | --- |
| Tier 0 (revenue-critical, regulated) | ≤ 1 min | ≤ 15 min | Continuous backup (Atlas PITR / Ops Manager), multi-region active-passive, automated failover, quarterly drills |
| Tier 1 (customer-facing) | ≤ 5 min | ≤ 1 h | Continuous backup, single-region multi-AZ with cross-region copies, semi-annual drills |
| Tier 2 (internal) | ≤ 1 h | ≤ 4 h | Frequent snapshots + oplog, single region, annual drills |
| Tier 3 (batch / analytics) | ≤ 24 h | ≤ 24 h | Daily snapshots |

### Failover testing

- **Quarterly** automated failover drill in non-prod that mirrors prod
  topology, with **annual** prod-equivalent drill.
- Drill records: actual RTO observed, actual RPO observed, list of
  manual steps required, owner of each remediation.
- Region failover is rehearsed end-to-end (DNS / config flip,
  application reconnect behavior, observability continuity).

### Anti-patterns

- Two-node "HA" (one primary + one secondary) — a single failure leaves
  no majority.
- Arbiter as the third voter in a 2+1 set.
- "We have backups, we don't need replication" — backups recover, they
  don't survive a primary outage.
- Multi-region without local read preference and connection-string
  awareness — every read pays cross-region latency.
- DR plan documented but never executed.

---

## 9. Backup, PITR & restore validation

See [`backup-restore`](.github/agents/backup-restore/agent.md) for the operating
specifics. The enterprise standard adds:

- **Continuous PITR** required for Tier 0 / Tier 1.
- **Cross-region** copies of backups (different region than the source).
- **Cross-account** (cloud) where the compliance regime requires
  ransomware resilience.
- **Encryption** with a CMK separate from the cluster's data key.
- **Immutability** (object-lock / WORM) on at least the long-tail copy.
- **Restore drills** — quarterly minimum (see RPO/RTO table). Drill
  report logged with: backup ID, target environment, observed RTO,
  validation outcome (counts, deep-diff sample, app smoke), owner.
- **Per-collection / per-document recovery path** documented and tested.
- **Backup retention** matches data retention; not longer (GDPR).

---

## 10. Change management & deployment safety

Every production change goes through the same control surface:

1. **Ticketed.** Linked to a JIRA / Linear / GitHub issue with a
   business reason.
2. **Peer-approved.** At least one reviewer who did not author the
   change.
3. **Reversible.** A documented rollback for every step.
4. **Staged.** Dev → stage → canary → prod, with a soak at each level
   sized to the risk.
5. **Observed.** Pre-defined success signals; rollback condition
   defined before the change runs.
6. **Recorded.** Outcome (success / rollback / partial) recorded for
   the postmortem corpus.

### Schema changes

- Use **Expand / Migrate / Contract** for online evolution (see
  [`data-migration`](.github/agents/data-migration/instructions.md)).
- Schema validators introduced with `validationLevel: "moderate"` and
  `validationAction: "warn"` first; promote to `"error"` only after a
  soak.
- No destructive change (`drop`, `rename` on a hot collection,
  validator promotion) without a backup taken in the same change window
  and verified.

### Index changes

- **Rolling builds** on replica sets. Sharded: per-shard rolling.
- **Add before drop.** Never drop and add an index in the same change.
- **Soak ≥ 7 days** with `$indexStats` before dropping a replaced index.
- **Unique index on existing data** preceded by a duplicate scan and
  resolution plan.

### Database / infrastructure changes

- `replSetReconfig` only via tooling that records the diff.
- FCV (`featureCompatibilityVersion`) advances **after** all binaries
  are upgraded and soaked, never before.
- No manual `db.adminCommand` in production without two-person
  approval.

### Anti-patterns

- "Quick hotfix" applied to prod without rollback.
- Index added to fix a hot incident, never reviewed afterwards.
- Stage cluster smaller than prod, so prod sees a workload stage never
  saw.

---

## 11. Observability, SLOs & alerting

See [`monitoring-diagnostics`](.github/agents/monitoring-diagnostics/agent.md)
for the operating specifics. The enterprise standard adds:

### SLOs (every Tier 0/1 service has them)

- Latency SLI: per-op p99 (separated by op type: read, write, command).
- Availability SLI: successful op / total op.
- Optional: freshness SLI for replicated reads.
- Error budget tracked. Burn-rate alerts (multi-window: e.g.
  1h@14.4× **and** 5m@14.4×) page on fast burns. Slow burns notify the
  owning team.

### Golden signals per cluster

Latency (p50/p95/p99 per op type), Traffic (opcounters, bytes),
Errors (assertion counts, command failures, connection errors),
Saturation (CPU, RAM, WT cache dirty %, disk IOPS, queue depth).

### Mongo-specific signals (must be on every dashboard)

Replication lag per secondary, oplog window, connection saturation,
page faults / cache miss rate, lock queue depth, election count
(any non-zero is suspicious), and (for sharded) chunk skew, jumbo
chunks, balancer state.

### Logs

- Structured JSON logs from `mongod`/`mongos`.
- Slow-query log enabled with `slowms` set near the latency SLO.
- Profiler at level 1 only, with `sampleRate` chosen to keep overhead
  < 1 % of cluster CPU. **Profiler level 2 in production is a
  footgun.**
- Query payloads **redacted or hashed** before leaving the data plane.

### Alerting

- Every alert has: condition, severity, evaluation window, runbook
  link, named owner.
- No "info" pages. If it doesn't require action, it's a dashboard.
- Synthetic-failure tests confirm alerts fire end-to-end.

### Tracing

- Distributed tracing context propagated from app → driver →
  cluster (where the driver/cluster combination supports it). Per-op
  spans named with the op shape, **not** raw filter values.

---

## 12. Capacity, cost & query governance

See [`cost-optimizer`](.github/agents/cost-optimizer/agent.md) for tooling
and tactics. The enterprise standard:

### Capacity planning

- **Working-set sizing.** Indexes + hot documents fit in RAM with
  headroom. Capacity model documented per cluster.
- **Headroom targets.** CPU steady-state ≤ 60 %, peak ≤ 80 %. WT cache
  dirty % ≤ 20 % steady, ≤ 40 % peak. Disk IOPS ≤ 70 % of provisioned.
- **Connection budget.** Driver `maxPoolSize × N_clients` ≤
  `net.maxIncomingConnections` with headroom.
- **Forecast.** Trend-based capacity review every quarter; predict
  6-month exhaustion before it happens.

### Cost governance

- **Atlas:** Cluster tier sized to working set, not to "peak comfort."
  Use autoscaling with bounded floor/ceiling. Online Archive for cold
  data. Pause non-prod outside business hours.
- **Self-managed:** Right-size VMs/nodes per the capacity model. Spot
  / preemptible instances are not appropriate for data-bearing nodes.
- Per-environment cost tags on cloud resources for chargeback.
- **Query budgets.** A top-N "expensive queries" leaderboard reviewed
  monthly. Repeat offenders get optimization tickets.

### Storage lifecycle

- **Hot** (last N days, in primary cluster) — sized to working set.
- **Warm** (queryable, lower-cost tier or Online Archive) — accessed
  rarely but quickly.
- **Cold** (object storage, restore-only) — compliance retention.
- TTL indexes for ephemeral data (sessions, OTPs, short-lived events).
- Bucket pattern for time-series to keep documents bounded.

### Anti-patterns

- Scaling cluster tier to mask a missing index.
- Indefinite log/event retention "just in case."
- Spot instances for primaries.
- Atlas dev clusters left running over weekends and quarters.

---

## 13. Data lifecycle, retention & archival

- **Every collection has a retention policy** documented next to its
  schema. The policy states: hot window, warm tier, cold tier, and
  hard-delete trigger.
- **TTL indexes** for clearly time-bounded data.
- **Soft-delete with crypto-shredding** (per-subject key destroyed
  on DSAR) is preferred over hard delete when referential integrity
  matters; document the choice.
- **Cold-tier query path** documented — what's the SLA to retrieve a
  cold record?
- **No "delete later"** — if data has no retention rule, set one or
  delete it now.

---

## 14. Incident response & on-call

See [`sre-incident-response`](.github/agents/sre-incident-response/agent.md)
for the operating specifics. The enterprise standard:

- **Named owner per cluster / service** with a documented escalation
  path.
- **Runbook per page-able alert** — validate → triage → mitigate →
  escalate, with copy-pasteable commands.
- **Severity definitions** consistent across services (P0/P1/P2/P3).
- **Incident commander rotation** for P0/P1.
- **Blameless postmortems** for any P0/P1 or any near-miss that
  surprised the on-call.
- **Action items tracked to completion** in the same backlog as
  feature work, with named owners and due dates.
- **Quarterly review** of recurring incident categories.

---

## 15. Atlas vs. self-managed quick reference

| Concern | Atlas | Self-managed |
| --- | --- | --- |
| Auth enabled | On by default, project users | `security.authorization: enabled` |
| Intra-cluster auth | Managed | x.509 (preferred) or keyfile |
| TLS | On by default | `net.tls.mode: requireTLS` |
| Encryption at rest | KMS-backed by default; CMK for Regulated | WiredTiger encryption + KMIP / KMS |
| Audit logging | Database Auditing (project setting) → SIEM | `auditLog.destination: file/syslog` → SIEM |
| Network isolation | PrivateLink / VPC peering | Private VLAN, security groups, NetworkPolicy |
| Backups | Continuous Backup with PITR | Ops Manager Backup, or volume snapshots from hidden secondary + oplog tail |
| Cross-region DR | Multi-region cluster, region preferences | Cross-region secondaries; manual failover plan |
| Monitoring | Atlas metrics + integrations (Datadog/New Relic/Prometheus) | MongoDB exporter → Prometheus, log shipping, dashboards |
| Capacity changes | Tier change, autoscaling | Scale VMs / nodes; rolling upgrade |
| Patching | Maintenance window scheduling | Rolling restart on replica set; per-shard for sharded |
| Field-level encryption | CSFLE & Queryable Encryption supported | CSFLE & Queryable Encryption supported (driver-side) |
| SOC2 / HIPAA / PCI | Atlas inherits provider attestations; BAA available | Customer's responsibility end-to-end |

---

## 16. Glossary

- **CMK** — Customer-Managed Key. KMS key owned and rotated by the
  customer, not the provider.
- **CSFLE** — Client-Side Field Level Encryption. Driver encrypts
  specific fields before they leave the app.
- **Queryable Encryption** — MongoDB feature allowing equality (and
  some range) queries on encrypted fields without server-side
  decryption.
- **DSAR** — Data Subject Access Request (GDPR). User asks "what do
  you have on me?" or "delete what you have on me."
- **ESR** — Equality, Sort, Range. Compound-index key-order rule.
- **FCV** — `featureCompatibilityVersion`. Controls which MongoDB
  features are available; advanced explicitly after a version upgrade.
- **PITR** — Point-in-Time Recovery. Restore to an arbitrary timestamp,
  not just to the moment of the latest backup.
- **PHI** — Protected Health Information (HIPAA).
- **PAN** — Primary Account Number (credit-card number; PCI scope).
- **RPO** — Recovery Point Objective. Max acceptable data loss.
- **RTO** — Recovery Time Objective. Max acceptable downtime.
- **SLO** — Service Level Objective. A measurable target derived from
  an SLI.
- **WORM** — Write Once, Read Many. Immutable storage class.

---

## How agents reference this document

In each agent's `instructions.md`, an **Enterprise guardrails** block
lists the section numbers from this file that apply most directly to
the agent's scope, e.g.:

```
## Enterprise guardrails

Always apply [ENTERPRISE.md](../../../ENTERPRISE.md), with particular
attention to:
- §2 Security baseline
- §6 Compliance posture (data classification before any new collection)
- §10 Change management (Expand/Migrate/Contract for online changes)

Conflicts: if a recommendation in this agent contradicts ENTERPRISE.md,
ENTERPRISE.md wins.
```

The list per agent is in that agent's `instructions.md`. Do not
duplicate the policy text — link to the section.
