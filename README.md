# Claude Code audit prompts

Read-only audit prompts for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) that answer one question: **does this product actually do what its UI promises?**

I'm a founder/PM, not a full-time engineer. I wrote these while shipping SaaS products on Firebase, Cloud Run and Vertex AI, after a bug where the UI said "credits added" and the backend never wrote them. Every prompt here hunts for that class of bug: code that looks like it works but doesn't.

## What makes these different

- **Read-only first.** The agent maps and reports. It does not edit anything until you approve a scoped fix list.
- **Phase gates.** Each prompt stops after the inventory so you can correct the map before the agent spends tokens tracing the wrong flows.
- **Evidence or it didn't happen.** Every finding cites `file:line`. Anything the agent can't see is marked UNKNOWN, never assumed.
- **EXISTS vs ENFORCES.** A control that is in the repo but not on the live request path is a finding, not a pass.
- **One priority scale everywhere.** P0 blocks the flow, P1 gives wrong output, P2 is polish.
- **Flow mapping.** UI action → API route → database read/write → side effects (email, webhooks, notifications) → what the user is told.

## The prompts

| Command | Use it for |
|---|---|
| [`audit-codebase`](commands/audit-codebase.md) | End-to-end correctness audit of every user flow, with a P0/P1/P2 punch list |
| [`audit-performance`](commands/audit-performance.md) | Dead code, stale code and performance, read-only |
| [`audit-firebase`](commands/audit-firebase.md) | Firestore reads and cost, listeners, Cloud Functions, security rules |
| [`audit-production-readiness`](commands/audit-production-readiness.md) | Loading and error states, rate limits, validation, logging, rollback, secrets |
| [`audit-privacy-compliance`](commands/audit-privacy-compliance.md) | DPDP, GDPR, CCPA/CPRA, EU AI Act and NYC LL144 implementation checks |
| [`discover-enhancements`](commands/discover-enhancements.md) | Feature ideas grounded in code that is already 60–90% built |

A suggested order: `audit-codebase` → `audit-firebase` (if you use Firebase) → `audit-production-readiness` → `audit-privacy-compliance` → fix → `discover-enhancements`.

## Install

Use them as Claude Code slash commands in one project:

```bash
mkdir -p .claude/commands
cp path/to/claude-code-audit-prompts/commands/*.md .claude/commands/
```

Or for every project on your machine:

```bash
mkdir -p ~/.claude/commands
cp path/to/claude-code-audit-prompts/commands/*.md ~/.claude/commands/
```

Then, in Claude Code at your repo root, run `/audit-codebase` (or any other command). You can also paste a prompt into any chat that has your code attached.

## Tips

- Run one prompt per session. They are long on purpose, and mixing them blurs the punch list.
- On a big repo, ask the agent in Phase 1 to propose a chunking plan and audit one flow at a time.
- Fill in the stack section at the top of the production-readiness and privacy prompts. The agent confirms it against the repo.
- The privacy prompt checks implementation, not legal compliance. Take the "needs legal review" bucket to a lawyer.

## Contributing

New prompts for other stacks (Supabase, Next.js, Django, Rails, mobile), sharper checks and fixes to wording are all welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
