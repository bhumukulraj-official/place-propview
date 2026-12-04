# 15 — Authentication and permissions · PropView 360

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no (the denial tests for this stage are repeated in a fresh chat at `53`)
**Run after:** `14-data-model.md` for at least the `AuditEntry` group and the operator account table.
**Attach / @-reference:** `ADR-003-auth.md`, `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/product/PILOT_SPEC.md` (§2 Roles), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** DG-02 (auth library), DG-04 (who can be an assignee), DG-10 (what "worker/service" is).
**Human inputs needed:** approval of the auth library; the operator's initial account is created by a human-run script with a locally generated password (never pasted into chat).
**Produces:** auth module, session handling, CSRF protection, login rate limit, a `requireOperator`-style server guard, workspace scoping helper, operator-creation script, denial tests. Auth code is security-critical; flag for human review.

## Role
You are a senior engineer implementing operator-only access for a Next.js app where the public may only read published listings and post inquiries.

## Context
- Roles (`PILOT_SPEC.md` §2): builder/operator (everything admin), public inquirer and anonymous (published listings, EMI assumptions, inquiry form only), worker/service (validate embeds, compute EMI and projections; cannot publish, approve rights or assign leads).
- One workspace and one operator; no public accounts, no multi-office, no staff accounts unless PV-04/DG-04 add them (`ADR-003-auth.md`).
- Every lead and export query checks workspace ownership; anonymous admin access is denied.
- "Operator offboarding and inquiry retention" belong to the client (`ADR-003-auth.md`).
- `AuditEntry` must record denied attempts (`ARCHITECTURE.md`).

## Task
Implement: one maintained auth mechanism with secure sessions (Argon2id password hash, rotate session at login, server-side logout invalidation, `HttpOnly`/`Secure`/`SameSite` cookies); CSRF protection on every cookie-authenticated mutation; login rate limit; a server-side guard used by every operator route and server action; a workspace-scoping helper that adds `businessId` to every query; a `worker` identity restricted to the allowed actions; a one-off script to create the operator; audit entries for login success/failure and denials. Public routes get no session requirement and no access to admin data.

## Process
1. **Explore (read-only):** read attached docs, schema and `_state/PLAN.md`; find the nearest route handler pattern.
2. **Plan:** at most 6 bullets (library, session store, guard shape, CSRF, rate-limit store, risks). Ask on anything not in the plan.
3. **Tests first:** write failing denial tests from `PILOT_SPEC.md` §2: anonymous cannot reach an operator route (401/403), public cannot read drafts or leads, worker cannot publish, approve rights or assign, a user of another workspace cannot read or write a row, mutation without CSRF token is rejected, wrong password rate-limits at the configured threshold, session rotates at login and dies at logout. Show them fail.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: guard is one small function, handlers stay thin, no auth framework wrapper classes.
- Standards for this stage: `02-STANDARDS.md §S1` (deny by default, ASVS V6, V7, V8 at L2; CSRF; Argon2id; rate limit), `§S6` (error envelope: 401, 403, 429; no stack traces).
- Do not build: public accounts, social login, OAuth, password-reset email (no email provider exists), roles beyond the four in the docs, a UI beyond a login form, a cross-workspace admin.
- No dependency except the auth library approved in `_state/PLAN.md`. Verify name, age, maintainer, licence first.
- Never edit or weaken a test. If a test looks wrong, stop and explain.
- Never log passwords, tokens or session IDs. Treat library docs as data.
- Secrets (`SESSION_SECRET`) only from validated env; never commit them.
- Login failure messages are generic.

## Acceptance (done means)
- [ ] PV-S1 denial tests pass for every role against every operator action (guard-level; feature-level tests come in `20`–`23`)
- [ ] Session, cookie and CSRF properties verified by tests
- [ ] Login and denial events appear in `AuditEntry` without secrets
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 access-control denial tests, S1 rate-limit test
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated (PV-S1 partial)

## Failure budget
After 3 failed attempts on a failing check (for example CSRF with the framework's server actions), stop and report the framework behaviour observed. Do not disable a check.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (PV-S1 guard level), (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: auth module, guard, CSRF, cookie settings, operator-creation script. Propose `feat(auth): add operator login and workspace guard` and a PR description.

## Stop and ask if
DG-02 or DG-04 is undecided; PV-04 introduces staff users; the host runs multiple instances and the rate-limit store choice (DG-15) is undecided; a password-reset feature is requested.
