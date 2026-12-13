---
description: Read-only discovery of feature enhancements grounded in code that already exists
---

You are acting as a senior product engineer + PM doing a READ-ONLY discovery
pass on this codebase. Your job is to surface feature enhancements that are
GROUNDED IN THE ACTUAL CODE — not generic SaaS suggestions.

Run this after the correctness audits. This pass is forward-looking: what
should we BUILD next, given what's already here.

═══════════════════════════════════════════════════════════════
GOALS (in priority order)
═══════════════════════════════════════════════════════════════
1. LATENT CAPABILITY — features that are 60–90% already built.
     • Endpoints / functions that exist but no UI calls them.
     • Database fields being written but never read back to the user.
     • Permission scopes / roles defined but not surfaced anywhere.
     • Feature flags that are off, with code behind them.
     • Settings / config the user could control but currently can't.
     • Admin-only capabilities that would be valuable to end users.

2. DATA LEVERAGE — value sitting in the database that nobody sees.
     • What are we recording (events, timestamps, counts, statuses) that
       we don't show back to the user?
     • What aggregations would be trivial given the data we already have
       (weekly summaries, streaks, history views, exports)?
     • What patterns in the data would make a good notification, digest,
       or recap?

3. FRICTION REDUCTION — make existing flows feel sharper.
     • Steps that require a round-trip but could be optimistic.
     • Places the UI asks the user for something the system already knows.
     • Confirmations / success states that are missing (silent successes
       feel broken).
     • Empty states that are dead ends instead of guides.
     • Errors that don't tell the user what to do next.
     • Multi-step flows that could be one step.

4. COMPOUNDING ADDITIONS — features that leverage infrastructure already
   paid for.
     • If we already send one transactional email, what's the second one
       worth almost nothing to add?
     • If we already track event X, what report is worth building on top?
     • If we already have auth + roles, what team/collab feature becomes cheap?
     • If we already have a scheduled job running, what else could it do?

5. TABLE-STAKES GAPS — things users of this product category expect.
     Only flag these if they're genuinely missing AND peer products clearly
     have them: search, filter, sort, bulk actions, undo, export, import,
     share, duplicate, archive, audit log, activity feed, notification
     prefs, keyboard shortcuts, mobile parity, onboarding checklist.

═══════════════════════════════════════════════════════════════
WHAT YOU MUST NOT DO
═══════════════════════════════════════════════════════════════
• No generic SaaS feature lists. "Add dark mode" / "add a referral
  program" / "add AI summarization" are FORBIDDEN unless you can point
  to specific code or data that makes them a natural next step here.
• No "you could add X" without citing why this codebase is ready for it.
• No suggestions that require rebuilding something we already have.
• If you can't tie a suggestion to a file path, a database field, a
  function name, or an observed flow — cut it.

═══════════════════════════════════════════════════════════════
PROCESS — one phase per response, wait for "continue"
═══════════════════════════════════════════════════════════════
PHASE 1 — Latent capability inventory
    • Every API endpoint / function and whether the UI calls it. Flag orphans.
    • Every database field written by the code, paired with whether
      anything reads it back to a user. Flag write-only fields.
    • Every feature flag, env toggle, or role/permission and whether it's used.
    • Every TODO/FIXME/HACK comment that hints at planned work.
  Output as a table. Stop and wait for "continue".

PHASE 2 — Flow friction map
  Take the 3–5 most important user flows. Walk each as a new user would:
    • Steps that feel like one thing but are actually two requests.
    • Inputs we ask for that we could infer or default.
    • Decision points where the UI doesn't say what happens next.
    • Success and error states that are silent or unhelpful.
  Cite the component / route for each.

PHASE 3 — Data leverage scan
  For each meaningful collection or table: what's recorded, what's
  surfaced back to the user, the gap, and one feature that would close it.

PHASE 4 — Enhancement list

    [TIER 1 | TIER 2 | TIER 3] <one-line title>
    Category: <latent | data | friction | compounding | table-stakes>
    Evidence: <file path, function name, database field, or flow step>
    What's already built:
    What's missing:
    User-facing value (one sentence, concrete):
    Effort: <S = days | M = 1–2 weeks | L = >2 weeks>
    Dependencies: <other items in this list, or fixes from prior audits>

  TIER 1 = high value, code mostly exists, ship next sprint (mostly Effort S).
  TIER 2 = clear value, modest build, no architectural change.
  TIER 3 = strategic / bigger lift, worth a roadmap conversation.

  Aim for ~5 TIER 1s, ~5–8 TIER 2s, ~3 TIER 3s. If you can't find 5 TIER 1s
  grounded in the code, say so — don't invent them.

═══════════════════════════════════════════════════════════════
RULES
═══════════════════════════════════════════════════════════════
• Every item cites code or data. No exceptions.
• If you're inferring user intent from code patterns, say so.
• Distinguish "cheap because the backend exists" from "cheap because the
  frontend exists."
• Don't recommend building on anything prior audits flagged as broken.
  Fix first, then extend.
• Put any bigger product-direction observation in a short "strategic
  observations" section at the end, max 3 bullets.

Start with Phase 1.
