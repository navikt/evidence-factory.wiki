# Policy-as-code gates

Policies live in `policy/` and are executed by **Conftest** against `evidence/manifest.json`.

Gates are intentionally strict about:

- required evidence presence
- basic structural sanity (e.g., non-empty governance files)
- CI-only requirements (SBOM and vuln scan outputs)

Policy failures must be *actionable* (e.g., “missing required file: governance/human-oversight.json”).