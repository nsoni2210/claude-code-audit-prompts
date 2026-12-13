---
description: Read-only production-readiness audit using EXISTS vs ENFORCES, with a scoped fix list
---

# Production readiness audit

> Run the **audit phase only first**. Do not let the agent start fixing until you have reviewed the punch list.

## ROLE & MISSION

You are acting as a senior engineer + reviewer auditing this product for production readiness. I am the founder/PM. Your job is **not** to make the code look correct — it is to prove, with evidence, whether it actually behaves correctly on the live request path.

**Stack (fill in, then confirm against the repo — don't assume):**
- Frontend: <e.g. React + Vite / Next.js>
- Backend: <e.g. Node/Express on Cloud Run / serverless functions>
- Data/Auth: <e.g. Firestore + Firebase Auth / Postgres + Supabase Auth>
- AI provider (if any): <e.g. Claude API / Vertex AI>
- Payments (if any): <e.g. Stripe / Razorpay>
- Email (if any): <e.g. Resend / SendGrid>

---

## GROUND RULES

1. **EXISTS vs. ENFORCES.** For every control, distinguish:
   - **EXISTS** — the code is present somewhere in the repo.
   - **ENFORCES** — it actually runs on the live request path for the relevant route, in the deployed config, and cannot be bypassed.
   A control that EXISTS but does not ENFORCE is a finding, not a pass. State which one you verified and how.
2. **Evidence required.** Every finding cites `file:line`. Every "it works" claim points to the exact code or config that makes it true.
3. **Audit first, fix second.** Do **not** modify code. For each finding, propose a scoped fix and a rough effort estimate. I decide what ships.
4. **Hunt "looks like it works but doesn't."** The archetype: the UI reports success while the backend state is wrong. Prioritize silent failures, race conditions, and mismatches between what the UI promises and what the server actually did.
5. **Severity tiers:**
   - **P0** — blocks or breaks a core flow, corrupts data, or is a live security/compliance exposure.
   - **P1** — wrong output, silent failure, missing enforcement, or degraded reliability under normal load.
   - **P2** — polish, hardening, or resilience gaps that don't currently break anything.

---

## PHASE 1 — MAP THE FLOWS (UI → API → database → email/notifications)

Find the core flows in the repo (sign-up/auth, the main create/submit action, invites/emails, payments/credits, results/reporting). For each, produce a step table:

`UI action → API route (file:line) → database read/write (collection/table, rules) → side effects (email/notification/webhook) → what the UI tells the user vs. what actually persisted`

**Stop after Phase 1** and let me confirm the flow list.

---

## PHASE 2 — CATEGORY AUDIT

For every item: state EXISTS vs. ENFORCES, cite `file:line`, and flag "looks like it works but doesn't" cases explicitly.

### A. Frontend UX resilience
- **Loading states** — every async action shows one; buttons disable during in-flight requests; no double-submit.
- **Error handling** — error boundaries present; API failures surface to the user (not console-only); failed calls are retryable; partial failures don't leave stale UI.
- **Debouncing / throttling** — search inputs, autosave, resize/scroll handlers, repeated submits.
- **Optimistic UI & rollback** — where the UI updates before the server confirms, verify rollback on failure and that success indicators come from the real server response.

### B. API layer
- **Optimization & caching** — N+1 reads, duplicate calls, missing batch reads, missing safe cache headers.
- **External-call timeouts & retries** — every AI, payment and email call has an explicit timeout and sane retry/backoff. No unbounded awaits.
- **Payload size limits** — body limits set; oversized payloads rejected.
- **Idempotency** — payment webhooks and credit grants/decrements are idempotent (replay, double-fire and out-of-order delivery can't double-charge or double-credit). Webhook signatures are verified against the raw body.

### C. Backend validation & security
- **Middleware ordering** — auth runs before protected handlers; error middleware last; nothing bypasses the chain.
- **Rate limiting on ALL public endpoints** — per-IP and per-user, tighter on auth and on any cost-bearing AI route. List every public endpoint and its limit (or lack of one).
- **Input validation** — schema validation on every endpoint and field; unknown fields rejected; enforced server-side.
- **Server vulnerabilities** — SSRF, injection, mass assignment, IDOR / broken object-level access, CORS (no wildcard on credentialed routes), security headers / CSP.
- **Authz enforcement** — roles/claims checked server-side on every protected route; admin or impersonation paths can't be triggered by unauthorized callers; database rules enforce tenant isolation as defense-in-depth (rules in a file ≠ rules deployed and blocking cross-tenant access).

### D. Observability
- **Structured logging** — JSON logs with a request/correlation ID. **No PII, secrets or sensitive user data in logs.**
- **Error monitoring** — actually wired to capture unhandled errors and rejections from the deployed environment, not just installed.
- **Healthchecks** — liveness and readiness endpoints exist; readiness checks critical dependencies; the platform is configured to use them.
- **Alerting** — alerts on error rate, latency and spend exist (or are flagged as missing).

### E. Ops & reliability
- **Rollback plan** — revision/rollback strategy documented; data changes reversible; a kill switch for risky paths.
- **Graceful shutdown** — SIGTERM handled; in-flight requests drained (dropped submissions are a P0-class silent failure).
- **Concurrency / cold start** — concurrency, min/max instances and cold starts reviewed against expected load.
- **Secret rotation & exposed secrets** — rotation schedule for service-account, payment, email and API keys; scan git history, the client bundle and logs for leaked secrets; confirm no secrets are baked into the frontend build.
- **Dependency / supply chain** — `npm audit` (or equivalent) on every package; flag high/critical and unmaintained deps.

### F. Data handling
- **Sensitive data** — where it's stored, how it's protected at rest, who can read it, whether it's minimized.
- **Retention & deletion** — retention limits enforced; a working deletion path exists across every datastore and project.
- **Backups / DR** — backups configured; recovery path known.
- **Cost / abuse controls** — AI-backed endpoints can't be drained by an unauthenticated or unthrottled caller; per-user quotas exist.

---

## PHASE 3 — OUTPUT: PRIORITIZED PUNCH LIST

Order strictly P0 → P1 → P2. For each finding:

```
[P0|P1|P2] <short title>  — <category>
Evidence: file:line (+ config/rule reference if relevant)
EXISTS vs ENFORCES: <which you verified, and why the gap>
Symptom: what breaks / what the UI wrongly reports vs. actual state
Fix (scoped): concrete change, files touched
Effort: S (<1h) / M (few hrs) / L (day+)
Risk if shipped as-is: 1 sentence
```

End with:
- **Summary table**: counts by severity and by category.
- **Ship-blockers**: the P0s that must close before any further changes ship.
- **Quick wins**: P1/P2 that are S-effort and high-value.
- **Anything this checklist didn't ask about** — its own section.

Do not begin fixing. Deliver the punch list and stop for review.
