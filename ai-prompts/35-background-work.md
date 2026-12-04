# 35 — Retention and erasure jobs · PropView 360

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`, `23-feature-F4.md`, `33-files-and-storage.md`.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (backups, retention, monitoring), `ADR-002-data.md`, `docs/product/PILOT_SPEC.md` (PV-04), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S5, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example in `_state/PROGRESS.md` for module style.
**Gate:** PV-04 (retention), DG-06 (erasure procedure), DG-10 (is any scheduled job approved, security-log retention).
**Human inputs needed:** approved `LEAD_RETENTION_DAYS` and what happens at expiry (delete or anonymise); the way the owner will run the job (hosting cron or manual).
**Produces:** retention job as an idempotent script, an operator-run erasure script, tests, audit entries, runbook text for `71`.

## Role
You are a senior engineer implementing retention and erasure as small, safe, auditable one-off scripts for a lead database.

## Context
- "Worker/service" in the docs is a permission role, not a process; no queue or scheduler is defined (`PILOT_SPEC.md` §2, `ARCHITECTURE.md`). Admin tasks are one-off scripts, not endpoints (`02-STANDARDS.md §S5`).
- Retention of listing, inquiry, lead and export data needs written agreement (PV-04, `DEPLOYMENT.md` backups section); no auto-deletion before approval.
- Backups proposed: daily encrypted copies, seven daily copies; erased data persists in backups until they expire (document it).
- `LeadEvent` and `AuditEntry` must keep evidence without contact data after erasure.
- Exported CSV files in private storage also hold personal data and need retention.
- `ExportBatch` rows are unique by export number; erasure must not break history integrity.

## Task
Implement (1) `retainLeads(now, retentionDays)` pure selection function and a script that deletes or anonymises expired inquiries per PV-04 (default if undecided: do nothing and print what would change, dry-run only); (2) an `eraseInquiries` operator script that, given an inquiry or contact identifier supplied on the command line, anonymises or deletes the person's inquiries, replaces contact data in snapshots, keeps `LeadEvent` ordering, and writes an `AuditEntry` without contact data; (3) a retention rule for old export files; (4) dry-run mode by default and an explicit `--apply` flag; (5) structured log lines with counts only.

## Process
1. **Explore (read-only):** read attached docs, schema, the `22`/`23`/`33` modules.
2. **Plan:** at most 6 bullets. Stop and ask if PV-04 or DG-06 is open.
3. **Tests first:** failing tests with an injected clock: `PV-S2 expired inquiries are removed or anonymised and unexpired ones are untouched`; dry run changes nothing; running twice is idempotent; erasure removes contact fields from `Inquiry`, `listingSnapshot` and exports metadata; audit entry contains no contact data; `LeadEvent` rows remain consistent; the script refuses to run against a database whose name is not marked disposable unless `--apply` and an explicit environment confirmation are given. Show failure reasons.
4. **Implement** the smallest scripts.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: selection logic is a pure function; scripts are thin; counts only in logs.
- Standards for this stage: `02-STANDARDS.md §S3` (retention schedule, erasure on request, backups documented), `§S5` (admin tasks as scripts, structured logs), `§S6` (transactions, idempotent re-run), `§S7` (injected clock, no sleeps).
- Do not build: a scheduler service, queue, public erasure or withdrawal page, automatic deletion before PV-04 approval, bulk delete of listings, data export for the inquirer unless the owner approves it by change request.
- No new dependency.
- Never edit, skip or loosen an existing test.
- Do not run `--apply` against any non-disposable database; production runs are human-only.
- Use synthetic data only.
- Never print contact data to the console or logs.

## Acceptance (done means)
- [ ] PV-S2 retention and erasure tests pass at unit and integration levels
- [ ] Dry run is the default; `--apply` is explicit; second run is a no-op
- [ ] Audit entries and logs contain counts and IDs only
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S3 retention and erasure verified, S5 one-off script, S7 deterministic clock
- [ ] Runbook text for `71` is drafted in the report (not a docs edit)
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a check fails after 3 focused attempts (for example referential integrity on erasure), stop and report options for the human to choose.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (PV-S2 part), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: the selection function, the apply guard, what is erased versus kept. Propose `feat(retention): add dry-run retention and erasure scripts` and a PR description with a privacy impact line.

## Stop and ask if
PV-04 retention is not approved; DG-06 is undecided; counsel wants a different erasure vs anonymisation; the owner wants a scheduler or a public withdrawal page (change request via `91`).
