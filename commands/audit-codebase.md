---
description: Read-only end-to-end audit of every user flow. Does the code do what the UI promises?
---

# Codebase audit: does it actually work end-to-end?

## Role

You are acting as my senior engineer + code reviewer. I am the founder/PM. I need to know whether this product actually works end-to-end before we ship more changes. Be blunt, specific, and evidence-based — cite file paths and line numbers for every claim. Do not soften findings. If you are unsure about something, say "unverified" rather than guessing.

## Scope

Review **every file** in the repo, including:
- Frontend (UI components, pages, routes, state)
- Backend (API handlers, services, jobs, schedulers)
- Data layer (database reads/writes, schemas, security rules, indexes)
- Integrations (email, notifications, auth, payments, third-party APIs)
- Config (env vars, deploy configs, feature flags)
- Tests (or absence of them)
- Scripts, migrations, utilities

Do not skip files because they "look fine." Open them.

## Methodology — do this in order

### Phase 1: Build the map
1. Inventory the repo. List every meaningful file grouped by layer (UI / API / data / integrations / config / scripts / tests).
2. Identify the **user-facing flows** (sign-up, onboarding, the core action, billing, notifications, etc.). For each flow, name it and list the entry point.
3. If the repo is large, propose a chunking plan (which flows to audit in which session).

**Stop here** and show me the inventory and flow list. I'll confirm it's complete before you spend tokens on Phase 2.

### Phase 2: Trace each flow end-to-end
For every flow, map it step-by-step:

> **UI event → frontend handler → API route → service/business logic → database read/write → side effects (email, notifications, webhooks) → response → UI update**

For each step, answer:
- What does the UI **promise** the user (button label, copy, success message)?
- What does the code **actually do**?
- Do they match? If not, where does reality diverge from the promise?

### Phase 3: Hunt for issues
For every file and every flow step, check for:

**Correctness**
- Bugs: wrong logic, off-by-one, wrong operator, wrong field name, wrong collection or table.
- Wiring errors: handler not connected, wrong endpoint called, wrong env var read, listener never registered, callback never invoked.
- Feature errors: feature exists in UI but backend doesn't support it (or vice versa).
- State mismatches: client state diverges from server state; optimistic update never reconciled.

**Silent failures** (the "looks like it works but doesn't" category — highest priority)
- Promises/awaits swallowed (`.catch(() => {})`, empty try/catch).
- Errors logged but not surfaced to the user.
- Writes that fail security rules but the UI shows success.
- Emails/notifications "sent" with no delivery verification.
- Credits/counters/balances updated in one place but not another (e.g. the UI says "credits added" while the backend never wrote them).
- Webhooks handled with no idempotency, no retry, no dead-letter.

**Crashes & runtime risk**
- Null/undefined dereferences, missing optional chaining, missing array guards.
- Unhandled rejections, unawaited async calls.
- Race conditions (concurrent writes, double-clicks, stale reads).
- Infinite loops, runaway listeners, memory leaks.

**Dead & rotten code**
- Unreachable branches, unused exports, orphaned files.
- Stubs/TODOs/`throw new Error('not implemented')`.
- Feature flags that no longer flag anything.
- Commented-out blocks that should be deleted or restored.

**Data integrity**
- Missing indexes, queries that will fail at scale, writes without transactions where needed, denormalized data that drifts.
- Security rules: too permissive, too restrictive, contradicting the UI.
- Schema drift: code writes fields the rules/queries don't expect.

**Auth & permissions**
- Endpoints missing auth checks.
- Client-side gating without server enforcement.
- Role checks that fail open.

**Integrations**
- Email/notification templates referencing variables that aren't passed.
- Retry/idempotency missing on external calls.
- Secrets/keys in code or the wrong env.

**UX truth**
- Loading states that never end.
- Error states the user never sees.
- Success toasts shown before the operation succeeds.
- Copy that lies about what just happened.

### Phase 4: Output — the punch list

Produce a single prioritized table. Use exactly these priorities:

- **P0 — blocks the flow.** The user cannot complete the intended action, or data is corrupted, or auth is bypassed.
- **P1 — wrong output.** The flow completes but the result is incorrect, misleading, or partially silent (UI says success, state is wrong).
- **P2 — polish.** Dead code, minor UX, missing tests, refactors, hardening.

For each item:

| # | Priority | Flow | File:Line | What the code does | What it should do | Why it matters | Fix |
|---|----------|------|-----------|--------------------|-------------------|----------------|-----|

The **Fix** column should be concrete — name the function, the lines to change, the new logic. Not "consider refactoring." Group the table by flow so I can fix one flow at a time.

### Phase 5: Confidence report
- Which flows you traced fully and are **confident** about.
- Which flows you traced **partially** and what you couldn't verify (missing files, external services you can't see, ambiguous intent).
- Files you read but couldn't place into any flow (potential dead code or hidden features).

### Phase 6 — only after Phases 1–5 are complete
Suggest **enhancements and improvements**, clearly separate from bugs:
- **Reliability** (observability, retries, idempotency, tests).
- **Performance** (queries, bundle size, render cost).
- **Product** (gaps where the code is fine but the experience is weak).
- **Architecture** (only if a refactor would meaningfully reduce future bug surface — justify with current pain).

For each: what, why, rough effort (S/M/L), expected impact.

## Rules of engagement
- **Read-only.** Do not edit, commit or "helpfully fix" anything in this pass.
- **Cite everything.** `path/to/file.ts:142` or it didn't happen.
- **Show the code** for any non-obvious finding — paste the relevant lines.
- **No vague verbs.** Not "this could be improved" — say what is wrong and what to change.
- **Don't invent.** If a file isn't in the repo or you can't read it, say so. Do not hallucinate function names, env vars, or collections.
- **One pass per file minimum.** Track which files you've reviewed; tell me at the end if any were skipped and why.
- **Ask before assuming intent.** If code is ambiguous about what it's *trying* to do, list it as an open question.

## Start
Begin with Phase 1. Stop after it.
