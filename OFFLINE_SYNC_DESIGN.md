# Offline Synchronisation Design (proposal)
Mechanisms: client-generated IDs, idempotency keys, durable queue, retry with backoff, duplicate and conflict detection, record versions, attachment resume, audit history, timestamp provenance.
States shown to users: saved locally, waiting to synchronise, in progress, synchronised, failed, requires user intervention.
Starting conflict policy (needs safety-team approval):
| Record | Policy |
|---|---|
| Hazard, incident | Never overwrite; keep both versions; flag for review |
| Inspection | Merge per item; flag conflicts |
| Permit | Server state wins; expired or revoked permits reject offline actions |
| Critical control verification | Retain every submission; deficiency wins |
| Corrective action | Authorised role changes only; conflicts to human review |
| Shift handover | Immutable once submitted; amendments as addenda |
Alerts queued locally are never described as delivered; users are directed to the approved site emergency process.
