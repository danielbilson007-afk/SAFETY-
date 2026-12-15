# Requirements Specification (Draft register)
Statuses (Section 42): Not assessed, Approved, In progress, Implemented, Tested, Verified, Deferred, Rejected with justification. All rows below are **Not assessed**.
Priority: P0 safety/security critical, P1 core, P2 important, P3 later. Phase = target execution phase.

| ID | Requirement | Source | Pri | Phase |
|---|---|---|---|---|
| ORG-001 | Hierarchy Organisation > Business Unit > Mine > Department > Operational Area > Work Area > Shift > Team; contractors | S26 | P0 | 4 |
| ORG-002 | Strict tenant, site and record-level isolation, tested | S9, S26 | P0 | 4 |
| ORG-003 | Per-site configurable module activation | S26 | P1 | 4 |
| SMS-001 | Executive dashboard with documented KPIs (LTIFR, TRIFR, TRIR, etc.) | S5.1 | P1 | 5 |
| SMS-002 | Hazard reporting incl. media, GPS, anonymous option | S5.2 | P0 | 5 |
| SMS-003 | Configurable risk management, 5x5 matrices, history | S5.3 | P0 | 5 |
| SMS-004 | Incident and near-miss management, investigation tools | S5.4 | P0 | 5 |
| SMS-005 | Inspections and audits, digital checklists | S5.5 | P1 | 5 |
| SMS-006 | Permit-to-work with backend-enforced rules | S5.6 | P0 | 6 |
| SMS-007 | Mobile equipment and traffic management | S5.7 | P1 | 6 |
| SMS-008 | Geotechnical and ground control | S5.8 | P1 | 6 |
| SMS-009 | Blasting administration (no replacement of legal controls) | S5.9 | P0 | 6 |
| SMS-010 | Occupational health with strict confidentiality | S5.10 | P0 | 6 |
| SMS-011 | PPE management | S5.11 | P2 | 6 |
| SMS-012 | Training and competency; block unqualified assignment | S5.12 | P0 | 6 |
| SMS-013 | Contractor safety management | S5.13 | P1 | 6 |
| SMS-014 | Emergency management with documented fallback | S5.14 | P0 | 6 |
| SMS-015 | Environmental and tailings (GISTM where applicable) | S5.15 | P1 | 6 |
| SMS-016 | Shift handover | S5.16 | P1 | 6 |
| SMS-017 | Corrective and preventive actions with effectiveness review | S5.17 | P0 | 5 |
| CCM-001 | Critical risk register: unwanted events, threats, preventive and mitigating controls | S27 | P0 | 5 |
| CCM-002 | Verification records, dashboards, escalation on failure | S27 | P0 | 5 |
| CCM-003 | AI can never clear a failed critical control | S6.8, S27 | P0 | 5, 9 |
| DOC-001 | Controlled document lifecycle; superseded versions never shown as current | S28 | P0 | 6 |
| AI-001 | Data readiness assessment before modelling | S29 | P0 | 9 |
| AI-002 | Model evaluation metrics, false-negative focus | S29 | P0 | 9 |
| AI-003 | Model lifecycle records, approval, rollback | S29 | P1 | 9 |
| AI-004 | Safe fallback; no fabricated predictions | S29 | P0 | 9 |
| AI-005 | Governed agents, same authorisation as users, prompt-injection defences | S30 | P0 | 9 |
| AI-006 | Human approval for consequential decisions | S6.8 | P0 | 9 |
| GIS-001 | Location source, accuracy, timestamp; no false underground precision | S31 | P1 | 10 |
| HF-001 | Fatigue and human factors without diagnosis or automatic discipline | S32 | P1 | 6 |
| MOB-001 | Field-first usability (gloves, sunlight, low-end devices) | S33 | P0 | 3, 7 |
| MOB-002 | Offline capture, client IDs, idempotency, conflict handling | S8, S34 | P0 | 7 |
| MOB-003 | Sync states shown; queued alert never described as delivered | S8, S34 | P0 | 7 |
| INT-001 | IT/OT separation; no equipment commands | S7, S35 | P0 | 10 |
| INT-002 | Per-integration documentation and monitoring | S35 | P1 | 10 |
| REG-001 | Jurisdiction-configurable regulatory register with sources | S12, S36 | P1 | 8 |
| REG-002 | Legal review before rules treated as approved | S36 | P0 | 8 |
| RPT-001 | KPI definitions (formula, numerator, denominator, exclusions) | S37 | P1 | 8 |
| BCP-001 | RTO/RPO, encrypted backups, tested restores | S38 | P0 | 12 |
| NOT-001 | Notification and escalation engine; never report queued as delivered | S10 | P0 | 5 |
| RBAC-001 | 20 suggested roles, custom roles, separation of duties, backend enforcement | S9 | P0 | 4 |
| SEC-001 | Argon2id hashing, reset tokens, session invalidation | SEC S6 | P0 | 4 |
| SEC-002 | Rate limiting, MFA for privileged accounts | SEC S4, S8 | P0 | 4 |
| SEC-003 | Input validation, XSS, CSRF, SSRF, upload controls, CSP, headers, CORS | SEC S9-S20 | P0 | 3-11 |
| SEC-004 | Secrets management, history scan, .env.example | SEC S3, S7, S13 | P0 | 3 |
| SEC-005 | Threat model, SAST, DAST, SCA, penetration test | S16, S39 | P0 | 11 |
| SEC-006 | Data classification, privacy impact assessment | S39 | P1 | 2 |
| DES-001 | Design tokens, component library, light and dark themes | S13, DES P9, P15 | P1 | 3 |
| DES-002 | WCAG 2.2 AA; no colour-only status | S13, S45 | P0 | 3 |
| DES-003 | Authentication screens and form principles | DES P3 | P1 | 3-4 |
| GOV-001 | Traceability matrix kept current | S42 | P0 | all |
| GOV-002 | GitHub protections, CI, release governance | S17, S40 | P1 | 3 |
| GOV-003 | Handoff report updated each phase | S23, S48 | P1 | all |
| UAT-001 | UAT and controlled pilot | S41 | P1 | 12 |

Further rows to add in Phase 2: every sub-item in Sections 5 and 6, and all 20 execution rules (S21).
