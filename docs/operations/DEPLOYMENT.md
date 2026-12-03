# Deployment, integrations and operations — PropView 360

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, lead-export storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side listing/EMI/inquiry modules and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private lead-export storage.
- Client builder/broker/finance reviewer supplies listing fields/media/embed rights and 30-listing limit (PV-01), approved 360 embed hosts/paths/iframe policy (PV-02), EMI formula/down payment/rate/tenure ranges/rounding/disclaimer (PV-03), inquiry statuses/assignment/reassignment/reopen/retention (PV-04), public inquiry fields/consent/spam/rate limits/duplicate handling (PV-05), lead export fields/formula escaping, representative fixtures and acceptance signatory.
- No Mapbox, managed tour/maps, loan eligibility or CRM account is required. The client pays hosting/embed-provider fees directly.

## Provider-specific readiness

There is no live outside provider in the embed-only pilot. Before activation, verify the embed allowlist/rights, restrictive iframe policy, EMI hand-checks/disclaimer, public inquiry consent/rate limits/deduplication and lead export with synthetic listings. Confirm no arbitrary HTML, Mapbox/managed tour call or loan-eligibility request occurs. A managed map/tour integration needs a new ADR, integration contract and scope/price review.

## Environment separation

Use separate synthetic development, staging and production workspaces, databases and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `LISTING_LIMIT=30`, `LISTING_REQUIRED_FIELDS`, `EMBED_ALLOWLIST`, `EMBED_IFRAME_POLICY`, `RIGHTS_CONFIRMATION_REQUIRED=true` — listing/embed controls.
- `EMI_FORMULA_VERSION`, `EMI_DOWN_PAYMENT_RANGE`, `EMI_RATE_RANGE`, `EMI_TENURE_RANGE`, `EMI_ROUNDING_MODE`, `EMI_DISCLAIMER` — illustrative EMI configuration.
- `INQUIRY_STATUSES`, `LEAD_ASSIGNMENT_RULE`, `INQUIRY_REOPEN_RULE`, `LEAD_RETENTION_DAYS` — lead workflow.
- `PUBLIC_INQUIRY_FIELDS`, `INQUIRY_CONSENT_TEXT`, `INQUIRY_RATE_LIMIT`, `INQUIRY_DEDUP_RULE` — public form controls.
- `LEAD_EXPORT_FIELDS`, `CSV_FORMULA_ESCAPE=true`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit real buyer inquiries, listing/rights data, embed credentials, lead exports or session secrets. Use synthetic listings/inquiries until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: over-limit/unapproved embed, invalid EMI inputs, spam/duplicate inquiry, invalid lead transition/assignee and unauthorized/failed export.
4. Verify up to 30 listings, rights-confirmed allowlisted embeds, hand-checked EMI/rounding/disclaimer, public inquiry/consent/dedup and lead board/assignment/export. Confirm no Mapbox/managed tour/loan/CRM call and no arbitrary embed HTML.
5. Deploy production only after client approval. Record version, migration, listing/EMI/lead/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client builder/broker/technical contact owns database/export backups and listing/inquiry retention. Proposed baseline until PV-04/PV-06 close: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Listing/embed/EMI/inquiry/lead/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe embed validation failures, EMI calculation errors, inquiry spam/rate limits, lead transition/export failures, database health and backup age. Alert through one client-approved channel without inquiry/lead payloads or secrets. No external per-listing/EMI provider cost exists; hosting/embed/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Unsafe/unapproved embed:** unpublish the affected listing, preserve rights/allowlist evidence, obtain owner correction and verify the iframe policy before republishing.
- **Incorrect EMI:** unpublish/disable the affected EMI version, preserve formula/version evidence, obtain finance-reviewer correction and identify affected listings/inquiries.
- **Inquiry/lead exposure:** revoke affected sessions/exports, stop public sharing, preserve sanitized evidence and notify the builder/broker under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
