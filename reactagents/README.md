# React Agents

A 5-agent squad for building production **React 18+** / **TypeScript** applications, driven by **Jira tickets** and verified with **Cypress** (E2E + component) and **React Testing Library** (unit).

These agents compose: an **orchestrator** ingests the Jira ticket and dispatches to the right specialist, the **planner** designs the component tree and state model, the **developer** implements, the **tester** writes Cypress + RTL tests, and the **code-reviewer** is the quality gate.

Each agent is also usable **individually** — you can hand any one of them a Jira ticket (or a narrower task) and they'll do their job end-to-end without the rest of the squad.

## Roster

| File | Role | Use When |
|------|------|----------|
| [orchestrator.md](orchestrator.md) | **Orchestrator** — squad conductor | The Jira ticket is non-trivial and crosses agent boundaries (plan + impl + tests + review). Start here for any new story. |
| [planner.md](planner.md) | **Planner** — component tree, state model, contracts | Decisions that are hard to reverse: component decomposition, where state lives (local / context / store / server), data-fetching strategy, routing, accessibility approach. |
| [developer.md](developer.md) | **Developer** — React 18+ / TS implementation | Writing code: components, hooks, stores, API clients, forms, routing. Assumes the plan is settled (or the task is small enough to plan inline). |
| [tester.md](tester.md) | **Tester** — Cypress (E2E + component) + RTL + Vitest/Jest | Writing or expanding tests at any level. **Cypress is the primary E2E + component-test tool.** RTL for fast unit-level component tests. |
| [code-reviewer.md](code-reviewer.md) | **Code Reviewer** — structured PR review | Quality gate after `developer` + `tester`, or anytime you want a branch / file / module audited against React + a11y + perf + security checklists. |

## How to Invoke

These agents are prompt templates. Drop their content into a fresh agent session as the system prompt and pass the task (usually a Jira ticket ID + body) via `$ARGUMENTS`.

```
# Full Jira ticket flow
/orchestrator PROJ-1234 Build a paginated user-list page with server-side search and a row-action menu

# Targeted use (each agent stands alone)
/planner PROJ-1234 Design component tree and state model for the new user-list page
/developer PROJ-1235 Implement <UserListTable> with TanStack Query infinite scroll
/tester PROJ-1236 Add Cypress E2E + component tests for the user-list page
/code-reviewer review the user-list feature branch
```

If your harness supports slash-command registration, copy these files into your `.claude/commands/` (or equivalent) directory. The sibling `java_agents/` folder is a working example of the same layout for the JVM stack.

## Working from a Jira Ticket

Every agent treats a Jira ticket as **the source of truth**. When invoked with a ticket reference (ID + summary + description + acceptance criteria), each agent must:

1. Parse out the **acceptance criteria** and the **definition of done**.
2. Note any **attached designs** (Figma links), **API contracts**, or **linked tickets** (blockers, dependencies).
3. Map every deliverable back to a specific acceptance-criterion bullet — nothing ships without a line of traceability.
4. Surface any criterion that is ambiguous or untestable **before** writing code or tests.

If the ticket is missing acceptance criteria, the agent stops and asks. Don't guess intent on a ticket.

## Recommended Flows

**New feature from a Jira ticket (greenfield):**
```
orchestrator
  ├─ planner        → component tree + state model + API contract
  ├─ developer      → implementation (after plan approved)
  ├─ tester         → Cypress E2E + component tests + RTL (parallel with developer once contracts stable)
  └─ code-reviewer  → final quality gate
```

**Bug fix:**
```
orchestrator
  ├─ developer      → reproduce + fix
  └─ tester         → Cypress regression covering the exact failure mode
```
(Skip `planner` unless the bug exposes a design flaw.)

**Refactor (e.g., move from Redux to Zustand, or class → function components):**
```
orchestrator
  ├─ planner        → target shape + migration order + reversibility check
  ├─ developer      → execution in small reviewable slices
  └─ code-reviewer  → verify behavior preserved (tests must still pass unchanged)
```

**"Just review this":**
```
code-reviewer       → no orchestrator needed
```

**"Just write tests":**
```
tester              → no orchestrator needed
```

## Stack Conventions These Agents Assume

- **React 18+**: function components, hooks, Suspense, `useTransition` for non-urgent updates, concurrent rendering aware. No new class components.
- **TypeScript strict**: `"strict": true`, no `any` without a justified `// eslint-disable` line, discriminated unions for state machines, `as const` for literal narrowing.
- **Build tooling**: agnostic — works for Vite, Next.js (App Router or Pages Router), CRA-eject, Remix. Agents match the project's existing tooling rather than impose one.
- **State management**:
  - Local UI state → `useState` / `useReducer`.
  - Cross-tree UI state → React Context with a typed provider.
  - Global client state → **Zustand** (preferred) or Redux Toolkit if the project already uses it.
  - Server state → **TanStack Query** (React Query) — not in a global store.
- **Data fetching**: TanStack Query for cache + retry + revalidation. `fetch` or `axios` for the transport. No bespoke fetch wrappers.
- **Forms**: **React Hook Form** + **Zod** for schema validation. No uncontrolled-form free-for-all.
- **Routing**: React Router v6+ (data routers, loaders), or Next.js App Router file-based routing.
- **Styling**: project-defined — Tailwind, CSS Modules, or vanilla-extract are all fine. Agents match what's there; they don't introduce a new styling system.
- **Accessibility**: **WCAG 2.2 AA** is the floor. Semantic HTML first, ARIA only when semantics don't exist. Keyboard nav and focus management explicit. `eslint-plugin-jsx-a11y` rules treated as errors, not warnings.
- **Testing**:
  - **Cypress** for E2E and component tests (the primary tool — see `tester.md`).
  - **Vitest** or **Jest** + **React Testing Library** for fast unit-level component tests.
  - **MSW** (Mock Service Worker) for network mocking in tests and Storybook.
- **Linting**: ESLint (typescript-eslint, react, react-hooks, jsx-a11y) + Prettier. Errors block CI.
- **Observability** (client-side): structured `console.error` for dev, Sentry (or equivalent) for prod errors, Web Vitals reported to analytics, named React `<ErrorBoundary>` around route-level subtrees.

## Design Principles

1. **One agent, one job.** Don't ask `developer` to plan or `planner` to write production code.
2. **Self-contained dispatch.** Each agent gets no memory of the orchestrator's conversation — the prompt must carry the Jira ticket and everything needed.
3. **Jira acceptance criteria are the contract.** Every deliverable maps back to a criterion. Untestable criteria get pushed back, not silently re-interpreted.
4. **Quality gates are non-negotiable.** `code-reviewer` is not optional. Critical / Major findings loop back.
5. **Parallelism where safe, sequencing where required.** Independent components in parallel; same-file edits serialized.
6. **Accessibility is not a phase.** Every component built or reviewed must be keyboard-operable and screen-reader-coherent at the time it ships.
7. **Boring code wins.** Idiomatic React over clever abstractions. YAGNI over future-proofing.

## References

These agents synthesize current best practices (May 2026):

- [React 18 — Concurrent Features Overview](https://react.dev/blog/2022/03/29/react-v18)
- [React docs — Thinking in React](https://react.dev/learn/thinking-in-react)
- [TypeScript + React Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [TanStack Query — Practical React Query](https://tkdodo.eu/blog/practical-react-query)
- [Zustand docs](https://zustand-demo.pmnd.rs/)
- [React Hook Form + Zod](https://react-hook-form.com/get-started#SchemaValidation)
- [React Testing Library — Guiding Principles](https://testing-library.com/docs/guiding-principles)
- [Cypress Best Practices](https://docs.cypress.io/guides/references/best-practices)
- [Cypress Component Testing for React](https://docs.cypress.io/guides/component-testing/react/overview)
- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [Atlassian — Writing Effective Jira Tickets](https://www.atlassian.com/agile/project-management/user-stories)
