# ADR-001 — Next.js full-stack application with embed-only tours

- **Status:** Accepted
- **Context:** PropView 360 needs listing pages, client-supplied 360 embeds, EMI calculation and an inquiry board for one workspace. No managed map/tour provider is required.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules. Render 360 tours only through allowlisted client-supplied HTTPS embeds; do not add Mapbox, a managed tour service or arbitrary embed HTML. Compute EMI server-side from the approved formula.
- **Consequences:** One deployment fits ₹33,000 and no map/tour API contract is needed. The client must confirm embed rights/hosts. A managed map/tour integration requires a new ADR, integration contract and scope/price review.
