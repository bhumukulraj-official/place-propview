# 23 — Feature F4: Lead board and assignment · PropView 360

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md` (inquiries exist); `LeadEvent` schema from `14`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F4, state rules), `ADR-003-auth.md`, `ADR-004-embed-emi-leads.md`, `docs/engineering/TESTING_STRATEGY.md` (PV-F4, lead checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example in `_state/PROGRESS.md`.
**Gate:** PV-04 (statuses, assignment, reassignment, reopen, retention), DG-04 (assignees), DG-08 (`Lead` vs `Inquiry`, shape of `qualified_or_closed`).
**Human inputs needed:** approved status list and transition table, assignee rule, reopen reason rule.
**Produces:** lead state machine, board screen, assign/status/note actions, `LeadEvent` history, audit entries, tests. CSV export is in `33`.

## Role
You are a senior engineer building an operator-only lead board with status flow, assignment history and safe concurrency.

## Context
- Actor builder/operator; input inquiry status, assignee, note (`PILOT_SPEC.md` §F4). Output: `Lead` in the approved status flow with assignment history (modelled as `Inquiry.status` + `LeadEvent`, per DG-08).
- States: `new → contacted → qualified_or_closed`; reassignment preserves history and does not duplicate the lead; closed leads reopen only with a reason (PV-04).
- Validation: only configured statuses and transitions and in-workspace assignees.
- Empty state: a status column with no leads is a true empty column. Error state: invalid transition or assignee leaves the prior state unchanged and retryable.
- Permission failure: public and inquirer cannot view, assign or export; cross-workspace lead access is denied (`ADR-003-auth.md`).
- Stale versions are rejected (409); every change appends a `LeadEvent` with actor, action, from/to state, assignee, reason, timestamp, and an `AuditEntry` with contact data redacted.
- The board shows private contact data to the operator only, never in URLs, logs or audit values.

## Task
Implement pure functions `nextLeadState(current, action, reason?)` and `canAssign(assignee, workspace)`, then server actions for move, assign, reassign, reopen and note, a board screen grouped by status with a button-based status change (no drag-only interaction), pagination caps, and the `LeadEvent` append in the same transaction as the state change. Counts and lists come from the database with indexes on status and `businessId`.

## Process
1. **Explore (read-only):** read attached docs, the F1 anchor, the `22` inquiry module and `_state/PLAN.md`.
2. **Plan:** at most 6 bullets. Stop and ask if PV-04 or DG-08 is open.
3. **Tests first:** failing tests: `PV-F4-P moves a lead new → contacted → qualified_or_closed with history`; `PV-F4-P assigns and reassigns without duplicating the lead and preserves history`; `PV-F4-F rejects an invalid transition and leaves state unchanged`; `PV-F4-F rejects an assignee from another workspace`; `PV-F4-F reopen requires a reason`; `PV-C1` every legal and illegal inquiry transition (property-based if the stack supports it); stale version returns 409; `PV-S1 public, inquirer and another workspace cannot view or change leads`; `PV-S2 board payloads and logs expose contact data only to the operator view`. Show failure reasons.
4. **Implement** the smallest change; follow the F1 anchor.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1; names `lead`, `leadEvent`, `assignee`; transition rules as a plain table or function.
- Standards for this stage: `02-STANDARDS.md §S1` (server-side role and workspace checks on every mutation, redaction), `§S4` (status as a word, button-based move, keyboard use, mobile-readable board), `§S6` (version guard, transaction for state change plus event, pagination cap), `§S7` (state-machine tests).
- Do not build: CRM sync, email/SMS/WhatsApp follow-up, scoring, automation rules, SLAs, staff accounts beyond what PV-04 approves, a public lead view, drag-and-drop as the only path, export (that is `33`).
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Notes are stored and rendered as text only.
- Use synthetic leads in tests and seeds.

## Acceptance (done means)
- [ ] PV-F4-P and PV-F4-F (board and assignment parts) pass; PV-C1 inquiry transitions pass; PV-S1 and PV-S2 lead-side tests pass
- [ ] Tests: unit (transition, assignee rules), integration (actions with real PostgreSQL, 409, denial)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S1 denial matrix on lead actions, S4 keyboard move without drag, S6 transaction test (event written with state change)
- [ ] Every state change has a `LeadEvent`
- [ ] Diff contains only F4 board work
- [ ] `_state/PROGRESS.md` updated; F4 export remains for `33`

## Failure budget
If the same check fails after 3 focused attempts, stop and report. Do not weaken a test or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: transition table, assignee check, transaction boundaries, redaction. Propose `feat(leads): add lead board with status and assignment history` and a PR description.

## Stop and ask if
PV-04, DG-04 or DG-08 is open; reopen or retention rules are unclear; staff users or notifications are requested; a status outside the approved list is needed.
