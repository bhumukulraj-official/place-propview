# PROGRESS — PropView 360

Build agents update this file at the end of every stage. Allowed statuses: `NOT STARTED`, `IN PROGRESS`, `DONE (commit <hash>)`, `BLOCKED (<gate id>)`. Case statuses: `NOT RUN`, `PASS (<evidence ref>)`, `FAIL (<ref>)`.

## Prompts

| Prompt | Status |
|---|---|
| 10-discovery-spec-lock | NOT STARTED |
| 11-plan | NOT STARTED |
| 12-scaffold | NOT STARTED |
| 13-ci-guardrails | NOT STARTED |
| 14-data-model | NOT STARTED |
| 15-auth-permissions | NOT STARTED |
| 16-cross-cutting-foundations | NOT STARTED |
| 20-feature-F1 | NOT STARTED |
| 21-feature-F2 | NOT STARTED |
| 22-feature-F3 | NOT STARTED |
| 23-feature-F4 | NOT STARTED |
| 33-files-and-storage | NOT STARTED |
| 35-background-work | NOT STARTED |
| 38-ui-states-and-a11y | NOT STARTED |
| 39-privacy-consent-retention | NOT STARTED |
| 50-unit-test-gap-pass | NOT STARTED |
| 51-integration-tests | NOT STARTED |
| 52-e2e-acceptance | NOT STARTED |
| 53-negative-security-privacy-tests | NOT STARTED |
| 54-concurrency-idempotency-resilience | NOT STARTED |
| 55-test-evidence-register | NOT STARTED |
| 56-accessibility-and-responsive-checks | NOT STARTED |
| 57-performance-smoke | NOT STARTED |
| 60-self-review-and-human-pass | NOT STARTED |
| 61-security-review | NOT STARTED |
| 62-independent-review | NOT STARTED |
| 63-supply-chain-and-license-audit | NOT STARTED |
| 70-deployment-staging | NOT STARTED |
| 71-backup-restore-runbook | NOT STARTED |
| 72-handover-docs | NOT STARTED |
| 73-release-gate-audit | NOT STARTED |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | utilities, run on demand |

## Acceptance cases

Doc cases are in `docs/engineering/TESTING_STRATEGY.md`. `PV-C*`, `PV-S*` and `PV-G1` are derived labels for its unnumbered checks.

| Case | Owning prompts | Level | Status |
|---|---|---|---|
| PV-F1-P | 20, 52 | unit, integration, e2e | NOT RUN |
| PV-F1-F | 20, 53 | unit, integration, negative | NOT RUN |
| PV-F2-P | 21, 52 | unit, integration, e2e | NOT RUN |
| PV-F2-F | 21, 53 | unit, integration, negative | NOT RUN |
| PV-F3-P | 22, 52 | integration, e2e | NOT RUN |
| PV-F3-F | 22, 54, 53 | unit, integration, resilience, negative | NOT RUN |
| PV-F4-P | 23, 33, 52 | unit, integration, e2e | NOT RUN |
| PV-F4-F | 23, 33, 53 | unit, integration, negative | NOT RUN |
| PV-C1 | 20, 21, 23, 50 | unit | NOT RUN |
| PV-C2 | 16, 20, 53 | unit, integration, negative | NOT RUN |
| PV-C3 | 21, 50 | unit | NOT RUN |
| PV-C4 | 22, 33, 54 | integration | NOT RUN |
| PV-S1 | 15, 22, 23, 53 | integration, negative | NOT RUN |
| PV-S2 | 16, 22, 33, 35, 39, 53 | unit, integration, negative | NOT RUN |
| PV-S3 | 70, 71, 55 | operational | NOT RUN |
| PV-G1 | 55, 61, 62, 73 | review, evidence | NOT RUN |

## Decisions and deviations

(empty; add `date · decision · who approved · ADR link` entries)
