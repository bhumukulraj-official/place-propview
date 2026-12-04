# 21 — Feature F2: Illustrative EMI · PropView 360

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md` done and its golden example approved; `EMISetting` schema from `14`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F2, state rules), `ADR-004-embed-emi-leads.md`, `docs/engineering/TESTING_STRATEGY.md` (PV-F2, EMI checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example listed in `_state/PROGRESS.md` (`20-feature-F1`).
**Gate:** PV-03 (formula, down-payment, rate and tenure ranges, rounding, disclaimer), DG-12 (exact maths), DG-13 (re-publish semantics).
**Human inputs needed:** a finance-reviewer-approved formula, ranges, rounding mode, disclaimer text, and at least one hand-calculated fixture with expected EMI.
**Produces:** EMI domain module, settings management for the operator, public EMI display, tests, audit entries.

## Role
You are a senior engineer implementing a versioned, disclosed, illustrative EMI calculation in a Next.js app.

## Context
- Actor: operator configures; worker computes; public views (`PILOT_SPEC.md` §F2).
- Input: listing price, down-payment assumption, annual interest rate, tenure, approved formula and rounding.
- Output: monthly EMI with principal, rate, tenure assumptions, formula version and the "not a loan offer" disclaimer.
- Validation: non-negative amounts, approved ranges and precision, formula, rounding and currency. No bank or eligibility call.
- Empty state: no valid price or EMI setting shows no EMI value and an operator configuration action. Error state: invalid input or formula failure shows no EMI, never a fabricated value.
- Permission failure: public and worker cannot change settings; cross-workspace config is denied.
- Versioning: EMI setting changes require a re-publish before public display; old inquiries keep the listing and EMI version shown at submission (`ARCHITECTURE.md` invariants).
- Money is integer minor units (`priceMinor`, INR).

## Task
Implement `calculateEmi(inputs, setting)` as a pure function returning `{ ok: true, emiMinor, assumptions, formulaVersion }` or `{ ok: false, reason }`, using the approved formula and rounding with exact arithmetic (integer minor units or an approved decimal approach; no binary float for money). Add `EMISetting` create/new-version/approve actions for the operator, linking `Listing.emiVersion` at publish time, a public EMI block on the listing page showing assumptions, formula version and disclaimer, and an empty state. When a new setting version is approved, published listings stop showing the new value until re-published (DG-13).

## Process
1. **Explore (read-only):** read attached docs, the F1 anchor and `_state/PLAN.md`.
2. **Plan:** at most 6 bullets. If PV-03 or DG-12 is open, stop and ask. Conservative reading if the formula is silent: stop; do not invent a formula.
3. **Tests first:** failing tests: `PV-F2-P produces the approved fixture EMI with assumptions and disclaimer`; hand-calculated fixture(s) from the finance reviewer (expected values come from the reviewer, not from running your code); `PV-C3` range, precision and rounding edge cases, including zero down payment, maximum tenure, minimum rate; `PV-F2-F shows no EMI for an invalid input or formula failure`; `PV-F2-F makes no outbound request`; `PV-F2-F denies public, worker and another workspace`; `PV-C1` re-publish gating after a version change; audit entry written.
4. **Implement** the smallest change; follow the F1 anchor.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1; domain names `emiSetting`, `formulaVersion`; the calculator is a pure function with no I/O.
- Standards for this stage: `02-STANDARDS.md §S6` (money as integer minor units, exact rounding, version guard 409), `§S1` (authorisation, no outbound call, text as text), `§S4` (disclaimer and assumptions readable, not colour-only), `§S7` (hand-calculated expected values, no values copied from the implementation).
- Do not build: lender or bank integration, eligibility, pre-approval, credit score, loan comparison, multiple formulas, amortisation schedule unless PV-03 requires it, financial-advice wording.
- Adding a decimal or maths dependency needs the plan or approval: name, link, age, licence, reason.
- Never edit, skip or loosen an existing test.
- The disclaimer text comes from PV-03, shown verbatim; do not write your own.
- Do not change protected files beyond those in *Produces*. Fixtures are synthetic.

## Acceptance (done means)
- [ ] PV-F2-P and PV-F2-F pass; PV-C3 boundary tests pass; PV-C1 re-publish cases pass
- [ ] Tests at unit (calculator, validators), integration (routes, roles, version change) levels
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards: S1 role denial, S6 no float money, S7 expected values trace to the reviewer's hand calculation
- [ ] No EMI value, only an empty state, whenever input or setting is invalid
- [ ] Diff contains only F2 work; no secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, or the code and the hand calculation disagree, stop. Report both numbers and your hypothesis. Never edit the expected value to match the code.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: the calculator, rounding, disclaimer text, re-publish gating, the fixtures and who approved them. Propose `feat(emi): add versioned illustrative EMI` and a PR description with case IDs and AI-assistance record.

## Stop and ask if
PV-03, DG-12 or DG-13 is open; no hand-calculated fixture exists; a lender, rate API or eligibility feature is requested; the formula needs floating-point to match the reviewer.
