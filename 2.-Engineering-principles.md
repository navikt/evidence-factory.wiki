This repo follows a reproducible/declarative/supply-chain–aware style:

- reproducible/hermetic behavior (pinned versions, explicit dependencies)
- immutable/append-only evidence (new evidence per meaningful change)
- content-addressed artifacts (hashes as identity)
- idempotent automation (safe to rerun)
- policy-as-code enforcement (OPA/Conftest)
- least privilege (minimize and scope credentials)
- fail fast/loud/actionable
- receipts before dashboards
- test the guarantee, not the structure
- strict on evidence presence before strict thresholds (initially)