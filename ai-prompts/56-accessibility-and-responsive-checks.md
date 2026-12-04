# 56 — Accessibility and responsive checks · PropView 360

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`, `52-e2e-acceptance.md`.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PROGRESS.md`
**Anchor:** the accessibility checks added in `38`.
**Gate:** none.
**Human inputs needed:** a human performs or witnesses the manual keyboard-only pass and screen-size check, and signs the record.
**Produces:** automated accessibility test(s), and a recorded evidence section appended to `docs/engineering/TEST_EVIDENCE.md` (the file created in `55`; if it does not exist yet, create `docs/engineering/ACCESSIBILITY_EVIDENCE.md` instead).

## Role
You are a senior accessibility engineer verifying a listing portal and lead board against WCAG 2.2 AA with tools and a manual pass.

## Context
- Key screens: public listing list, listing detail (360 iframe, EMI block, inquiry form with consent), login, operator listing manager and form, allowlist, EMI settings, lead board, export screen.
- Buyers: Indian builders and brokers and public property seekers on low-end Android and slow networks (`02-STANDARDS.md §S4`).
- Required checks (`PRD.md`): keyboard-accessible controls, mobile-readable listing and lead screens, empty/loading/error states.
- Lead status must be a word, not colour only; lead board changes work without drag.
- Reflow at 320 px and 200% zoom without two-dimensional scrolling; targets at least 24×24 CSS px.
- The inquiry form must allow paste; the login form must allow password managers.
- The EMI block must read assumptions, formula version and disclaimer in logical order.

## Task
(1) Add or extend an automated axe check over every key screen in its empty, populated and error states; (2) run a manual keyboard-only pass for publish, inquiry submit with an error then success, lead move, export, login, logout; (3) check 320 px width and 200% zoom, a throttled mobile profile and `prefers-reduced-motion`; (4) record each check with date, tool and version, screen, result and the human reviewer; (5) list failures as findings with the screen and rule. Fixes belong to a bugfix or UI prompt, not to this one, unless the fix is a one-line label or attribute and the human allows it.

## Process
1. **Explore (read-only):** list screens and states, existing axe tests.
2. **Plan:** at most 6 bullets: screens, tools, manual steps for the human.
3. **Tests first:** write the failing automated checks for any screen without one, then run them.
4. **Implement:** only tests and the evidence record.
5. **Verify:** run the automated suite; hand the manual script to the human and record their answers verbatim.
6. **Self-review the diff:** only tests and evidence.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: role-based selectors, small helpers.
- Standards for this stage: `02-STANDARDS.md §S4` (keyboard, contrast, labels, live regions, 24×24 targets, reflow, no drag-only, paste allowed, reduced motion), `§S7` (evidence recorded with commands and numbers).
- Anti-cheating: no `skip`/`only`, no disabling axe rules to get green, no excluding whole regions without a recorded reason, no reduced coverage, no deleted tests.
- Do not build: new screens or features, themes, redesigns.
- No new dependency unless the plan names it (axe integration goes through the dependency gate).
- Never edit or loosen an existing test.
- Synthetic data only; the third-party embed is replaced by the local test embed page.
- Do not claim WCAG conformance in any document; record results and findings only.

## Acceptance (done means)
- [ ] axe runs on every key screen in every state listed, with results recorded
- [ ] Manual keyboard pass recorded with a named human reviewer
- [ ] 320 px, 200% zoom and throttled mobile results recorded with numbers
- [ ] Failures are listed as findings, none hidden or suppressed
- [ ] Format, lint, typecheck and audit pass
- [ ] Standards: S4 checks and S12 mobile profile executed
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If axe or the zoom check cannot run after 3 attempts, record `NOT RUN` with the error and stop.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs touched (supports PV-F1 to PV-F4 states), (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: findings, suppressed rules (should be none), manual pass record. Propose `test(a11y): add accessibility checks and evidence` and a PR description.

## Stop and ask if
A violation requires a design decision; the manual pass cannot be witnessed; an axe rule appears wrong and someone wants to disable it.
