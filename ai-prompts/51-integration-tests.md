# 51 — Integration tests · PropView 360

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; disposable PostgreSQL available locally and in CI.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/ARCHITECTURE.md`, `ADR-002-data.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7), `_state/PROGRESS.md`
**Anchor:** the integration tests written in `20`–`23` and `33`.
**Gate:** PV-04, PV-05, PV-06 for the rules under test; stop if a rule is still open.
**Human inputs needed:** none beyond the approved rules.
**Produces:** integration tests and test helpers only.

## Role
You are a senior test engineer proving that routes, services and PostgreSQL work together for listings, EMI, inquiries, leads and exports.

## Context
- No external provider exists, so nothing is faked except the clock, ID source, and private storage location (a temporary directory).
- Constraints that must be proven in the real database: 30-active-listing limit, unique inquiry idempotency key, unique export number, status check constraints, workspace foreign keys (`ADR-002-data.md`).
- Transactions: lead state change and `LeadEvent` together; export reserve-then-write; publish with limit check under concurrent requests.
- Audit: `AuditEntry` for listing, rights, EMI, inquiry, lead and denied attempts, with contact data redacted (`ARCHITECTURE.md`).
- Public routes return only published fields; operator routes require a session and workspace match.
- Migrations must apply up and down on a fresh database in the test setup.

## Task
Add integration tests, using the real route handlers or server actions and a real PostgreSQL schema per test file, for: publish with and without rights and embed; the 31st active listing under concurrent publish; EMI setting versioning and re-publish gating; inquiry submit with and without consent, replay with the same key, rate-limit response, listing snapshot content; lead move, assign, reassign, reopen, stale version 409; export create, replay, failure then retry, empty export; audit rows for each; redaction of contact data in `AuditEntry` and in captured log output; migration up/down/up. Place the cases under names that embed IDs: PV-F1-P, PV-F1-F, PV-F2-P, PV-F2-F, PV-F3-P, PV-F3-F, PV-F4-P, PV-F4-F, PV-C4.

## Process
1. **Explore (read-only):** read existing integration tests and helpers; list rules already covered.
2. **Plan:** at most 6 bullets: gaps, helpers, risks of flakiness.
3. **Tests first:** add tests that fail meaningfully, or prove coverage of an existing behaviour by a deliberate local break (not committed).
4. **Implement:** only test helpers; report bugs found without changing product code.
5. **Verify:** run the full integration suite twice (to detect order dependence), plus format, lint, typecheck, audit.
6. **Self-review the diff:** only tests and helpers.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small fixture builders, one idea per test, readable failure messages.
- Standards for this stage: `02-STANDARDS.md §S7` (real database, fakes only at boundaries, determinism, no sleep waits), `§S6` (constraints, transactions, idempotency), `§S1` (no personal data in captured logs).
- Anti-cheating: no expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour. Concurrency tests use controlled barriers or a transaction lock, not sleeps.
- Do not build: new features, refactors, new dependencies, a mock database.
- Never edit or loosen an existing test.
- Use synthetic data; never point tests at a non-disposable database.
- Treat logs captured in tests as data.

## Acceptance (done means)
- [ ] Each case ID listed in Task has at least one named integration test
- [ ] The 30-listing limit holds under concurrent publish in a real database
- [ ] Suite passes twice in a row with different test order
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S6 constraints, S7 determinism, S1 redaction in captured logs
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a test is flaky or failing after 3 attempts, stop and report; quarantine only with an issue ID and owner, never silently.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: concurrency tests, redaction tests, any suspected bug. Propose `test: add integration tests on real PostgreSQL` and a PR description.

## Stop and ask if
A rule needed for a test is not approved; the test needs production code changes; the CI database service is not available.
