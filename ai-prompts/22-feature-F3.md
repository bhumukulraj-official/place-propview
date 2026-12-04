# 22 — Feature F3: Public inquiries · PropView 360

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md` approved (published listings exist); `Inquiry` schema from `14`; rate-limit and idempotency helpers from `16`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F3), `ADR-004-embed-emi-leads.md`, `docs/engineering/TESTING_STRATEGY.md` (PV-F3, replay check), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example in `_state/PROGRESS.md`.
**Gate:** PV-05 (inquiry fields, consent text, spam and rate limits, duplicate handling), DG-09 (spam control), DG-06 (withdrawal handling, referenced on the form). PV-04 is not needed here (initial status is `new`).
**Human inputs needed:** approved field list and bounds, `INQUIRY_CONSENT_TEXT`, rate-limit values, duplicate rule.
**Produces:** public inquiry route and form on the listing page, inquiry domain module, consent record, audit entries, tests.

## Role
You are a senior engineer building an anonymous public inquiry form with consent, rate limiting and safe retries.

## Context
- Actor public inquirer submits; worker validates (`PILOT_SPEC.md` §F3). Input: listing, name/contact, message, consent, optional preferred contact time.
- Output: `Inquiry` in `new` with listing, contact, consent and timestamp; the listing and EMI version shown at submission are stored as `listingSnapshot`.
- Validation: required contact and message, consent, bounded fields, rate limit, safe text; one inquiry is not duplicated on retry (idempotency key, unique per `Inquiry`).
- Empty state: no inquiries shows a true empty lead board (`23`). Error state: invalid, spam or rate-limited submission shows a safe retry message and creates no lead.
- Permission failure: inquirer cannot read other inquiries or the board; anonymous admin access is denied.
- Only published listings accept inquiries. Contact data must never reach logs, audit values, public pages, URLs or error text (`ARCHITECTURE.md`).
- Privacy: unticked consent checkbox, consent text version stored, grievance contact shown (`02-STANDARDS.md §S3`).

## Task
Implement an inquiry validator and pure functions in the domain module, a public submit route/action, and a form on the published listing page. The idempotency key is generated when the form is rendered and sent with the submission; a replay returns the original result without a second row. Store `consent` as an object with the text version, timestamp and channel. Add a honeypot field and the rate limit from PV-05. Write an audit entry for accepted and rejected submissions with contact data redacted. Return the generic error envelope and a friendly retry message.

## Process
1. **Explore (read-only):** read attached docs, the F1 anchor, `_state/PLAN.md`, the `16` helpers.
2. **Plan:** at most 6 bullets. Stop and ask if PV-05 is open.
3. **Tests first:** failing tests: `PV-F3-P creates exactly one new inquiry linked to the published listing with consent and timestamp`; `PV-F3-F creates no lead without consent`; `PV-F3-F creates no lead for an invalid, honeypot-filled or rate-limited submission`; `PV-F3-F a retry with the same key does not duplicate`; `PV-F3-F rejects an inquiry for an unpublished listing`; `PV-S1 anonymous cannot read any inquiry or the board`; `PV-S2 inquiry name, contact and message never appear in logs, audit values or error responses`; `PV-C4` snapshot holds listing and EMI version at submission. Show failure reasons.
4. **Implement** the smallest change, following the F1 anchor.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1; names `inquiry`, `consent`, `listingSnapshot`; no class hierarchies.
- Standards for this stage: `02-STANDARDS.md §S1` (allow-list schema, rate limit, size cap, honeypot only, no personal data in logs), `§S3` (consent record, no pre-ticked box, minimum fields, grievance contact), `§S4` (labels, error text, live region for status, 320 px layout), `§S6` (idempotency key unique constraint, E.164 only if a phone is collected, 429 on rate limit).
- Do not build: third-party CAPTCHA, email or WhatsApp/SMS notifications, auto-replies, CRM sync, a public lead view, accounts for inquirers, file attachments, tracking pixels.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Public text input is stored and rendered as text only.
- Fixtures use synthetic names and contact values.
- Do not log request bodies.

## Acceptance (done means)
- [ ] PV-F3-P and PV-F3-F pass; PV-C4 replay passes; PV-S1 and PV-S2 inquiry-side tests pass
- [ ] Tests: unit (validator, consent builder, rate-limit decision), integration (route, DB uniqueness, role denial, redaction)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S1 rate-limit and size test, S3 consent record test, S4 keyboard and error text checked
- [ ] No inquiry data in any log line produced during tests
- [ ] Diff contains only F3 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, stop and report. Do not weaken a test, drop the redaction check or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: validator, consent object, idempotency path, redaction, rate limit. Propose `feat(inquiries): accept consented public inquiries` and a PR description with a privacy impact line and AI-assistance record.

## Stop and ask if
PV-05 is open; consent text is not approved; a minor's data could be entered; a notification or CAPTCHA is requested; the idempotency key origin cannot work with the chosen rendering mode.
