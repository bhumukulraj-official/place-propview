# Product requirements — PropView 360

Status: proposed for client confirmation. Budget envelope: ₹33,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Builders and brokers present property media in scattered links and answer EMI questions with informal calculations. The buyer is one builder/broker operator; the buyer pays the studio **₹33,000** and pays hosting/embed-provider fees directly. Today the operator sends listing sheets and third-party tour links, calculates EMI in a spreadsheet and records inquiries in chat. The job is to manage up to 30 listings, embed client-supplied 360 tours, show a disclosed illustrative EMI and keep an inquiry lead board. The buyer can show a listing page, an indicative EMI and a trackable inquiry pipeline.

## Users and intended result

- **Builder/operator:** manages listings, media/embed rights, EMI settings, inquiries/assignment and lead export.
- **Public inquirer:** views published listings/EMI and submits a consented inquiry; cannot view other inquiries or the lead board.
- **Worker/service:** validates embed hosts and computes EMI/lead projections; cannot publish, approve rights or assign leads.
- **Anonymous/public:** may view published listings and submit an inquiry under the approved public rule. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Manage up to 30 listings with rights-confirmed, allowlisted client-supplied HTTPS 360 embeds.
2. **F2:** Show a versioned illustrative EMI with approved formula, assumptions, rounding and not-a-loan-offer disclaimer.
3. **F3:** Capture consented public inquiries with validation, rate limits and idempotent retries.
4. **F4:** Manage inquiry statuses/assignment with history and export approved lead fields.

## Main user journey

The operator creates a listing, confirms media rights and adds an allowlisted 360 embed. The operator configures the EMI formula and publishes. A visitor views the listing/EMI and submits a consented inquiry. The operator assigns/moves the lead and exports approved fields. No managed map/tour service, loan eligibility or financial-advice claim occurs.

Domain lifecycle proposal: listing `draft → published → unpublished`; inquiry `new → contacted → qualified_or_closed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 30-listing boundary, embed allowlist/rights, EMI hand calculations, inquiry consent/rate limits/idempotency and lead export permissions.
- Prove public users cannot read leads/drafts and no arbitrary embed HTML or bank/eligibility call occurs.
- No Mapbox/managed tour, property transaction, loan approval or financial-advice claim. Agree numeric targets using representative listings/inquiries before acceptance.

## Dependencies and launch constraints

- The client supplies listing fields/rights, embed allowlist, EMI formula/assumptions/rounding, inquiry statuses/assignment and lead export fields (`PILOT_SPEC.md` §3).
- One builder/broker workspace, up to 30 listings, client-supplied 360 embed URLs, one EMI formula/version and one production environment.
- Embed-only tours; no Mapbox or managed tour/maps service. No property transaction, loan approval or financial advice.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, restrictive embed policy, public rate limits, input validation and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable listing/lead screens. Baseline workload is one workspace/30 listings, not a property marketplace. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. PV-02 is resolved as embed-only, subject to client sign-off. PV-01 and PV-03 through PV-06 are unresolved build/acceptance blockers; PV-07 is a commercial gate.
