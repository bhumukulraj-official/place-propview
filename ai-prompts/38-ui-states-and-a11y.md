# 38 — UI states and accessibility · PropView 360

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23` and `33` are done.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `docs/product/PILOT_SPEC.md` (empty/error states per feature), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PLAN.md`
**Anchor:** the F1 golden example screens in `_state/PROGRESS.md`.
**Gate:** PV-01 (field labels), PV-03 (disclaimer text), PV-05 (consent text and field labels). Copy comes from the owner-approved text, not invented.
**Human inputs needed:** approved UI copy for disclaimers, consent, empty and error messages; a phone or throttled-mobile profile to check on.
**Produces:** consistent loading, empty, error and permission states across all screens; form accessibility fixes; responsive fixes; tests.

## Role
You are a senior front-end engineer making every screen of a Next.js real-estate portal usable on a low-end phone and with a keyboard.

## Context
- Screens: operator listing manager, allowlist, EMI settings, lead board, export; public listing list, listing detail with 360 iframe and EMI block, inquiry form (`ARCHITECTURE.md` modules).
- Required states (`PRD.md`): empty, loading, error, keyboard-accessible controls, mobile-readable listing and lead screens.
- Documented empty states: no listings shows an empty catalog and a create action; no EMI settings shows no value and a configuration action; no inquiries shows a true empty board; empty status column; empty export (`PILOT_SPEC.md`).
- Documented error states: unapproved embed or limit exceeded (retryable), invalid EMI input (no value), invalid or rate-limited inquiry (safe retry message), invalid transition or export failure (prior state unchanged).
- Permission failures show a generic "not allowed" without revealing data.
- Buyers use low-end Android on slow networks (`02-STANDARDS.md §S4`); the 360 iframe is third-party and must not block the page.

## Task
Audit each screen against the states above, then close gaps: a shared pattern for loading, empty, error and permission states; labelled form fields with text error messages and a status live region; visible focus; contrast that does not rely on colour (lead status as a word); lead board status change by buttons; 24×24 px targets; reflow at 320 px and 200% zoom; the 360 iframe with a title, lazy loading and an "open tour" fallback only for an allowlisted host; the EMI block showing assumptions, formula version and the verbatim disclaimer; no layout shift. Keep UI components thin and domain-free.

## Process
1. **Explore (read-only):** run the app with synthetic data, list each screen and which states are missing or inconsistent.
2. **Plan:** at most 6 bullets. Ask about any copy that is not approved.
3. **Tests first:** failing component or e2e checks per gap: empty states render for each list, error text associated with its field, status messages announced, every interactive element reachable by keyboard, board move works without a pointer, no horizontal scroll at 320 px.
4. **Implement** the smallest change; reuse one shared state pattern.
5. **Verify:** format, lint, typecheck, tests, axe on each key screen.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1 components, no new UI framework, names from the domain.
- Standards for this stage: `02-STANDARDS.md §S4` (keyboard, contrast, labels, live region, 24×24 targets, reflow, reduced motion, no drag-only), `§S12` (small bundles, lazy iframe, no layout shift).
- Do not build: dashboards, charts, maps, galleries, themes, a design system, animations, new features or screens, marketing pages.
- No new dependency unless the plan names it (an a11y test library goes through the dependency gate).
- Never edit, skip or loosen an existing test.
- Copy for disclaimers, consent and errors is quoted from approved text.
- Never show inquiry data on public screens.

## Acceptance (done means)
- [ ] Every screen has loading, empty, error and permission states as documented, with tests
- [ ] axe reports no violations on listing manager, listing detail, inquiry form, lead board, export screen (recorded)
- [ ] Keyboard-only path works for publish, inquiry submit, lead move, export
- [ ] 320 px and 200% zoom show no two-dimensional scrolling
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only UI-state and a11y work
- [ ] `_state/PROGRESS.md` updated (formal evidence is recorded in `56`)

## Failure budget
If a violation or layout bug persists after 3 focused attempts, stop and report with a screenshot description and hypothesis.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs touched (none new; supports PV-F1 to PV-F4 error and empty states), (4) new dependencies, (5) assumptions made, (6) open questions, (7) human review focus: copy text, focus handling, the iframe wrapper. Propose `feat(ui): add consistent states and accessibility fixes` and a PR description.

## Stop and ask if
Approved copy is missing; a design change would exceed scope; the iframe host breaks keyboard flow and a workaround needs a policy change.
