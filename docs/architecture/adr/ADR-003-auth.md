# ADR-003 — Operator and public-inquirer authorization

- **Status:** Accepted
- **Context:** Operators manage listings and leads, while the public may only view published listings/EMI and submit an inquiry. Inquiry contact data is private.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and workspace-scoped authorization. Public routes expose only published listing/EMI fields and an inquiry form with consent/rate limits. Worker may validate embeds/compute EMI/projections but cannot publish, approve rights or assign leads. Every lead/export query checks workspace ownership; anonymous admin access is denied.
- **Consequences:** No public lead board or cross-workspace access is built. The client must own operator offboarding and inquiry retention. Multi-office or public account features need a new ADR and price.
