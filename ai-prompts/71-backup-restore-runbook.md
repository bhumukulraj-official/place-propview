# 71 — Backup, restore and incident runbook · PropView 360

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`; staging database and private export storage exist with synthetic data.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (backups, monitoring, incident runbook), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S5), `_state/SPEC-LOCK.md`, `_state/STAGING-RECORD.md`
**Anchor:** none.
**Gate:** PV-04 (retention) and DG-06 (withdrawal/erasure) for the runbook sections that depend on them.
**Human inputs needed (human-only):** the client names the backup owner and the contact for incidents; a human witnesses the restore drill; provides the incident notification channel.
**Produces:** `docs/operations/RUNBOOK.md` (new), `docs/operations/RESTORE-DRILL.md` (new, with the drill record), backup scripts if the plan names them (protected).

## Role
You are a senior SRE-minded engineer writing a minimal, tested runbook for a small client who will run this app without you.

## Context
- Backups proposed (`DEPLOYMENT.md`): daily encrypted PostgreSQL and private export backups, seven daily copies, stored apart from production credentials; restore at least one isolated sample before M3 and after material schema changes. Recovery point and time are not sold as an SLA.
- The client builder/broker or technical contact owns database and export backups and retention.
- Incident runbook items (`DEPLOYMENT.md`): unsafe or unapproved embed (unpublish the listing, keep rights and allowlist evidence, owner correction, verify the iframe policy before republishing); incorrect EMI (unpublish or disable the EMI version, keep evidence, finance-reviewer correction, identify affected listings and inquiries); inquiry or lead exposure (revoke sessions and exports, stop public sharing, preserve sanitised evidence, notify the builder/broker); bad deploy or migration (stop writes, compare versions, roll back only if schema-compatible, otherwise forward-fix or restore with approval).
- Breach steps under the privacy standard: inform each affected person and the Data Protection Board without delay, detailed report within 72 hours; audit logs must answer what, when, how many, which data (`02-STANDARDS.md §S3`).
- Missing at handover and to be supplied: support contact, production URL, commands, health path, observability destination, recovery test results.

## Task
(1) Write `docs/operations/RUNBOOK.md`: backup schedule and verification, how to check backup age, restore procedure for the database and export files, the four incident procedures above with exact commands and screens, breach-intimation steps with a blank contact table, erasure-on-request procedure from `35`, operator account recovery (one-off script), secret rotation steps. (2) Perform a restore drill on staging into an isolated database: restore the latest backup, run the migration check, verify a representative listing, EMI, inquiry, lead and export, and record timings and results in `docs/operations/RESTORE-DRILL.md`. (3) Note that erased data persists in backups until they expire.

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, the staging record and the `35` scripts.
2. **Plan:** at most 6 bullets: runbook outline, drill steps, human witness steps.
3. **Tests first:** not applicable for docs; instead write the restore check as a script that fails if row counts or constraints differ between source and restored sample.
4. **Implement:** write the runbook and run the drill against synthetic data only.
5. **Verify:** each runbook command was executed on staging or marked "not executed" with the reason.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: numbered steps, exact commands, no marketing words.
- Standards for this stage: `02-STANDARDS.md §S5` (backups encrypted, restore drilled and recorded, rollback), `§S3` (breach readiness, retention, erasure, backups documented).
- Do not build: monitoring platforms, paging systems, SLAs, production backups, automated failover.
- No new dependency.
- Never edit or loosen an existing test.
- Do not restore into a non-disposable database. Production is human-only.
- Do not state legal deadlines as legal advice; mark notification steps "confirm with counsel".
- Never put real contacts, secrets or inquiry data in the docs.

## Acceptance (done means)
- [ ] `RUNBOOK.md` covers backup, restore, four incidents, breach steps, erasure, account recovery, secret rotation
- [ ] Restore drill executed on staging and recorded with date, backup age, steps, duration, verification results and the human witness (PV-S3 evidence)
- [ ] Every command in the runbook is marked "executed" or "not executed, reason"
- [ ] Format, lint, typecheck, tests and audit pass for any script added
- [ ] Standards: S5 drill recorded, S3 breach and erasure steps present
- [ ] Diff contains only runbook, drill record and plan-named scripts
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the restore fails after 3 attempts, stop and record the failure and logs (sanitised) in the drill file; do not claim success.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (PV-S3 part), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: restore results, breach wording for counsel. Propose `docs: add runbook and restore drill record` and a PR description.

## Stop and ask if
No backup exists to restore; the drill would touch production; retention is undecided and affects the procedure; the client has not named a backup owner.
