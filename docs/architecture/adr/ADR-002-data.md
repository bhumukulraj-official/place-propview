# ADR-002 — PostgreSQL for listings, EMI versions and inquiries

- **Status:** Accepted
- **Context:** Listings, embeds, EMI assumptions and inquiries must be reproducible and workspace-scoped. Public inquiries can be retried and lead exports must not duplicate.
- **Decision:** Use PostgreSQL for `Listing`, `EmbedAllowlist`, `EMISetting`, `Inquiry`, `LeadEvent`, `ExportBatch` and `AuditEntry`. Store rights confirmation and EMI formula/version with the listing/inquiry snapshot. Enforce the 30-listing limit, workspace scope, unique inquiry idempotency keys and unique export IDs.
- **Consequences:** Listing/EMI/lead evidence is auditable and retries are controlled. The client must approve retention and rights/formula ownership. Exact constraints/indexes are set after PV-01 to PV-06 close.
