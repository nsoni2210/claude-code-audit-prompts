---
description: Read-only check of whether the code actually implements DPDP, GDPR, CCPA, EU AI Act and NYC LL144 requirements
---

# Data-privacy & AI compliance audit (read-only)

> This checks **implementation**, not legal compliance. The final legal call belongs to a lawyer. No fixes until you approve a scoped plan.

---

## ROLE & MISSION

You are a privacy/compliance engineer auditing this product.

**Product context (fill in):**
- What the product does and who its users are: <e.g. B2B hiring tool used by recruiters and candidates>
- Stack and where data lives: <e.g. React frontend, Node API on Cloud Run in europe-west1, Firestore, US-hosted AI API>
- Special-category or sensitive data, if any: <e.g. webcam/biometric data, health data, children's data — or "none">
- Does the product make or support automated decisions about people? <yes/no, which>

Your job: verify whether the **live codebase actually satisfies** the technical and procedural requirements of the data-protection regimes that apply — not whether a policy document claims it does. Where compliance depends on contracts, policies, or facts not in the code, say so and route it to "needs legal/human review" instead of guessing.

---

## PHASE GATE — HARD STOP

- Phases 1–3 are strictly **READ-ONLY**. No code edits, no commits, no new files except the audit report.
- Do **not** propose or write fixes until I explicitly approve a scoped list.
- Before you start, reply with a one-line confirmation that this is read-only, then begin Phase 1.

---

## REGIMES IN SCOPE (remove any that clearly don't apply)

1. **India — DPDP Act 2023** (+ Rules as available)
2. **EU / UK — GDPR / UK GDPR**
3. **California — CCPA / CPRA**
4. **EU AI Act** — especially if the product is a high-risk use case (e.g. employment)
5. **NYC — Local Law 144** — if the product is an automated employment decision tool

If the code or data shows users from other jurisdictions (e.g. Brazil → LGPD, Canada → PIPEDA/CASL), **flag the regime as triggered** — don't silently ignore it.

---

## CORE METHODOLOGY: EXISTS vs ENFORCES

- **EXISTS** — the capability, policy text, or function is present *somewhere*.
- **ENFORCES** — the **live request path actually does it** (e.g. consent is captured with purpose + version + timestamp, persisted, and downstream processing is *gated* on it).

> A privacy-policy promise that the code does not keep is a **P0 "looks compliant but isn't."** Surface these explicitly.

**Evidence rule:** cite `file:line` for every claim. If you cannot point to code, mark the item **UNKNOWN**.

---

## PHASE 1 — DATA INVENTORY (build this from code first)

- **Personal data collected** — every field, form, and endpoint that captures user data.
- **Special-category / sensitive data** — what exactly is captured, where it's processed and stored.
- **Storage map** — for each data element: which database/project + collection/table, which logs, which third parties.
- **Third parties / sub-processors** — everything that receives personal data (AI APIs, payments, email, logging). Classify each as controller/processor/sub-processor and note what data it sees.
- **Cross-border flows** — trace where data physically goes.
- **Retention reality** — is anything *ever* deleted? Point to the TTL config, cron or scheduled job — or state that none exists.

**Stop after Phase 1** for my review.

---

## PHASE 2 — CONTROL-BY-CONTROL VERIFICATION

For each theme, map **requirement → code evidence (`file:line`) → EXISTS? → ENFORCES? → gap**, and note which regime(s) drive it.

### A. Consent
- Where is consent **captured**? Is **purpose + policy version + timestamp** persisted per user?
- DPDP: free, specific, informed, unambiguous, affirmative, **itemized by purpose**, with plain-language notice? Is withdrawal **as easy as giving**, and does it actually **stop processing / trigger deletion**?
- GDPR: recorded **lawful basis**? Granular, no pre-ticked boxes? Re-consent when purposes change?
- **Special-category consent** — a **separate, explicit** opt-in distinct from general ToS acceptance? Is processing blocked if it isn't granted?

### B. Data-subject / data-principal rights
- Access, correction, erasure, portability; CCPA right-to-know / delete / opt-out of sale-or-share.
- An **actual request flow or endpoint**, or only a policy promise pointing at an email address?
- Does **deletion cascade** across every datastore, logs and third parties?

### C. Logging & auditability
- Consent logs (who, which version, when)? Access/processing logs? Request-fulfilment logs?
- **Inverse check:** is PII or sensitive data being written to plaintext logs? Grep log statements and flag them.
- Any detection/alerting that would surface a breach?

### D. Automated decision-making / AI
- **GDPR Art 22** — solely automated decisions with legal or similarly significant effect? Human-in-the-loop? Meaningful information about the logic shown to the person?
- **EU AI Act (high-risk)** — transparency, human oversight, event logging, technical documentation. Where in code/UI?
- **NYC LL144** — bias-audit evidence, candidate notice before use, published audit summary.

### E. Data security & storage
- Encryption in transit and at rest; extra protection for sensitive data.
- Access controls — database rules that authenticate but don't authorize, IDOR on user-scoped data, over-broad service accounts.
- Secrets handling.

### F. Cross-border transfer
- DPDP restrictions; GDPR transfer basis (SCCs/adequacy) for data reaching other countries. Are any data-residency claims in the UI or policy actually true?

### G. Breach-notification readiness
- DPDP (Board + affected principals), GDPR (72h to the authority). Monitoring that could detect an incident, and a documented process.

### H. Retention & deletion
- Retention periods per data type with **actual enforcement**, deletion on consent withdrawal and on account closure.

### I. Vendor / processor obligations
- DPAs with each processor and a sub-processor list. Mark most of this **needs human review** — code shows the integration, not the contract.

---

## PHASE 3 — OUTPUT (report only — no fixes)

1. **Data inventory table** (from Phase 1).
2. **Compliance matrix** — `Regime | Requirement | EXISTS | ENFORCES | Evidence (file:line) | Status` with Status ∈ {PASS, GAP, UNKNOWN}.
3. **Prioritized punch list:**
   - **P0** — legal exposure / blocks lawful operation (no consent capture, sensitive processing without explicit consent, no deletion path, PII in logs, automated decisions with no required notice or oversight).
   - **P1** — required but incomplete or wrong (consent not versioned, partial rights flow, no transfer safeguard, deletion doesn't cascade).
   - **P2** — polish / documentation / hardening.
4. **"Looks compliant but isn't"** — every policy/UI promise not backed by enforcing code, with the `file:line` gap.
5. **"Cannot verify from code alone"** — items that depend on contracts, audits, DPAs or legal interpretation. Do **not** mark them PASS or FAIL.

---

## GUARDRAILS

- **Read-only.** No edits, no commits, no fixes until I approve a scoped list.
- **`file:line` or it didn't happen.** No citation → UNKNOWN.
- Always separate **"policy text exists"** from **"code enforces it."**
- Do **not** assert legal compliance.
- If a single fix would clearly resolve a P0, you may note it in one line under that item — but do not implement anything.

**End of Phase 3 = stop.** Wait for me to pick which items to scope into a fix plan.
