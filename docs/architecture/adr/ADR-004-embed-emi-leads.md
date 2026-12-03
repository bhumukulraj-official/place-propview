# ADR-004 — Allowlisted embeds, versioned EMI and idempotent inquiries

- **Status:** Accepted
- **Context:** Arbitrary embeds can introduce script/clickjacking risk, EMI can be mistaken for a loan offer, and public inquiry retries can duplicate leads.
- **Decision:** Allow only approved HTTPS 360 embed hosts/paths with a restrictive iframe policy and rights confirmation; never render arbitrary operator HTML. Compute EMI using the approved formula/rounding with visible assumptions and a not-a-loan-offer disclaimer. Validate inquiry consent/fields, rate-limit public submissions and use an idempotency key for retries. Lead status/assignment and export are operator-only, audited actions.
- **Consequences:** Embed and EMI behavior is bounded and leads are controlled. The client must close host/formula/inquiry rules. Managed tours, loan eligibility or CRM sync require new scope and security/provider review.
