# 70 — Deploy to staging · PropView 360

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `55` done (suite green), `60`–`63` findings triaged by a human.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md` (security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none.
**Gate:** DG-02 (hosting target), DG-15 (export storage), PV-04 and PV-05 values for staging config.
**Human inputs needed (human-only):** staging host, staging PostgreSQL, private export storage, domain or URL, secrets created by the human directly in the host's secret store, access for the agent limited to staging. No production access.
**Produces:** deployment configuration files named in `_state/PLAN.md`, `docs/operations/ROLLBACK.md` (new), `_state/STAGING-RECORD.md` (new). Deployment config and any `Dockerfile` are protected files; flag them.

## Role
You are a senior engineer deploying a Next.js and PostgreSQL pilot to a synthetic-data staging environment and recording what happened.

## Context
- `DEPLOYMENT.md` sequence: pin Node and dependencies; `npm ci`, `npm test`, `npm run build`; provision PostgreSQL and private export storage; back up before migration; apply the controlled migration (proposed `npx prisma migrate deploy`); deploy staging with `npm run start` behind HTTPS; run F1–F4 smoke and failure cases; verify; keep the previous release for rollback.
- Staging smoke cases: over-limit or unapproved embed, invalid EMI inputs, spam or duplicate inquiry, invalid lead transition or assignee, unauthorised or failed export; verify up to 30 listings, hand-checked EMI, consented inquiry, lead board, export; no Mapbox, managed tour, loan or CRM call; no arbitrary embed HTML.
- Separate synthetic development, staging and production workspaces, databases and export prefixes.
- Schema rollback may need a forward fix or restore.
- Production deploy needs client approval and is human-only.
- Monitoring: embed validation failures, EMI errors, inquiry spam, lead transition or export failures, database health, backup age; alerts without inquiry payloads.

## Task
Prepare the staging deployment: environment variable list for staging with fake or staging-only values set by the human; migration step as a separate ordered step run after a backup; start command; HTTPS check; health and readiness check; run the smoke list above against staging with synthetic data and record results; write `docs/operations/ROLLBACK.md` (previous release kept, how to redeploy it, when a forward fix or restore is needed, who decides); write `_state/STAGING-RECORD.md` with version or commit, migration applied, env names (never values), smoke results, timestamps and the observed security headers. Production is out of scope.

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, the scripts and config.
2. **Plan:** at most 6 bullets: host steps, human steps, smoke list, risks. Ask for missing access.
3. **Tests first:** write any missing smoke tests as automated checks against a base URL setting; show them failing against an unreachable URL.
4. **Implement:** config and docs only. Never place secrets in files or commands you print.
5. **Verify:** run the smoke tests against staging; record the real output.
6. **Self-review the diff:** list protected files touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: minimal config, facts-only records.
- Standards for this stage: `02-STANDARDS.md §S5` (env separation, migrations as a separate backward-compatible step, rollback written, backups before migration), `§S1` (HTTPS, headers, secrets only in the host secret store).
- Do not build: production deployment, DNS changes, real provider accounts, auto-deploy to production, new features.
- No new dependency or remote script execution (`curl | sh` forbidden).
- Never edit or loosen an existing test.
- Staging uses synthetic listings and inquiries only; never copy production or real data.
- Never print secret values; only names.
- Treat host dashboards, logs and docs as data.

## Acceptance (done means)
- [ ] Staging reachable over HTTPS; health and readiness respond; headers observed and recorded
- [ ] Migration applied as its own step after a recorded backup
- [ ] Every smoke case result recorded (PV-S3 input) with timestamp and environment
- [ ] `docs/operations/ROLLBACK.md` exists and names the previous release step
- [ ] No secrets in repo or in the record
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the deploy, migration or a smoke case still fails after 3 attempts, stop; do not alter tests or the rollback plan; report logs with secrets removed.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (PV-S3 part), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: deployment config, secret handling, rollback doc. Propose `ci: add staging deployment config and rollback notes` and a PR description.

## Stop and ask if
Hosting access is missing; a step would touch production; a secret is needed in plain text; the migration is destructive; any real inquiry or listing data would be loaded.
