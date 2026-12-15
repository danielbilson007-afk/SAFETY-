# System Architecture (PROPOSAL, not implemented)
Final choices are made and approved in Phase 2. Nothing below exists yet.

- **Style:** modular monolith first (S14); split services only with justification.
- **Database:** PostgreSQL; `tenant_id` and `site_id` on tenant data; row-level security plus service-layer checks; migrations versioned.
- **API:** versioned REST, server-side RBAC plus attribute checks (site, ownership, data class), every endpoint inventoried.
- **Web:** responsive app on a design-token component library; separate dark and high-contrast light themes.
- **Mobile:** Android and iOS; framework (Flutter, React Native, native) chosen by a documented decision (S4); encrypted local store; durable sync queue.
- **Files:** object storage, malware scanning, short-lived signed URLs.
- **Audit:** append-only, separately privileged, tamper-evident.
- **AI gateway:** single governed layer; identity, permissions, retrieval limits, output validation, logging, human approval.
- **Integration gateway:** isolated zone; one-way ingestion by default; no write path to operational technology.
- **Environments:** development, testing, staging, production with separate credentials.
