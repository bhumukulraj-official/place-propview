# 50 — Unit test gap pass · PropView 360

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `33`, `35` done and green; coverage tooling configured in `12`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (state rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7), `_state/PROGRESS.md`
**Anchor:** the existing unit tests written in `20`–`23`.
**Gate:** PV-03 (hand-calculated fixtures for EMI), PV-04 (transition table).
**Human inputs needed:** finance-reviewer fixtures for EMI if not already supplied.
**Produces:** additional unit tests only. No product code changes (a bug found is reported, then fixed through `90-bugfix.md`).

## Role
You are a senior test engineer finding untested domain logic in a Next.js listing, EMI and lead app.

## Context
- Pure domain modules to cover: embed URL validator, listing field validator, `canPublish`, listing transition table, active-listing limit rule, `calculateEmi`, EMI input validators, inquiry validator and consent builder, idempotency and version helpers, `nextLeadState`, `canAssign`, CSV renderer and escaper, retention selector.
- State machines: listing `draft → published → unpublished` (re-publish allowed per DG-13); inquiry `new → contacted → qualified_or_closed` with reopen only with a reason (`PILOT_SPEC.md`).
- EMI expected values must come from the hand-calculated fixtures (`TESTING_STRATEGY.md` "Hand-calculate EMI for at least one fixture").
- Case IDs owned here: PV-C1 (every transition), PV-C3 (EMI boundaries).
- Money is integer minor units; timestamps UTC; clock and ID source injected.
- Domain code must run without I/O, so these tests are fast.

## Task
Run the coverage report, list the uncovered branches in the modules above, and add unit tests that prove behaviour: every legal and every illegal listing and lead transition (table-driven, property-based if the stack supports it), embed URL edge cases (case differences in host, trailing dots, userinfo, non-default ports, encoded path traversal, `javascript:` and `data:` schemes), EMI boundaries (zero down payment, min and max rate and tenure, rounding half cases, very large price), inquiry field bounds, CSV escaping for each trigger character, version and idempotency helpers.

## Process
1. **Explore (read-only):** read the modules, existing tests and the coverage report.
2. **Plan:** at most 6 bullets: gaps found, tests to add, expected risks.
3. **Tests first:** add the tests. A test that passes immediately must be shown to detect a real fault by briefly (locally, not committed) breaking the code, or by explaining why it cannot.
4. **Implement:** nothing in product code. If a test fails because of a bug, stop and report it.
5. **Verify:** run format, lint, typecheck, full unit suite, coverage.
6. **Self-review the diff:** only test files and fixtures changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: arrange–act–assert, one idea per test, small fixture builders, test names with behaviour plus case ID.
- Standards for this stage: `02-STANDARDS.md §S7` (test pyramid, determinism, state-machine completeness, coverage as a diagnostic), `§S6` (money and time rules).
- Anti-cheating: no expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details. Failure messages must be readable.
- Do not build: new features, refactors, new dependencies.
- Never edit or loosen an existing test; add only.
- Do not change protected files.
- Synthetic data only.

## Acceptance (done means)
- [ ] Every domain branch listed in Task is exercised or has a recorded reason
- [ ] PV-C1 and PV-C3 are covered by named unit tests
- [ ] Tests added are unit level only and fast
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S7 determinism (no real clock, no random IDs), S6 no float money in expectations
- [ ] Diff contains only tests and fixtures
- [ ] `_state/PROGRESS.md` updated with the case IDs covered

## Failure budget
If a new test fails after 3 attempts to understand it, stop and report as a suspected bug; do not change the test or the code.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results incl. coverage numbers, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: new tests and any suspected bug. Propose `test: add unit tests for domain gaps` and a PR description.

## Stop and ask if
A fixture value is missing; a test needs production code changes; a transition in the docs is ambiguous (PV-04).
