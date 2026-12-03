# Product requirements — PropView 360

Status: approved for build. Budget envelope: ₹33,000.

## Business problem
Individual builders can't afford 99acres premium. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Real Estate Builder; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Publish up to 30 property listings.
2. **F2:** Embed client-supplied 360 tour links.
3. **F3:** Provide illustrative EMI calculator with disclosed assumptions.
4. **F4:** Capture inquiries into a simple lead board.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `draft → published → inquiry_received → followed_up → closed`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- Client must verify listing rights and advertised claims.
- Maps/tour hosting billed separately.
- EMI is illustrative not a loan offer.

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens where a web UI is included. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
Confirm actual client, user roles, permission matrix, sample inputs, provider eligibility, allowed data processing region, consent/retention policy, expected volume and acceptance signatory. Confirm whether original claims deferred by SCOPE.md need a separately priced phase.
