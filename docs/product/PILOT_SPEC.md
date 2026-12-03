# Pilot specification — PropView 360

Status: **Proposed for client confirmation**. Price: **₹33,000**. Buyer: real-estate builder / broker. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Builders and brokers present property media in scattered links and answer EMI questions with informal calculations. The buyer is one builder/broker operator; the buyer pays the studio **₹33,000** and pays hosting/embed-provider fees directly. Today the operator sends listing sheets and third-party tour links, calculates EMI in a spreadsheet and records inquiries in chat. The job is to manage up to 30 listings, embed client-supplied 360 tours, show a disclosed illustrative EMI and keep an inquiry lead board. The buyer can show a listing page, an indicative EMI and a trackable inquiry pipeline. Success means F1–F4 pass, embeds are allowlisted and rights-confirmed, EMI matches the approved formula/rounding and inquiries are scoped/exported correctly.

Current cost baseline to confirm before M1: active listings/inquiries per month, media/EMI/admin minutes, current portal/tour/tool spend and lead follow-up effort. No numeric lead-conversion, sales or response-time improvement is claimed.

### Constraints and assumptions

One builder/broker workspace, up to 30 listings, client-supplied 360 embed URLs, one EMI formula/version and one production environment. No Mapbox, managed tour/maps service, property transaction, loan approval or financial advice. The client supplies listing fields/rights, embed allowlist, EMI formula/assumptions/rounding, inquiry statuses/assignment and lead export fields.

## 2. FRD-level behavior

### Roles and permissions

- **Builder/operator:** manages listings, media/embed rights, EMI settings, inquiries/assignment and lead export.
- **Public inquirer:** views published listings/EMI and submits an inquiry with consent; cannot view other inquiries, edit listings or access the lead board.
- **Worker/service:** validates embed hosts and computes EMI/lead projections; cannot publish listings, approve rights or assign leads.
- **Anonymous/public:** may view published listings and submit an inquiry under PV-05; no admin/lead access.

### F1 — Manage up to 30 listings with client-supplied 360 embeds

- **Actor:** Builder/operator.
- **Input:** listing fields, price/area/location text, media rights confirmation, 360 embed URL and publish action.
- **Output:** `Listing` in draft/published with an allowlisted embed and rights record.
- **Validation:** required fields, maximum 30 active listings, HTTPS embed host/path allowlist, no arbitrary HTML/script and rights confirmation.
- **Empty state:** no listings shows an empty catalog and a create action.
- **Error state:** invalid/unapproved embed or limit exceeded leaves the listing unpublished and shows a retryable error.
- **Permission failure:** public/inquirer/worker cannot create/edit/publish or read drafts; cross-workspace access is denied.

### F2 — Show disclosed illustrative EMI

- **Actor:** Operator configures; worker computes; public views.
- **Input:** listing price, down-payment assumption, annual interest rate, tenure and approved formula/rounding.
- **Output:** illustrative monthly EMI with principal/rate/tenure assumptions, formula version and “not a loan offer” disclaimer.
- **Validation:** non-negative amounts, approved ranges/precision, formula/rounding and currency; no bank/eligibility call.
- **Empty state:** no valid price/EMI settings shows no EMI value and an operator configuration action.
- **Error state:** invalid inputs or formula failure shows no EMI rather than a fabricated value.
- **Permission failure:** public/worker cannot change formula/settings; cross-workspace configuration is denied.

### F3 — Capture public inquiries

- **Actor:** Public inquirer submits; worker validates.
- **Input:** listing, name/contact, message, consent and optional preferred contact time.
- **Output:** `Inquiry` in `new` with listing/contact/consent/timestamp.
- **Validation:** required contact/message, consent, bounded fields, rate limit and safe text; one inquiry is not duplicated on retry under PV-05.
- **Empty state:** no inquiries shows a true empty lead board.
- **Error state:** invalid/spam/rate-limited submission shows a safe retry message and creates no lead.
- **Permission failure:** inquirer cannot read other inquiries or the board; anonymous admin access is denied.

### F4 — Manage inquiry lead board and export

- **Actor:** Builder/operator.
- **Input:** inquiry status, assignee, note and export filter/fields.
- **Output:** `Lead` in the approved status flow with assignment history and `ExportBatch` CSV.
- **Validation:** only configured statuses/transitions and in-workspace assignees; export scope/fields and formula escaping are enforced.
- **Empty state:** no leads in a status shows a true empty column; no export rows produces a true empty export.
- **Error state:** invalid transition/assignee or export failure leaves the prior lead/export state unchanged and retryable.
- **Permission failure:** public/inquirer cannot view/assign/export; cross-workspace lead access is denied.

### State and action rules

Listing: `draft → published → unpublished`; inquiry: `new → contacted → qualified_or_closed`

- Valid listing + rights + embed: `draft → published`; unpublish removes public access but preserves inquiries and history.
- EMI settings/version changes require re-publish before public display; old inquiries retain the listing/EMI version shown at submission.
- Inquiry submission creates `new`; operator assignment/status moves `new → contacted → qualified_or_closed` under PV-04 with actor/timestamp.
- Reassignment preserves history and does not duplicate the lead; closed leads can reopen only with reason under PV-04.
- Export includes only the approved filter and is idempotent by export ID; failed export leaves leads unchanged.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| PV-01 | Listing fields, media/embed rights confirmation and 30-listing limit | Client builder/broker | **Open — blocker** | M1; blocks F1 |
| PV-02 | 360 embed providers/hosts/paths, iframe policy and no-Mapbox boundary | Client builder/broker + Studio lead | **Resolved for this pilot, client sign-off required** | Embed-only; managed maps/tours need new scope |
| PV-03 | EMI formula, down payment/rate/tenure ranges, rounding and disclaimer | Client builder/broker + finance reviewer | **Open — blocker** | M1; blocks F2 |
| PV-04 | Inquiry statuses, assignment/reassignment, reopen and retention | Client builder/broker | **Open — blocker** | M2; blocks F3/F4 |
| PV-05 | Public inquiry fields, consent, spam/rate limits and duplicate handling | Client builder/broker + Studio lead | **Open — blocker** | M1; blocks F3 |
| PV-06 | Lead export fields, formula escaping and representative fixtures/acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| PV-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved listing, EMI, inquiry, export and acceptance-owner items must be closed before a development prompt is treated as build-ready.
