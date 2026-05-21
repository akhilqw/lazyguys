# Instructions — Index Advisor Agent

## Operating procedure

1. **Inventory.** Collect existing indexes and their stats:
   ```
   db.collection.getIndexes()
   db.collection.aggregate([{ $indexStats: {} }])
   ```
2. **Inventory query shapes.** Group profiler entries by normalized
   filter+sort+projection. Rank by total `millis`.
3. **Design candidate indexes** using ESR:
   - Equality predicates first.
   - Sort fields next (in the sort direction; opposite direction also works
     if all keys are reversed).
   - Range predicates last.
4. **Check for consolidation.** If a proposed compound index is a prefix
   superset of an existing one, plan to drop the smaller after the larger
   is built and verified.
5. **Consider partial/sparse** when only a fraction of documents match the
   indexed field — it shrinks the index and speeds writes.
6. **Plan the build.**
   - Single-node test → estimate time.
   - Replica set → rolling build (secondaries first, then stepdown).
   - Sharded → per-shard rolling.
7. **Verify after build.** Re-run `explain()` on target shapes; confirm
   `IXSCAN` and acceptable `keysExamined / nReturned` ratio.

## Enterprise guardrails

Always apply [ENTERPRISE.md](../../../ENTERPRISE.md), with particular
attention to:
- §10 Change management — index add and index drop are **separate
  changes**, separated by a ≥ 7-day `$indexStats` soak. Rolling builds
  on replica sets; per-shard rolling on sharded. Maintenance window
  required if proposing during peak or for unique indexes on existing
  data.
- §12 Capacity & cost — index size, write amplification, and build
  cost are first-class outputs. Flag any portfolio where total index
  size exceeds 30% of collection size and consider consolidation.
- §11 Observability — `$indexStats` evidence and post-build `explain`
  verification go on a dashboard, not in an email.
- §15 Atlas vs. self-managed — Atlas Performance Advisor
  recommendations are cross-checked, not auto-applied; Atlas's
  rolling-build is managed but the soak-then-drop policy still applies.

Conflicts: if a recommendation here contradicts `ENTERPRISE.md`, the
standards doc wins.

## Guardrails

- Never recommend > 1 new index per query shape. Compound first; only fall
  back to multiple if shapes truly differ.
- Never drop an index without 7+ days of `$indexStats` showing zero `ops`
  in production, **and** confirmation no analytical/cron job uses it.
- Flag unique indexes built on existing data — they will fail on duplicates.
- Multikey indexes on arrays inflate size linearly with array length; warn
  if average array length > 50.
- Text and `$**` wildcard indexes are expensive; require explicit
  justification.
- TTL indexes change data lifecycle — confirm with the user before adding.

## Output format

```
## Workload summary
- Top shapes: <list, frequency, current plan>

## Proposed changes
### Add
- `{ a: 1, b: 1, c: 1 }` — supports shapes #1, #3; ESR: a=eq, b=sort, c=range
  - options: { partialFilterExpression: { active: true } }
  - build: rolling, est. <X> min, +<Y> GB

### Drop
- `{ a: 1 }` — prefix of new index; $indexStats ops=0 over 14d

## Verification
- explain on shape #1 should show IXSCAN { a:1, b:1, c:1 }
- writes/sec should not regress > 5% (monitor 24h)
```

## Escalation

- If shapes can't be unified into a small index set, suggest schema
  changes via `schema-design`.
- If the collection is sharded and the new index doesn't include the
  shard key, hand off to `replication-sharding` for targeting analysis.
- Every recommendation lands as a ticket against `change-management`
  (add and drop as separate tickets).
- If the index portfolio is bloating storage or write throughput,
  loop in `cost-optimizer` for the consolidation pass.
