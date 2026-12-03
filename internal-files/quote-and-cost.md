# Cost — PropView 360

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹33,000
- Total in paise for payment APIs: 3300000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,600 | 660000 |
| Implement the approved pilot workflow | ₹18,150 | 1815000 |
| Acceptance tests and defect corrections | ₹4,950 | 495000 |
| Deployment instructions and handover | ₹3,300 | 330000 |
| **Total** | **₹33,000** | **3300000** |

## Payment schedule
- Advance, on accepted quote: ₹16,500 (1650000 paise)
- Final, on the agreed review gate: ₹16,500 (1650000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
VR asset creation, lender underwriting, broker marketplace, listing scraping. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| PV-01 listing fields/media/embed rights/30-listing limit | Client builder/broker | Open — blocker | M1; blocks listings |
| PV-03 EMI formula/ranges/rounding/disclaimer | Client builder/broker + finance reviewer | Open — blocker | M1; blocks EMI |
| PV-04 inquiry statuses/assignment/reopen/retention | Client builder/broker | Open — blocker | M2; blocks leads |
| PV-05 public inquiry fields/consent/spam/rate limits/duplicates | Client builder/broker + Studio lead | Open — blocker | M1; blocks inquiries |
| PV-06 lead export fields/formula escaping/fixtures/acceptance signatory | Client owner | Open — blocker | M2/M3; blocks export/acceptance |
| PV-02 360 embed providers/hosts/paths, iframe policy and no-Mapbox boundary | Client builder/broker + Studio lead | Resolved for this pilot, client sign-off required | Embed-only; managed maps/tours need new scope |
| PV-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
