# MongoDB Slow-Query Strike Team

A 5-agent **MongoDB specialist team** that turns a slow query into a fast one through structured debate. You hand the team a query that's hurting you; the **lead** dispatches four specialists in parallel, runs iterative cross-critique rounds until the team converges, then hands you back **one recommended query** with the reasoning, the alternatives considered, and how to verify the fix in Compass.

This folder is purpose-built for **slow-query triage**. For general Compass query authoring, see `../mongodbagents/compass-query-builder.md`.

## The Team

| File | Role | Lane | Use Standalone When... |
|------|------|------|------------------------|
| [lead.md](lead.md) | **Lead** — Principal Engineer / Team Conductor | Asks for the slow query, runs the debate, drives consensus, writes the final recommendation | You want the full team flow. Start here. |
| [indexer.md](indexer.md) | **Indexer** — Index Design Specialist | Compound key order (ESR), partial / sparse / wildcard, index intersection, hint behavior | "Why isn't my index being used?" / "What index do I need?" |
| [schema-modeler.md](schema-modeler.md) | **Schema Modeler** — Data Model Specialist | Embed vs reference, document shape, bucketing, denormalization, time-series collections | "My document is too big" / "Should I split this collection?" |
| [pipeline-architect.md](pipeline-architect.md) | **Pipeline Architect** — Aggregation & Query Specialist | Stage order, `$match` / `$project` push-down, `$lookup` patterns, `$facet`, window functions | "My aggregation is slow" / "Is this pipeline structured right?" |
| [performance-analyst.md](performance-analyst.md) | **Performance Analyst** — Explain & Profiler Specialist | `explain('executionStats')`, profiler output, COLLSCAN diagnosis, connection pool, sharding, working-set sizing | "Read the explain plan and tell me what's wrong" |

Each agent is **self-contained** — the prompt carries everything it needs, and any specialist can be invoked alone with just a slow query.

## How the Team Works (the iterative-debate flow)

The `lead` runs the following loop. It is built into `lead.md`:

```
Round 0 — Intake
  lead asks for: the slow query, a sample document, the explain plan
                 (or as much as the user can give), collection size,
                 indexes that currently exist, what "slow" means
                 (p50? p99? absolute ms?), the MongoDB version.

Round 1 — Parallel diagnosis (4 specialists at once)
  ┌─ indexer            → proposes index changes
  ├─ schema-modeler     → proposes schema changes (if any)
  ├─ pipeline-architect → proposes query / pipeline rewrites
  └─ performance-analyst → reads the explain plan, flags symptoms,
                            says which level of the stack is at fault

Round 2 — Cross-critique
  lead identifies conflicts ("indexer says add ESR index; schema-modeler
  says no — the schema is wrong and the new index just freezes the bad
  model"), dispatches specialists again with the conflicting proposals,
  each defends or yields. Each must answer: "given this constraint from
  another specialist, does your proposal still hold?"

Round 3+ — Converge
  lead summarizes points of agreement, narrows the disagreement, asks
  the relevant specialists for a final position. Hard cap: 3 critique
  rounds. If no consensus, lead makes the call and documents why.

Final — Single recommendation
  lead produces ONE recommended query + ONE recommended index plan (or
  schema change), the reasoning rooted in the debate, and 1–2
  alternatives that were seriously considered but lost the vote, with
  the trade-off that decided it.
```

## How to Invoke

### Full team (recommended)
```
/lead I have a slow query: [paste query + explain + sample doc]
```
Or just `/lead help — query is slow` and the lead will ask for what it needs.

### A single specialist (faster, narrower)
```
/indexer this find() is doing a COLLSCAN — what compound index do I need?
/schema-modeler my user document is 14MB; how do I split it?
/pipeline-architect this aggregation runs for 40 seconds — what's wrong?
/performance-analyst read this explain output and tell me what's hot
```

If your harness supports slash-command registration, copy these files into your `.claude/commands/` (or equivalent) directory.

## Required Inputs (the lead will ask if missing)

The team needs at minimum:

1. **The slow query** — exact text, including filter / sort / projection / pipeline / update.
2. **A sample document** from the collection (1–3 docs is fine).
3. **The current indexes** (`db.coll.getIndexes()` output).
4. **The explain plan** — `db.coll.find(...).explain('executionStats')` or `db.coll.aggregate([...], {explain: true})`.
5. **Collection size** — approximate document count, average doc size.
6. **What "slow" means** — current latency (p50 / p95 / p99) and the target.
7. **MongoDB version** + deployment shape (replica set? sharded? Atlas tier?).

If the user can't supply some of these, the lead proceeds with explicit assumptions and asks the user to confirm them later.

## Output (what you get back from the lead)

A single structured report:

- **Recommended query** — the rewritten query, ready to paste into Compass (filter / pipeline JSON) and into mongosh.
- **Recommended index** — the exact `createIndex({...})` call, with ESR order explained.
- **Why this won** — the trade-off that decided the debate, quoted from the relevant specialist.
- **Alternatives considered** — 1–2 other proposals the team weighed, why they lost.
- **Verification plan** — how to confirm the fix in Compass's Explain tab (`IXSCAN`, `totalDocsExamined` ≈ `nReturned`, target ms).
- **Migration / rollout notes** — if schema changes or large index builds are involved (background build, sharded-cluster considerations).

## Design Principles

1. **The slow query is the contract.** Every specialist's proposal must reduce the measured cost of *that* query, not a hypothetical future one.
2. **Disagreement is signal.** When specialists disagree, that's where the real engineering trade-off lives. The lead surfaces it instead of papering over.
3. **One recommendation, not five.** The user gets one answer. Alternatives are documented, not dumped.
4. **Verify in Compass, not in prose.** Every recommendation ends with steps to confirm via the Explain Plan tab.
5. **No magic.** No `$where`, no `$function`, no `ALLOW FILTERING`-style escape hatches. If the query can't be made fast within MongoDB's planner, the team says so honestly and recommends the architectural change (sharding, schema rework, read replica) instead.

## References

- [MongoDB — Query Optimization](https://www.mongodb.com/docs/manual/core/query-optimization/)
- [Index Strategies — ESR rule](https://www.mongodb.com/docs/manual/tutorial/equality-sort-range-rule/)
- [Explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
- [Database Profiler](https://www.mongodb.com/docs/manual/tutorial/manage-the-database-profiler/)
- [Aggregation Pipeline Optimization](https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/)
- [Schema Design Patterns](https://www.mongodb.com/blog/post/building-with-patterns-a-summary)
