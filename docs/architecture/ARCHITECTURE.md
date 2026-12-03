# Architecture — PropView 360

Status: proposed minimal design for the ₹33,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules.** Modules: operator identity → listing/rights/embed allowlist → versioned EMI settings/calculation → public listing/inquiry form → lead board/assignment → CSV export → audit. Every mutation passes server-side validation and workspace authorization. No Mapbox, managed tour/maps, loan eligibility or CRM module exists.

Data flow: listing + rights + allowlisted embed → publish → public listing/EMI → consented inquiry → lead board → export. EMI is computed synchronously and versioned. Public inquiries are rate-limited/idempotent. No external provider call is required for the embed-only pilot.

## Conceptual data model and access

- `Listing(id,businessId,title,fields,priceMinor,currency,status,rightsConfirmed,embedUrl,emiVersion)` — Operator read/write/publish; Public read published; Worker read.
- `EmbedAllowlist(id,businessId,host,pathPattern,status)` — Operator read/write; Worker read/validate.
- `EMISetting(id,businessId,version,downPaymentRule,annualRate,tenureMonths,formula,rounding,disclaimer,approvedBy)` — Operator read/write/approve; Worker read; Public read published assumptions.
- `Inquiry(id,businessId,listingId,listingSnapshot,contact,message,consent,status,idempotencyKey,createdAt)` — Operator read/manage; Public create own submission; Worker create/validate. Unique idempotency key.
- `LeadEvent(id,inquiryId,actor,action,fromState,toState,assignee,reason,createdAt)` — Operator read; service append.
- `ExportBatch(id,businessId,filterVersion,exportNumber,status,fileKey,createdBy,createdAt)` — Operator read/create; Worker render. Unique export ID/number.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact inquiry contact data.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. The 30-active-listing limit is enforced. Inquiries retain listing/EMI version snapshots. Exact constraints/retention are implemented after PV-01 to PV-06 close.

## State flow and invariants

Listing: `draft → published → unpublished`; inquiry: `new → contacted → qualified_or_closed`

- Valid listing + rights + embed: `draft → published`; unpublish removes public access but preserves inquiries/history.
- EMI settings/version changes require re-publish before public display; old inquiries retain the listing/EMI version shown at submission.
- Inquiry submission creates `new`; operator assignment/status moves `new → contacted → qualified_or_closed` under PV-04 with actor/timestamp.
- Reassignment preserves history and does not duplicate the lead; closed leads reopen only with reason under PV-04.
- Export includes only the approved filter and is idempotent by export ID; failed export leaves leads unchanged.

Reject invalid transitions and stale versions. A failed publish/inquiry/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-workspace scope. Every listing, EMI setting, inquiry and export query checks workspace ownership; public routes expose only published fields and the inquiry form.
- Use one maintained operator auth mechanism with secure sessions. Worker may validate embeds/compute EMI/projections but cannot publish, approve rights or assign leads.
- Validate HTTPS embed host/path and rights, use a restrictive iframe policy and never render arbitrary operator HTML. Validate EMI ranges/formula and inquiry consent/fields; parameterize database access.
- Rate-limit public inquiries and use idempotency keys. Record audit for listing, rights, EMI, inquiry, lead and denied attempts. Keep inquiry contact data out of logs/public pages.
- Use synthetic listings/inquiries until production approval. Agree retention/backup and offboarding before live leads.

## Product-specific safety / design decisions

- 360 tours are client-supplied, rights-confirmed, allowlisted HTTPS embeds; no arbitrary HTML or managed map/tour service.
- EMI is illustrative, formula/versioned and carries assumptions and a not-a-loan-offer disclaimer.
- Public inquiries require consent and spam/rate controls; lead data is operator-only.
- No property transaction, loan approval or financial-advice claim is made.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
