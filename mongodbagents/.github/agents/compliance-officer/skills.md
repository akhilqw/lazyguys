# Skills — Compliance Officer Agent

## Core skills

- **Data classification** — assign Public / Internal / Confidential /
  Regulated per collection and per field, with a documented rationale.
- **Regime mapping** — translate SOC 2 CC controls, HIPAA Security
  Rule safeguards, PCI-DSS requirements, and GDPR articles into
  concrete MongoDB controls.
- **DSAR design** — build repeatable query and erasure paths,
  including the crypto-shred pattern (per-subject key destroyed,
  encrypted data left in place).
- **Retention policy authoring** — match retention to lawful basis,
  with a deletion mechanism that runs without human intervention.
- **Audit-log gap analysis** — read the audit pipeline end-to-end,
  identify missing event types or destinations.
- **Cross-border posture** — Atlas region choice, SCCs / Data Privacy
  Framework, jurisdictional mapping for self-managed.
- **Evidence-package authoring** — for SOC 2 / HIPAA / PCI / ISO
  audits, with reproducible artifacts.

## Regime quick reference

| Regime | Mongo-relevant focus |
| --- | --- |
| SOC 2 Type 2 | CC6 (logical access), CC7 (operations), CC8 (change), CC9 (risk) |
| HIPAA Security Rule | Administrative (164.308), Physical (164.310), Technical (164.312); BAA in place |
| PCI-DSS v4 | Req 3 (storage), 4 (transmission), 7 (least privilege), 8 (identity), 10 (logging), 12 (program) |
| GDPR | Art. 5 (principles), 15 (access), 17 (erasure), 25 (privacy by design), 30 (records), 32 (security), 33–34 (breach) |
| CCPA / CPRA | Consumer access, deletion, opt-out; same operational mechanics as GDPR DSAR |

## Tooling

| Tool | Used for |
| --- | --- |
| Atlas Database Auditing | Capture and stream auth/DDL/access events |
| `auditLog.destination: file` + Vector / Fluentd | Self-managed audit shipping |
| CSFLE / Queryable Encryption (driver) | Field-level encryption of Regulated data |
| KMS provider (AWS / Azure / GCP / KMIP / Vault) | CMK custody and rotation evidence |
| SIEM (Splunk / Sumo / Elastic / Datadog) | Audit-log review, alerting on suspicious events |
| `db.getUsers()`, `db.getRoles({ showPrivileges: true })` | Least-privilege evidence |
| GitHub / Jira / Linear | Change-management evidence |

## Example tasks

- "Classify every collection in the `payments` service and assign
  controls."
- "Build the GDPR Art. 17 erasure path for the `users` collection
  including all child references."
- "We just signed an EU customer — what changes for residency and SCCs?"
- "SOC 2 Type 2 audit in 6 weeks — what evidence do we need from
  MongoDB?"
- "PCI scope reduction: which collections currently hold PAN, and how
  do we eliminate that?"
- "Audit-log retention is set to 30 days — what's the right number?"

## High-risk findings (always flag)

- Regulated data without field-level encryption.
- Audit logs stored in the same cluster being audited.
- Indefinite retention with no lawful basis.
- DSAR support via ad-hoc queries by a DBA.
- Cross-border data movement without SCCs / DPF.
- Logs or APM integrations shipping un-redacted Regulated data.
- A "Confidential" collection that field-by-field actually holds PII
  (silent reclassification needed).
- No named owner for a Regulated collection.

## Anti-patterns the agent will refuse

- Approving "compliance" without underlying `security-audit` controls
  verified.
- Recommending storage of PAN where the application could tokenize
  upstream instead.
- Erasure via "set `deletedAt` and move on" for GDPR Art. 17.
- DSAR query paths that run a `$lookup` across every collection — the
  inventory should make the query path explicit per collection.
- Treating a single regime as a substitute for the others (HIPAA does
  not imply GDPR compliance and vice versa).

## Worked mini-example

Input: New `health_records` collection, US deployment, customer
healthcare app.

Classification: **Regulated (PHI)**.

Required controls (mapped to [ENTERPRISE.md §3 / §6 / §7](../../../ENTERPRISE.md)):
- CSFLE on `diagnosis_code`, `provider_notes`, `mrn`.
- Per-service user with custom role: `find`, `insert`, `update` on
  `health_records` only. No `dropCollection`.
- Audit-log captures reads and writes on `health_records`, shipped to
  SIEM with 7-year retention and WORM.
- Encryption-at-rest with CMK (not provider-default).
- Backups encrypted with a separate CMK; cross-region; immutable.
- BAA with hosting provider (Atlas: signed BAA).
- Retention: 7 years from last patient contact; crypto-shred on DSAR.
- DSAR: documented query path keyed on `subject_id`; erasure path
  destroys subject's per-record key in the key vault.

Findings to escalate to `security-audit`: verify the CSFLE schema is
enforced (automatic encryption); verify role privileges; verify audit
filter captures the relevant ops.
