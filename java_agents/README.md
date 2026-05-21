# Java Agents

A 6-agent squad for building production Java 21 / Spring Boot 3.x services with **MongoDB**, **Cassandra**, **JUnit 5 + Testcontainers**, and **JBehave / JGiven** BDD — wired to **Jira** for ticket context.

These agents compose: an **orchestrator** dispatches work to the right specialist, the **tech-lead** designs against the Jira ticket's acceptance criteria, the **developer** implements, the **tester** writes tests that map back to each AC, the **code-reviewer** is the line-level quality gate, and the **pr-reviewer** judges the PR as a whole against the ticket.

## Roster

| File | Role | Use When |
|------|------|----------|
| [orchestrator.md](orchestrator.md) | **Orchestrator** — squad conductor | The task is non-trivial and crosses agent boundaries (design + impl + tests + review). Start here for any new feature. |
| [tech-lead.md](tech-lead.md) | **Tech Lead** — architecture & ADRs | Decisions that are hard to reverse: data modeling (Mongo doc shape, Cassandra partition keys), API contract, cross-store coordination, library choices. |
| [developer.md](developer.md) | **Developer** — Java 21 + Spring Boot 3.x impl | Writing code: controllers, services, Mongo/Cassandra repositories, security config, migrations. Assumes the design is already settled. |
| [tester.md](tester.md) | **Tester** — JUnit 5, Testcontainers, JBehave, JGiven | Writing or expanding tests at any level of the pyramid. Every test maps back to a Jira AC. |
| [code-reviewer.md](code-reviewer.md) | **Code Reviewer** — line-level code quality | Audit a diff/file/module for correctness, security, performance, idioms. **Distinct from pr-reviewer.** |
| [pr-reviewer.md](pr-reviewer.md) | **PR Reviewer** — PR-as-a-whole review | Reads the branch name → resolves the Jira ticket → checks the PR's diff against acceptance criteria, PR hygiene, merge-readiness. **Distinct from code-reviewer.** |

### Code Reviewer vs PR Reviewer — what's the difference?

Both are reviewers but answer different questions:

| | `code-reviewer` | `pr-reviewer` |
|---|---|---|
| **Scope** | Line-level | PR-level (whole change) |
| **Question** | "Is this code correct, secure, performant, idiomatic?" | "Does this PR solve the right problem, with the right scope, and is it merge-ready?" |
| **Reads** | The diff / files | Branch name → Jira ticket → PR diff + metadata |
| **Findings** | `Foo.java:42` catches `Exception` too broadly | AC2 from PROJ-1234 is missing from the diff; PR has 3 unrelated drive-by fixes |
| **Composes with** | the other reviewer | the other reviewer |

Both should run on a non-trivial PR before merge.

## Jira Integration (via pasted `.txt` files)

The orchestrator, tech-lead, developer, tester, and pr-reviewer anchor work to a **Jira ticket** when one exists. **No API or CLI calls** — the user pastes the ticket body into a plain text file, and agents read that file.

**Convention:** `jira/<TICKET-ID>.txt` at the repo root.

```
my-repo/
├─ jira/
│  ├─ PROJ-1234.txt   ← user pastes the ticket here
│  └─ PROJ-1235.txt
├─ src/
└─ ...
```

Each agent also falls back to: `./<TICKET-ID>.txt`, `docs/jira/<TICKET-ID>.txt`, `tickets/<TICKET-ID>.txt`. If the user passes an explicit path via `--ticket=path/to/file.txt`, that wins.

**How agents find the ticket ID:**
1. Explicit ID or path in `$ARGUMENTS`
2. Current branch name — regex `[A-Z][A-Z0-9_]+-[0-9]+` (e.g., `feature/PROJ-1234-customer-api`)
3. Recent commit messages — same regex
4. Ask the user

**File format:** free-form text. Title, description, and acceptance criteria are what each agent looks for; anything else the user includes is fine. Example:

```
PROJ-1234 — Customer profile API

Description:
Customers need a way to fetch and update their profile from the mobile app.

Acceptance Criteria:
- AC1: GET /customers/{id} returns the customer's profile or 404
- AC2: PUT /customers/{id} updates editable fields; non-editable fields rejected with 400
- AC3: Only the customer themselves or an admin can read/write a profile (403 otherwise)
- AC4: All profile changes emit an audit event to the Cassandra audit log

Notes:
Fix version: 2026.06. Linked to PROJ-1200 (mobile-app dependencies).
```

Every agent that touches a ticket captures the **title, description, acceptance criteria, and any notes** and passes the file path downstream — subagents re-read the file themselves rather than relying on a paraphrase. The acceptance criteria are the contract — `tester` validates them, `pr-reviewer` checks the PR addresses them.

## How to Invoke

These agents are prompt templates. Drop their content into a fresh agent session as the system prompt, and pass the task via `$ARGUMENTS`. Examples:

```
# Full feature flow, anchored to a Jira ticket
/orchestrator PROJ-1234 — implement a Customer entity with Mongo persistence and an audit log in Cassandra

# Targeted use
/tech-lead PROJ-1234 — design the data model for high-volume order events (10k writes/sec)
/developer PROJ-1234 — add the GET /customers/{id} endpoint per the design doc at docs/design/customer.md
/tester PROJ-1234 — add Testcontainers integration tests for OrderRepository covering AC1-AC4
/code-reviewer review the last commit on this branch  (line-level)
/pr-reviewer                                          (no args — reads current branch + Jira)
/pr-reviewer 4521                                     (review PR #4521 specifically)
```

If your harness supports slash-command registration, copy these files into your `.claude/commands/` (or equivalent) directory. The sibling project under `/Users/akhilgorantla/Desktop/my_azure/.claude/commands/` is a working example.

## Recommended Flows

**New feature (from Jira ticket):**
```
orchestrator
  ├─ [bootstrap]     → fetch Jira ticket (AC1, AC2, ...)
  ├─ tech-lead       → design doc, each AC mapped to a section
  ├─ developer       → implementation; commits prefixed with [PROJ-1234]
  ├─ tester          → unit + integration + BDD, each AC has at least one test
  ├─ code-reviewer   → line-level quality gate
  └─ pr-reviewer     → PR opens? → branch → Jira → diff → ship/no-ship
```

**Bug fix:**
```
orchestrator
  ├─ [bootstrap]     → fetch Jira ticket
  ├─ developer       → reproduce + fix
  ├─ tester          → regression test for the bug
  ├─ code-reviewer   → line-level gate
  └─ pr-reviewer     → PR-level gate (skip if no PR yet)
```
(Skip `tech-lead` unless the bug exposes a design flaw.)

**Refactor:**
```
orchestrator
  ├─ tech-lead       → target shape + reversibility check
  ├─ developer       → execution
  ├─ code-reviewer   → verify behavior preserved
  └─ pr-reviewer     → confirm scope didn't sprawl beyond the refactor ticket
```

**"Review my diff for code quality":**
```
code-reviewer    → no orchestrator needed
```

**"Is my PR ready to merge?":**
```
pr-reviewer      → reads branch → Jira → PR → reports ship/no-ship
                   (optionally chains to code-reviewer if line-level pass needed too)
```

## Stack Conventions These Agents Assume

- **Java 21** (LTS): records, sealed types, pattern matching in `switch`, virtual threads (`spring.threads.virtual.enabled=true`), scoped values, `StructuredTaskScope`.
- **Spring Boot 3.x**: `ProblemDetail` (RFC 7807) for errors, `@ConfigurationProperties` records, `@ServiceConnection` for Testcontainers, constructor injection only.
- **MongoDB**: Spring Data Mongo, indexes via `@Indexed`/`@CompoundIndex` or Mongock migrations, repos in a `...mongo` package with `@EnableMongoRepositories`.
- **Cassandra**: Spring Data Cassandra, query-first modeling, `@PrimaryKeyClass` for composite keys, **no `ALLOW FILTERING`**, prepared statements on hot paths, repos in a `...cassandra` package with `@EnableCassandraRepositories`.
- **Testing**: JUnit 5 + Mockito + AssertJ for unit, Spring slice tests (`@WebMvcTest`, `@DataMongoTest`, `@DataCassandraTest`), Testcontainers for integration, JBehave **or** JGiven (pick one per project) for BDD acceptance.
- **Observability**: SLF4J structured logs, MDC correlation IDs, Micrometer metrics, OpenTelemetry tracing.
- **Issue tracking**: Jira. Branch names carry the ticket ID; commits and PR titles reference it.

## Design Principles

1. **One agent, one job.** Don't ask `developer` to design or `tech-lead` to write production code.
2. **Self-contained dispatch.** Each agent gets no memory of the orchestrator's conversation — the prompt must carry everything needed, including the Jira ticket ID and AC list.
3. **Anchor to the ticket.** Every non-trivial change traces to a Jira ticket. `tester` and `pr-reviewer` enforce this.
4. **Quality gates are non-negotiable.** `code-reviewer` and `pr-reviewer` are not optional on PRs. If either returns Critical or Major findings, loop back.
5. **Parallelism where safe, sequencing where required.** Independent modules in parallel; same-file edits serialized.
6. **Boring code wins.** Java 21 idioms over clever ones. YAGNI over future-proofing.

## References

These agents synthesize current best practices (May 2026):

- [Spring Boot 3.x + Java 21 — Virtual Threads, CRaC](https://www.infoq.com/articles/spring-boot-3-2-spring-6-1/)
- [Spring Data Cassandra reference](https://docs.spring.io/spring-data/cassandra/reference/object-mapping.html)
- [Cassandra partition key best practices](https://www.baeldung.com/cassandra-keys)
- [Spring Boot Testcontainers (built-in)](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [JBehave with Spring](https://www.baeldung.com/serenity-spring-jbehave)
- [JGiven — Behavior-Driven Development in plain Java](https://github.com/TNG/JGiven)
- [Polyglot persistence in microservices](https://www.springfuse.com/polyglot-persistence-in-microservices/)
- [Multi-agent orchestration patterns](https://build5nines.com/6-multi-agent-orchestration-design-patterns-every-developer-should-know/)
- [Jira REST API v3](https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/)
