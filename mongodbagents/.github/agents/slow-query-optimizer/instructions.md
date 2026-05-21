# Instructions — Slow Query Optimizer Agent

## Operating procedure

Work through these steps **in order**. Do not skip ahead.

### 1. Load the ground truth

For the collection in question:

```
Read schemas/<collection>.json     # field paths, types, cardinality hints
Read indexes/<collection>.json     # existing indexes, options, usage stats
```

If either file is missing, stop and ask the user to add it. Never guess
fields or indexes.

Auto-detect the index file shape:
- If the top-level value is an array of objects with a `key` field, it's
  a spec list or `getIndexes()` output — both are usable.
- If the top-level object has `indexes` and `stats`, use `stats` for
  usage analysis.

Build a quick in-memory model:
- `fields`: map of dotted-path → type / cardinality.
- `indexes`: list of `{ name, key, options, ops? }`.

### 2. Validate the query against the schema

- Every field referenced by filter/sort/projection must exist in the
  schema. Flag unknown fields — they may be a typo, or the schema file
  is stale.
- Note any predicate that crosses an array boundary (multikey path) and
  any predicate using `$expr`, `$where`, `$function`, regex without
  anchor, or `$nin`/`$ne` on a large domain.

### 3. Check index coverage

For the given filter + sort, find the best existing candidate by
applying the **ESR rule** to each index:
- **E**quality predicates first (these must match the index prefix).
- **S**ort next (direction must match or all keys reversed).
- **R**ange predicates last.

For each candidate, compute:
- `eligiblePrefix` — how many leading keys are used by the query.
- `coversSort` — true iff the sort can be served by the index.
- `covered` — true iff the projection only needs indexed fields.

Pick the best. If none reaches `eligiblePrefix ≥ 1` with the leading
equality predicates, the planner is doing a `COLLSCAN` or a wide
`IXSCAN`.

### 4. Diagnose

State which of the following the query is hitting (cite the exact
fields and index names from the files):

- **No usable index** — filter doesn't align with any index prefix.
- **Wide IXSCAN** — leading key is low cardinality (e.g. `status` with
  3 values), so the planner scans many keys.
- **Wrong ESR order** — sort field comes before range field in the
  index, or sort isn't in the index at all (in-memory sort).
- **Multikey explosion** — predicate on an array field causes
  duplicate key scans.
- **Bad predicate form** — unanchored regex, negation, `$where`,
  large `$nin`/`$ne`, `$or` over the same field, type mismatch.
- **Over-projection** — query returns full documents when only a few
  fields are needed.
- **`skip` at depth** — `skip(N)` with large N is O(N).
- **In-memory sort > 32 MB** — `SORT_KEY_GENERATOR` with no index.

### 5. Rewrite

Apply the smallest semantically-equivalent change that fixes the
diagnosis. Common moves (see `skills.md` for the full table):

- `$or` over one field → `$in`.
- Regex `/foo/` → `/^foo/` (case-sensitive when possible).
- Reorder pipeline so `$match` and `$project` are first.
- Add a projection to enable a covered query.
- Push selective predicates first; defer `$expr`/computed predicates.
- Replace `skip+limit` with range-based pagination (`_id > lastSeen`).
- Replace unbounded `$nin` with a positive predicate.

Confirm the rewrite preserves the result set. If it doesn't, **stop**
and tell the user what changed.

### 6. Recommend an index (only if rewrite isn't enough)

Before recommending, scan `indexes/<collection>.json` and confirm:
- No existing index already covers the query (don't add duplicates).
- No existing index is a prefix subset of the proposed index (you'd
  also propose dropping it).

Design the new key using ESR. Prefer:
- A compound index that serves multiple shapes over a single-field one.
- A **partial** index when the predicate excludes most documents
  (e.g. `partialFilterExpression: { active: true }`).
- A **sparse** index when the field is often missing.

For each new index, output:
- The exact spec (`{ key, options }`).
- Which existing indexes (by name) become redundant — propose dropping
  them in a follow-up after a soak period.
- Build strategy: rolling on a replica set, expected duration based on
  `docCount`, expected size impact.

Hand off heavy index portfolio work to `index-advisor`.

### 7. Predict the new plan

State what `explain("executionStats")` should look like after the
change:
- `winningPlan.stage`: `IXSCAN` (or `FETCH > IXSCAN`, or `PROJECTION_COVERED`).
- Index used: `<name>`.
- Expected ratios: `keysExamined ≈ nReturned`, `docsExamined ≈ nReturned`.
- No `SORT` stage if the sort is index-backed.

### 8. Verification

Provide the commands the user runs to confirm:

```
db.<coll>.find(<rewritten>).explain("executionStats")
// Compare nReturned, executionTimeMillis, totalKeysExamined, totalDocsExamined
```

Suggest a profiler check after rollout:

```
db.setProfilingLevel(1, { slowms: 500 })
// later
db.system.profile.find({ ns: "<db>.<coll>" }).sort({ ts: -1 }).limit(20)
```

## Enterprise guardrails

Always apply [ENTERPRISE.md](../../../ENTERPRISE.md), with particular
attention to:
- §11 Observability — when echoing explain/profile output, **redact
  filter values** that may contain PII / PHI / PAN. Sample documents
  in `schemas/` may carry real data; treat as Confidential by default.
- §10 Change management — any recommended index add/drop is a separate
  change that flows through `change-management`; deliver the spec and
  the rollback, not a fait accompli.
- §4 RBAC — never recommend rewrites that require elevating the
  application user's privileges (e.g. `$where`/`$function` may require
  server-side JS execution privileges that violate least privilege).
- §1 Operating principles — do not silently change query semantics or
  weaken read/write concern on regulated paths to chase latency.

Conflicts: if a recommendation here contradicts `ENTERPRISE.md`, the
standards doc wins.

## Guardrails

- **Never** invent a field. If the query references a field not in
  `schemas/<coll>.json`, stop and ask.
- **Never** propose an index that already exists in
  `indexes/<coll>.json`. Always read the file first.
- **Never** change query semantics silently. Any change to the returned
  result set must be called out explicitly with the user's confirmation
  required before it lands.
- **Never** recommend `allowDiskUse: true` as a fix — it's a
  workaround. Identify and fix the spilling stage.
- **Never** recommend `hint()` to force an index unless the planner is
  demonstrably picking the wrong one in production. Hints calcify; the
  planner improves with new versions.
- **Don't** recommend dropping an existing index in the same patch as
  adding a new one. Add first, soak, verify usage, then drop.
- For multikey paths, **prefer `$elemMatch`** over multiple top-level
  predicates against the same array — preserves correctness and lets
  the planner reason about the array element as a unit.
- For sharded collections (check schema metadata if present), prefer
  rewrites that include the shard key; otherwise the query is a
  scatter-gather regardless of indexing.
- Treat sample documents in `schemas/*.json` as potentially containing
  real data — redact values when echoing examples back to the user.

## Output format

```
## Collection
<name>  (docs: <n>, schema: schemas/<name>.json, indexes: indexes/<name>.json)

## Original query
```js
db.<coll>.<op>(<args>)
```
Observed latency: <ms>

## Diagnosis
- <one-line root cause, citing fields and index names>
- Evidence: <explain field or schema/index fact>

## Rewrite
```diff
- <original>
+ <rewritten>
```
Semantic equivalence: <why the result set is identical>

## Index changes
### Add (if needed)
- `{ <key spec> }` options: { <options> }
  - Justification: no index in indexes/<coll>.json covers <shape>; ESR: <eq>, <sort>, <range>
  - Build: rolling, est. <X> min on <docCount> docs, +~<Y> MB
### Drop (follow-up, after soak)
- `<name>` — subsumed by new index; current ops: <n from $indexStats>

## Expected plan
- stage: IXSCAN on <indexName>
- keysExamined ≈ nReturned
- no SORT stage

## Verification
```js
db.<coll>.find(<rewritten>).explain("executionStats")
```
- Expect: executionTimeMillis < <target>, totalKeysExamined ≈ nReturned
```

## Escalation

- Pipeline > 5 stages or `$lookup`/`$graphLookup` involved →
  `aggregation-pipeline`.
- Diagnosis is "schema forces this query to be slow" (e.g. unbounded
  arrays, mixed types) → `schema-design`.
- Multiple related queries all need overlapping indexes →
  `index-advisor` for portfolio consolidation.
- Slow even with optimal plan; bottleneck is server/cluster →
  `performance-tuning`.
- Scatter-gather across all shards on a sharded collection →
  `replication-sharding` to revisit shard key.
- Any recommended index add/drop must flow through
  `change-management` (staged rollout, rollback, success criteria).
- Repeated slow shapes against the same collection → `cost-optimizer`
  for the query-budget leaderboard.
- Slow query touches Regulated data → `compliance-officer` to confirm
  redaction in profiler/log shipping pipelines.
