# Risk Register (initial)
| ID | Risk | Rating | Mitigation |
|---|---|---|---|
| R-01 | Scope drift from conflicting specifications | High | Single authoritative text, traceability, owner sign-off |
| R-02 | Cross-tenant data leakage | Critical | RLS, isolation tests, AI retrieval filters |
| R-03 | Offline alert mistaken for delivered | Critical | Explicit sync states, fallback instructions |
| R-04 | AI influences critical control status | Critical | No write path, human approval |
| R-05 | Predictions from insufficient data | High | Readiness gate, rule-based fallback |
| R-06 | Misleading cross-site benchmarking | Medium | Metric catalogue |
| R-07 | Location or fatigue data misuse | High | Access limits, privacy assessment |
| R-08 | IT/OT boundary compromise | Critical | Segregation, no command path |
| R-09 | Unreviewed regulatory content treated as law | High | Legal review gate |
| R-10 | Project too large for uncontrolled delivery | High | Phases, approval gates |
| R-11 | No existing repository assessed; hidden legacy code or secrets | Medium | Re-run Phase 1 if a codebase exists |
