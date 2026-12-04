# 39 — Privacy, consent and data inventory · PropView 360

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`, `35-background-work.md`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model), `docs/operations/DEPLOYMENT.md` (retention, monitoring), `docs/product/PILOT_SPEC.md` (PV-04, PV-05), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S1 logging), `_state/SPEC-LOCK.md`
**Anchor:** the `22` consent code.
**Gate:** PV-04 (retention), PV-05 (consent text and fields), DG-06 (withdrawal/erasure procedure), DG-10 (security-log retention).
**Human inputs needed:** owner-approved notice and consent text, grievance contact, retention period; counsel review of the wording.
**Produces:** notice and consent text wiring, grievance contact on the form, a data inventory document `docs/handover/DATA-INVENTORY.md` (new file), consent-record tests, a withdrawal/erasure runbook entry draft.

## Role
You are a senior engineer adding the technical privacy hooks a lead-capture site needs, without making legal claims.

## Context
- Personal data collected: inquirer name, contact, message, optional preferred contact time (PV-05); consent record; operator account data. Lead data is operator-only and kept out of logs and public pages (`ARCHITECTURE.md`).
- Consent: clear affirmative action, no pre-ticked box, specific purpose, text version stored with timestamp and channel (`02-STANDARDS.md §S3`, Rule 3).
- Withdrawal must be as easy as consent and stop the processing it covered; the docs define no feature for it (DG-06): conservative handling is the operator-run erasure from `35` plus a grievance contact on the form.
- Retention is PV-04; backups keep seven daily copies (proposed), so erased data lingers until expiry.
- Breach readiness: audit logs must answer what, when, how many, which data (Rule 7; runbook in `71`).
- The owner's counsel reviews the wording: this suite builds hooks only. The price excludes full legal and tax compliance certification (`SCOPE.md`).
- Processors: the client's hosting and database provider, private export storage, alert channel; none else.

## Task
(1) Wire the approved `INQUIRY_CONSENT_TEXT`, version identifier and grievance contact into the inquiry form; (2) verify the consent record stores purpose, version, timestamp, channel and inquiry ID; (3) show on the form how to withdraw or exercise rights, pointing to the grievance contact; (4) write `docs/handover/DATA-INVENTORY.md` listing each personal data field, purpose, location, who sees it, retention, and processors, from the final code; (5) draft in the report the withdrawal/erasure runbook entry; (6) add tests that prove consent and inventory facts match the schema.

## Process
1. **Explore (read-only):** read attached docs, `22` code, schema, `35` scripts.
2. **Plan:** at most 6 bullets. Ask if notice text is unapproved.
3. **Tests first:** failing tests: `PV-S2 form shows an unticked consent checkbox and the approved text`; `PV-F3-F no consent creates no lead`; consent record stores text version, timestamp and channel; no personal data field exists in the schema that is missing from the inventory (test reads the schema and the inventory table); the form shows the grievance contact.
4. **Implement** the smallest change.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: text strings come from the approved config, not from code literals.
- Standards for this stage: `02-STANDARDS.md §S3` (notice, consent, rights, retention, backups, breach readiness, minors gate), `§S1` (no personal data in logs).
- Do not build: a cookie banner, tracking, analytics, a public account or "my data" page, automated profiling, marketing consent, third-party processors, claims of DPDP compliance in any text.
- No new dependency.
- Never edit, skip or loosen an existing test.
- Do not write legal text yourself; use only owner-approved text. If none exists, stop.
- Use synthetic inquiries only.

## Acceptance (done means)
- [ ] Consent text, version, grievance contact and unticked box are present and tested
- [ ] `docs/handover/DATA-INVENTORY.md` matches the schema (test passes)
- [ ] Withdrawal and erasure runbook draft included in the report
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S3 consent record, S3 rights path, S1 no personal data in logs
- [ ] No claim of legal compliance in any file
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, stop and report.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (PV-S2 part, PV-F3-F), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: consent text and its source, inventory completeness, counsel review items. Propose `feat(privacy): wire consent notice and add data inventory` and a PR description with a privacy impact line.

## Stop and ask if
Consent or notice text is not approved; the form would collect a minor's data; PV-04 retention is open; a user-facing rights page is requested (change request via `91`).
