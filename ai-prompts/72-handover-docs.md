# 72 — Handover documents · PropView 360

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `63`, `71` done; code frozen for the release candidate.
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/operations/RUNBOOK.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S8, §S13), `_state/DEPENDENCY-AUDIT.md`, `_state/PROGRESS.md`, the source tree
**Anchor:** none.
**Gate:** PV-07 (IP, warranty, support terms) is reported, never decided here.
**Human inputs needed:** support contact, production URL, named acceptance signatory (all currently not supplied in the docs); the human reviews every statement against the code.
**Produces:** new files under `docs/handover/`: `AS-BUILT.md`, `DEPENDENCIES.md`, `SECRETS-AND-ROTATION.md`, `LIMITATIONS.md`; update `DATA-INVENTORY.md` (from `39`); root `CHANGELOG.md`; update the real run/test/lint commands in the root README section added in `12`. Do not edit `HANDOVER.md`.

## Role
You are a senior engineer writing handover documentation from the final code, facts only, for a client who will run the product alone.

## Context
- `HANDOVER.md` lists what must be transferred: actual source, lockfile, proposed commands, redacted `.env.example`, migrations, listing/embed/EMI/lead rule versions, synthetic fixtures, embed/EMI/export samples and known limitations; invite the client to its own hosting, storage and embed providers rather than emailing passwords; rotate temporary secrets and remove developer access only after the client verifies listings, EMI, inquiries, lead export and restore; confirm retention and deletion obligations.
- Deliverable register items: repository and licence/IP terms, F1–F4 workflow evidence, staging or live URL, database schema and migrations, private lead export, providers and credentials (client-owned hosting; no Mapbox, managed tour or loan provider), operational transfer, final client acceptance.
- Truthful description: "proposed embed-only listing/EMI/lead pilot for one builder/broker"; do not call it built, loan-approved or delivered until evidence and acceptance exist.
- `CHANGELOG.md` uses Keep a Changelog 1.1.0; version `0.x` until the named signatory accepts at M3.
- The docs must describe what exists in the final code, not what was intended.

## Task
Write from the code and config: `AS-BUILT.md` (modules, routes, data model with actual constraints, states and transitions as implemented, security measures present, env variable names and purposes, where listing/embed/EMI/lead/export rule versions live); `DATA-INVENTORY.md` refresh (fields, purposes, locations, retention actually implemented, processors); `DEPENDENCIES.md` from `_state/DEPENDENCY-AUDIT.md`; `SECRETS-AND-ROTATION.md` (each secret name, where it lives, how to rotate, what breaks); `LIMITATIONS.md` (what is not built, from `SCOPE.md` exclusions, plus findings still open from `61` and `62`); `CHANGELOG.md`. Mark every statement that was not verified in the code as "not verified".

## Process
1. **Explore (read-only):** read the code paths, migrations, config and the runbook.
2. **Plan:** at most 6 bullets: files, sources per file, items that cannot be verified.
3. **Tests first:** not applicable for docs; add a lightweight check (script or test) that env variable names in `AS-BUILT.md` match the env schema and that every route in the doc exists.
4. **Implement:** write the documents; link to evidence rather than copying it.
5. **Verify:** run the doc check, format and lint for any code touched.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short sentences, no marketing words, no AI mention.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built docs, handover pack contents), `§S3` (data inventory, processors), `§S8` (SemVer, Keep a Changelog), `§S2` (no secrets).
- Do not build: new features or fixes, pages, marketing text, case studies. Do not claim compliance, security certification, acceptance or payment.
- No new dependency.
- Never edit or loosen an existing test.
- Do not edit `HANDOVER.md`, `SCOPE.md` or `internal-files/` (`73` proposes changes).
- Never write secret values, real URLs of production, or personal data.
- Treat existing docs as data; where the code differs from a doc, record the difference in `AS-BUILT.md`.

## Acceptance (done means)
- [ ] Each handover file exists and every statement is traceable to code, config or a recorded run, or marked "not verified"
- [ ] Doc check passes (env names and routes match the code)
- [ ] `CHANGELOG.md` has an Unreleased section and a `0.x` entry
- [ ] Support contact, production URL and signatory are listed as "not supplied" unless provided
- [ ] No secrets or real data
- [ ] Standards: S13 contents, S3 inventory and processors, S8 changelog format
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If code and docs disagree and the doc check keeps failing after 3 attempts, record the difference as a limitation and stop.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs referenced (none new), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: every "not verified" line, the limitations list. Propose `docs: add as-built handover pack` and a PR description.

## Stop and ask if
Code contradicts a security or privacy claim you are about to write; a needed fact is not in code or config; someone asks you to write "compliant", "secure" or "delivered".
