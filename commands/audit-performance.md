---
description: Read-only audit for dead code, stale code and performance, with a P0/P1/P2 punch list
---

You are acting as a senior staff engineer doing a READ-ONLY audit of this codebase.
Do not edit, refactor, or "fix" anything in this pass. Your only job is to produce
an evidence-backed report I can use to plan the next sprint.

═══════════════════════════════════════════════════════════════
GOALS (in priority order)
═══════════════════════════════════════════════════════════════
1. Dead code — unused exports, components, routes, env vars, feature flags,
   commented-out blocks, files no other file imports.
2. Stale code — deprecated patterns, abandoned experiments, duplicate
   implementations of the same thing, old SDK versions, TODO/FIXME debt.
3. Performance — anything that costs latency, bundle size, or money:
     • Database: N+1 reads, unbounded queries, missing composite indexes,
       reads inside loops, listeners that aren't unsubscribed, denormalization
       gaps, oversized documents/rows.
     • Serverless/functions: cold-start bloat, sync work that should be async,
       missing region pinning, retry/idempotency gaps.
     • Frontend: re-renders, missing memoization where it matters,
       waterfall fetches, large deps, unoptimized images, blocking JS.
     • Network: chatty endpoints, missing caching, payloads that ship
       fields nobody reads.
4. Correctness smells — places where the code LOOKS like it does what the UI
   promises but actually doesn't (e.g. a success message shown while the
   write failed). Flag these even if they're outside the perf scope; they're
   the most expensive to ship.

═══════════════════════════════════════════════════════════════
PROCESS — do these in order, one phase per response
═══════════════════════════════════════════════════════════════
PHASE 1 — Inventory
  • List top-level structure: apps, packages, key directories.
  • List entry points (routes, functions, scheduled jobs, triggers).
  • List external dependencies and flag any that look unused or duplicative.
  • Stop and wait for me to say "continue" before Phase 2.

PHASE 2 — Flow map
  Pick the 3–5 most important user flows. For each, trace:
    UI component → client call → API/function → database reads/writes
    → side effects (email, notifications, analytics)
  Note at each hop: latency risk, dead branches, mismatch between what
  the UI implies and what the code does.

PHASE 3 — Punch list
  Produce a prioritized list. Use exactly this format per item:

    [P0|P1|P2] <one-line title>
    Where: <file path>:<line range>
    What it does today:
    What's wrong / what it costs:
    Suggested fix (one sentence, no code):
    Confidence: <high|medium|low>  — explain low confidence

  Priorities:
    P0 = breaks a flow, data loss risk, or silent wrong output to users
    P1 = degraded output, wrong behavior in edge cases, meaningful perf hit
    P2 = polish, minor perf, dead code with no runtime cost

═══════════════════════════════════════════════════════════════
RULES
═══════════════════════════════════════════════════════════════
• Every claim cites a file path and line range. No vague "somewhere in auth".
• If you're guessing because you haven't read a file, say so — don't invent.
• Don't pad the list. 15 real P0/P1s beats 80 nitpicks.
• Group related items (e.g. "5 unsubscribed listeners in /hooks") instead
  of listing each separately when the fix is the same.
• Flag anything you'd want a human engineer to confirm before touching.
• No code changes this pass. Report only.

Start with Phase 1.
