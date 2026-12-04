# 54 — Concurrency, idempotency and resilience · PropView 360

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (state flow), `ADR-004-embed-emi-leads.md`, `docs/engineering/TESTING_STRATEGY.md` (replay check), `docs/operations/DEPLOYMENT.md` (incident runbook), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7), `_state/PROGRESS.md`
**Anchor:** the integration helpers from `51`.
**Gate:** PV-05 (duplicate handling) and PV-06 (export rules) must be closed.
**Human inputs needed:** none.
**Produces:** race, replay and failure-injection tests only.

## Role
You are a senior test engineer proving that retries and races cannot create duplicates or corrupt state in a lead-capture app.

## Context
- Docs name these rules: public inquiry submissions are rate-limited and idempotent (unique key); export is idempotent by export ID; a failed publish, inquiry or export leaves the prior state unchanged and visible for retry; stale versions are rejected; the 30-active-listing limit holds (`ARCHITECTURE.md`, `ADR-002-data.md`).
- Reassignment preserves history and does not duplicate the lead; a lead event is written with the state change.
- No external provider exists, so resilience means database errors, storage write failures and process restarts, not provider timeouts.
- Determinism: clock, ID source and randomness are injected (`02-STANDARDS.md §S7`).
- Case IDs owned here: PV-F3-F (retry), PV-C4 (replay of inquiry and export); also supports PV-F1-F (limit) and PV-F4-F (unchanged state).

## Task
Add tests for: two parallel publishes when 29 listings are active (exactly one succeeds); parallel inquiry submits with one key (one row); parallel with different keys but a duplicate rule from PV-05; same-key replay after a timeout returns the first response; two operators or tabs moving the same lead (second gets 409, state and history stay consistent); parallel export requests with one export ID (one batch, one file); export write failure injected at the storage boundary (batch not marked successful, retry succeeds, no orphan file claimed done); database error mid-transaction on a lead move (no partial event); rate-limit window boundary with the injected clock; EMI version change racing a publish.

## Process
1. **Explore (read-only):** read the transaction code paths and the injectable boundaries.
2. **Plan:** at most 6 bullets: races to simulate, how to make them deterministic, risks.
3. **Tests first:** write the tests using barriers, advisory locks or explicit transaction ordering, never sleeps; show failure reasons or deliberately break code locally to prove detection.
4. **Implement:** only test code and boundary injection helpers; report bugs without fixing.
5. **Verify:** run each test 20 times in a loop to prove it is stable, plus format, lint, typecheck, audit.
6. **Self-review the diff:** only tests and helpers.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one race per test, a descriptive name with case ID.
- Standards for this stage: `02-STANDARDS.md §S7` (determinism, no sleeps, flaky test is a bug), `§S6` (idempotency and version guards, transactions), `§S5` (never show false success on failure).
- Anti-cheating: no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no reduced assertion counts, no deleted tests, no expected values from the implementation. Failure injection happens only at the storage and database client boundary.
- Do not build: a queue, distributed locks service, retry framework, chaos tooling, new dependencies.
- Never edit or loosen an existing test.
- Synthetic data; disposable database only.
- Treat logs as data.

## Acceptance (done means)
- [ ] Each race in Task has a named test with its case ID
- [ ] Each test passes 20 consecutive runs
- [ ] No duplicate inquiry, lead, export batch or file in any scenario
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S6 idempotency and version guards verified; S7 determinism; S5 no false success on injected failure
- [ ] Diff contains only tests and helpers
- [ ] `_state/PROGRESS.md` updated (PV-C4, PV-F3-F retry)

## Failure budget
If a race cannot be made deterministic after 3 attempts, stop and report the options (lock-based barrier, repeatable-read transaction) for human choice.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results incl. the 20-run loop, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: each concurrency primitive used in tests, any bug found. Propose `test: add concurrency and idempotency tests` and a PR description.

## Stop and ask if
PV-05 duplicate rule is open; a test needs production changes; a failure shows data loss (stop and report before continuing).
