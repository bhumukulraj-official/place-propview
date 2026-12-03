# Handover — PropView 360

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹33,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for listings/embeds, EMI, inquiries and lead board/export |
| Live/staging application | Not deployed | HTTPS URL, operator/public access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private lead export | Not configured | CSV sample, access policy and retention |
| Providers and credentials | Not configured | Client-owned hosting/embed billing and rotated secrets; no Mapbox/managed tour/loan provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named builder/broker signatory and approval date |

## Product-specific artifacts to verify

- Up to 30 listings with required fields, rights-confirmed media and allowlisted HTTPS 360 embeds; no arbitrary HTML/Mapbox/managed tour.
- Disclosed illustrative EMI with formula/version, down payment/rate/tenure assumptions, hand-checked rounding and not-a-loan-offer disclaimer.
- Public inquiry with consent, spam/rate limits and duplicate handling; no-result/empty states are honest.
- Lead board with approved statuses, assignment/reassignment/reopen history and CSV export with formula escaping.
- Permission evidence: public/inquirer/worker cannot edit listings/EMI, view other inquiries or access the lead board; cross-workspace access is denied.

## Open integration/compliance gates

- PV-01: listing fields, media/embed rights confirmation and 30-listing limit — Client builder/broker — **Open — blocker**.
- PV-02: 360 embed providers/hosts/paths, iframe policy and no-Mapbox boundary — Client builder/broker + Studio lead — **Resolved for this pilot, client sign-off required**.
- PV-03: EMI formula, down payment/rate/tenure ranges, rounding and disclaimer — Client builder/broker + finance reviewer — **Open — blocker**.
- PV-04: inquiry statuses, assignment/reassignment, reopen and retention — Client builder/broker — **Open — blocker**.
- PV-05: public inquiry fields, consent, spam/rate limits and duplicate handling — Client builder/broker + Studio lead — **Open — blocker**.
- PV-06: lead export fields, formula escaping and representative fixtures/acceptance signatory — Client owner — **Open — blocker**.
- PV-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, listing/embed/EMI/lead rule versions, synthetic fixtures, embed/EMI/export samples and known limitations. Invite the client to its own hosting/storage/embed providers rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies listings, EMI, inquiries, lead export and restore. Confirm listing/embed/EMI/inquiry/lead/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, listing/EMI/lead/export versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed PropView 360 embed-only listing/EMI/lead pilot for one builder/broker**. Do not call it built, loan-approved or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed listing/inquiry data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm listing/embed rights, EMI formula/disclaimer, inquiry/lead/export rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
