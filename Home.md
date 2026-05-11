# Welcome to the Evidence Factory wiki!

## Scope

This PoC uses a low-risk, decision-support scenario with synthetic data. The ML aspects are deliberately minimal; the governance architecture is the primary exhibit.  The model is a build artifact produced by the repo itself.  There are no dashboards or bespoke infra--this is a kernel, not a platform.  

## Repository layout

- `src/` — training + evaluation code
- `scripts/` — evidence assembly utilities
- `governance/` — **governance inputs** (JSON; bundled + hashed + gated)
- `policy/` — OPA/Rego policies executed by Conftest
- `.github/workflows/` — CI pipelines
- `tests/` — Python tests (pytest) for evidence assembly
- `evidence/` — generated artifacts (never hand-edited; gitignored)
- `build/` — generated model artifacts (gitignored)

