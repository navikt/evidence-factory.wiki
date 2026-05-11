# Architecture

## Two-layer model

**Governance kernel (definition)**

- Defines required evidence and invariants (via stable filenames + schemas + policy rules).
- Establishes what must exist for a build/release to be considered acceptable.
- (Optionally later) defines exception/waiver semantics.

**Evidence factory (enforcement)**

- Trains a small model.
- Runs evaluation.
- Generates supply-chain artifacts (SBOM, vulnerability scan).
- Assembles a deterministic evidence bundle with a hash manifest.
- Validates the bundle with policy-as-code.
- (On main) signs the bundle for tamper-evidence.

## Evidence bundle contract

Each CI run produces:

- `evidence/manifest.json` — list of included files with SHA256 hashes (the primary receipt); in CI also includes `git_sha` and `ci_run_url` for auditability
- model artifacts + metadata (`model.joblib`, `train_meta.json`, etc.)
- `eval.json` — evaluation report tied to the model artifact
- governance JSON files copied from `governance/`
- CI-only artifacts:
  - `sbom.spdx.json`
  - `trivy.sarif`
- `evidence-pack.tgz` — portable bundle containing the above

The manifest is the main object validated by policy-as-code.
