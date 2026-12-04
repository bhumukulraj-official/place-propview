# 00 — Playbook · PropView 360 (for the human)

## 1. Product, stack, gates
- **Product:** a bounded pilot micro-portal for one real-estate builder/broker: up to 30 listings with allowlisted client-supplied HTTPS 360 embeds, a versioned illustrative EMI, consented public inquiries, and an operator-only lead board with CSV export. Provisional budget ₹33,000 (tax unconfirmed). Nothing is built, deployed, paid or accepted yet.
- **Stack:** one Next.js full-stack app, PostgreSQL, one maintained operator auth mechanism; Prisma/Node/npm are proposed in `docs/operations/DEPLOYMENT.md`; language, auth library, test tools and hosting are not fixed (DG-02).
- **Gates** (`docs/product/SCOPE.md`): **M1** F1 inputs, sample data, access/permissions, provider sandbox success (no provider exists; read as embed allowlist, EMI and inquiry rules verified with synthetic data) · **M2** F1–F4 and failure handling demonstrated on staging · **M3** acceptance tests, repository/export, deployment instructions and restore evidence, named signatory accepts.

## 2. Run order
Run in numeric order. One rule to state explicitly: **`16` must be complete before any `20+` feature prompt**, because features reuse its logger, error envelope, guards and headers. One long stage per chat. Commit after each green stage. Update `_state/PROGRESS.md` every time.

| # | File | Mode · fresh chat | Attach | Artifact | Checkpoint for you |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only/Plan · yes | all `docs/`, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the questions? Approve assumptions |
| 11 | `11-plan.md` | Plan · yes | + SPEC-LOCK | `_state/PLAN.md` | Approve the plan and the dependency list before `12` |
| 12 | `12-scaffold.md` | Agent · yes | + PLAN | tooling, `AGENTS.md`, `.env.example`, README commands, first commit | Review protected files (rules, config, scripts) |
| 13 | `13-ci-guardrails.md` | Agent · yes | + PLAN | CI, CODEOWNERS, PR template | Set branch protection yourself |
| 14 | `14-data-model.md` | Agent · no | + SPEC-LOCK | schema, migrations, seed | Review constraints; run only for entities whose gates are closed |
| 15 | `15-auth-permissions.md` | Agent · no | + 14 output | login, sessions, role guard | Review auth code by hand |
| 16 | `16-cross-cutting-foundations.md` | Agent · no | + 15 output | env schema, logger, errors, headers, guards | Review CSP and redaction |
| 20 | `20-feature-F1.md` | Plan then Agent · yes | PILOT_SPEC §F1, ADR-004 | F1 + golden example | Approve the example; later prompts copy it |
| 21 | `21-feature-F2.md` | Plan then Agent · yes | + F1 code | F2 | Finance reviewer checks hand-calculated EMI |
| 22 | `22-feature-F3.md` | Plan then Agent · yes | + F1 code | F3 | Owner approves consent text |
| 23 | `23-feature-F4.md` | Plan then Agent · yes | + F1 code | F4 lead board | Owner approves statuses |
| 33 | `33-files-and-storage.md` | Agent · yes | PILOT_SPEC §F4 | CSV export, private storage | Owner approves export fields |
| 35 | `35-background-work.md` | Agent · yes | SPEC-LOCK | retention/erasure job or script | Owner approves retention |
| 38 | `38-ui-states-and-a11y.md` | Agent · yes | PRD | UI states pass | Open the screens on a phone |
| 39 | `39-privacy-consent-retention.md` | Agent · yes | 02 §S3 | consent record, erasure procedure, data inventory | Counsel review of notice |
| 50 | `50-unit-test-gap-pass.md` | Agent · yes | coverage report | added unit tests | Spot-check tests |
| 51 | `51-integration-tests.md` | Agent · yes | — | real-DB tests | — |
| 52 | `52-e2e-acceptance.md` | Agent · yes | TESTING_STRATEGY | critical journeys | — |
| 53 | `53-negative-security-privacy-tests.md` | Agent · **fresh, docs only** | docs only (no source) | forbidden-action tests | Human reviews each test |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent · yes | — | race/replay tests | — |
| 55 | `55-test-evidence-register.md` | Agent · yes | — | `docs/engineering/TEST_EVIDENCE.md` | Reviewer signs entries |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent · yes | — | axe + keyboard evidence | — |
| 57 | `57-performance-smoke.md` | Agent · yes | — | numbers recorded | — |
| 60 | `60-self-review-and-human-pass.md` | Plan · no | diff | cleanup commit | Read every changed file |
| 61 | `61-security-review.md` | Read-only · yes | docs, code | findings | Triage findings |
| 62 | `62-independent-review.md` | Read-only · **fresh** | docs, code | findings only | Triage findings |
| 63 | `63-supply-chain-and-license-audit.md` | Agent · yes | lockfile | audit report | Licence acceptable for handover? |
| 70 | `70-deployment-staging.md` | Agent · yes | DEPLOYMENT | staging running, smoke recorded | You supply hosting access |
| 71 | `71-backup-restore-runbook.md` | Agent · yes | DEPLOYMENT | runbooks, restore drill record | Witness the drill |
| 72 | `72-handover-docs.md` | Agent · yes | final code | as-built docs, CHANGELOG | Verify against code |
| 73 | `73-release-gate-audit.md` | Read-only · yes | evidence | pass/fail report, proposals | Client signs M3 yourself |
| 90–93 | utilities | as stated | — | — | — |

## 3. Traceability (case → prompt → level)
Doc cases come from `docs/engineering/TESTING_STRATEGY.md`. IDs `PV-C*`, `PV-S*`, `PV-G1` are derived labels for the unnumbered checks in that file's "Embed, EMI and lead checks", "Security and operational checks" and "Release gate" sections.

| Case | Proves | Prompts | Level |
|---|---|---|---|
| PV-F1-P | publish with rights + allowlisted embed; 30-limit holds | 20; 52 | unit, integration; e2e |
| PV-F1-F | invalid embed, arbitrary HTML, 31st listing, role denial, cross-workspace | 20; 53 | unit, integration; negative |
| PV-F2-P | EMI matches approved fixture with assumptions and disclaimer | 21; 52 | unit, integration; e2e |
| PV-F2-F | invalid input shows no EMI; no bank call; settings denial | 21; 53 | unit, integration; negative |
| PV-F3-P | consented inquiry creates one lead | 22; 52 | integration; e2e |
| PV-F3-F | no consent/spam/rate limit creates none; retry safe; read denial | 22; 54; 53 | unit, integration; resilience; negative |
| PV-F4-P | assign/move lead, history, export approved fields | 23; 33; 52 | unit, integration; e2e |
| PV-F4-F | invalid transition/assignee/export failure unchanged; denial; formula escaped | 23; 33; 53 | unit, integration; negative |
| PV-C1 | every listing/inquiry transition incl. unpublish, re-publish, reopen | 20; 21; 23; 50 | unit |
| PV-C2 | embed host/path, HTTPS, iframe, rights, 30 boundary | 16; 20; 53 | unit, integration, negative |
| PV-C3 | EMI hand-calc, ranges, precision, rounding, disclaimer | 21; 50 | unit |
| PV-C4 | inquiry and export replay: no duplicate, correct snapshot | 22; 33; 54 | integration |
| PV-S1 | public sees only published; operator functions server-enforced | 15; 22; 23; 53 | integration, negative |
| PV-S2 | contact data absent from logs/public pages; consent, retention, escaping | 16; 22; 33; 35; 39; 53 | unit, integration, negative |
| PV-S3 | staging smoke, restore, representative verification | 70; 71; 55 | operational |
| PV-G1 | no open critical/high security, cross-workspace, embed-injection, EMI-integrity or data-loss defect | 55; 61; 62; 73 | review/evidence |

## 4. Open decisions (run `10` first; the owner answers before the gated prompts)
| ID | Decision | Owner | Blocks |
|---|---|---|---|
| PV-01 | listing fields, media/embed rights, 30-listing limit | client builder/broker | 14 (listing), 20, 38 |
| PV-02 | embed hosts/paths, iframe policy (resolved, client sign-off needed) | client + studio lead | 20 |
| PV-03 | EMI formula, ranges, rounding, disclaimer | client + finance reviewer | 14 (EMI), 21, 38 |
| PV-04 | inquiry statuses, assignment, reopen, retention | client builder/broker | 14 (leads), 23, 35, 39, 71 |
| PV-05 | inquiry fields, consent, spam/rate limits, duplicates | client + studio lead | 14 (inquiry), 16, 22, 39 |
| PV-06 | export fields, escaping, fixtures, acceptance signatory | client owner | 14 (export), 33, 52, 55, 73 |
| PV-07 | tax, revisions, warranty, support, IP (commercial) | studio lead + client owner | 73 report only |
| DG-01…DG-15 | derived doc gaps, listed in §9, resolved in `_state/SPEC-LOCK.md` | named in SPEC-LOCK | as listed in §9 |

## 5. Human-only tasks
Hosting, PostgreSQL and private storage accounts; domain and DNS; secrets and credentials (never pasted into a chat); the embed hosts list and rights evidence; EMI formula sign-off by the finance reviewer; approval of consent text, statuses, export fields and retention; branch protection and reviewer assignment; running the restore drill witness; production deployment; client acceptance signature at M3; payments (never mark money received from a screenshot); legal review (§10); tax and contract terms (PV-07).

## 6. Operating the agent safely
Sandbox or dev container. No auto-accept for destructive commands. No production credentials or real inquiries in any session. Keep `.env*` and exports out of context with `.cursorignore`. Read every file in each diff before committing. Record the tool and model in the PR description.

## 7. Working rules
One stage per chat for long stages. Plan Mode for `10`, `11`, `91` and review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups. The F1 result (`20`) is the golden example later prompts imitate.

## 8. Skipped prompts
- `30-integration-*`, `32-payments` — no integration contract exists; tours are embed-only, no payments (`ADR-001`, `SCOPE.md`).
- `34-llm-features` — no model use. `36-realtime-or-live-updates` — no realtime; board is refreshed on load.
- Included but conditional: `33` (private CSV export storage; upload only if a change request approves it), `35` (retention/erasure job, depends on PV-04).

## 9. Doc gaps and standards conflicts (handled in `10` and the named prompts)
- DG-01 SCOPE/README/request number features differently (F2 = embeds, F3 = EMI, F4 = inquiries); `PILOT_SPEC.md`, `PRD.md` and the test IDs use F1 listings+embeds, F2 EMI, F3 inquiries, F4 lead board+export. This suite follows PILOT_SPEC.
- DG-02 Language, ORM, auth library, test tools, hosting and rate-limit store are not fixed.
- DG-03 "Active listing" is undefined (do drafts count?). DG-13 re-publish after an EMI change and `unpublished → published` are implied, not stated.
- DG-04 Scope says one operator, FRD says leads go to "in-workspace assignees". DG-08 `Lead` is named in the FRD but the data model has only `Inquiry`+`LeadEvent`; `qualified_or_closed` is one name for what may be two states.
- DG-05 Allowlist and EMI values are both DB entities and env names. DG-07 PV-02 is "resolved" but no host list is supplied.
- DG-06 Withdrawal, access and erasure are not in the docs but the privacy standard needs them (handled as an operator-run audited procedure, no new UI).
- DG-09 Spam control is unspecified (CAPTCHA would add a processor; honeypot + rate limit used). DG-10 "Worker/service" is a permission role, no process is defined; retention job and security-log retention are open.
- DG-11 CSV export is in PILOT_SPEC/ARCHITECTURE but SCOPE says "simple lead board"; confirm it is inside the ₹33,000.
- DG-12 EMI formula is unspecified and money must not use floats. DG-14 "rights-confirmed media" but no upload is defined. DG-15 export storage directory vs bucket and the rate-limit store are open.
- Standards vs docs: the privacy standard's withdrawal/erasure (DG-06), one-year security-log retention (DG-10), and Argon2id/CSRF/headers that docs leave unstated. Baseline wins where stricter; no new feature is added without a change request.

## 10. For the client's counsel
DPDP notice and consent wording; retention period and erasure handling; backup retention versus erasure; breach intimation process; whether EMI disclaimer wording is sufficient and no "financial advice" claim arises; rights to listing media and 360 tours; property advertising claims; tax and contract terms (PV-07).
