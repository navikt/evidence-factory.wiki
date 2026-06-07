The design of the Evidence Factory separates two things that usually get tangled: *what must be true* for a release to count as governed, and *the mechanisms that make it true and prove it*. The first is fixed and human-owned; the second is automated and runs in CI. Keeping them apart is what lets a governance specialist change a requirement without touching pipeline code, and what lest a developer change pipeline code without silently weakening a requirement.

## Definition vs. enforcement

**The governance kernel** defines the requirements. It specifies the evidence a build must produce and the invariants that evidence must satisfy,  expressed as stable filenames, JSON schemas, and policy rules. The kernel is the answer to "what counts as a governed release," and it's owned by the _people_ accountable for that answer, not by the build.

**The evidence factory** enforces those requirements in CI. After scope classification, CI runs only the steps needed for the detected change scope.
For governance/model-affecting changes, CI runs train/eval, generates supply-chain artifacts (an SBOM and a vulnerability scan), assembles the outputs into a deterministic bundle with a hash manifest, validates that bundle with policy-as-code, and on push to `main` signs it for tamper-evidence.

The kernel says what must exist; the factory produces it and checks it.

## The evidence bundle

Each CI run produces one bundle. The bundle is the deliverable.  Everything else is the means of producing it.

- **`evidence/manifest.json`:** the primary receipt. Every included file with its SHA256 hash. In CI it also records the `git_sha` and `ci_run_url`, so a bundle points back to the exact commit and run that made it. This is the object policy-as-code validates.
- **Model artifacts and metadata:** `model.joblib`, `train_meta.json` etc.
- **`eval.json`:** the evaluation report, tied to the model artifact it describes.
- **Governance inputs:** the JSON files from `governance/` (below), copied in as required evidence.
- **CI-only artifacts:** `sbom.spdx.json` and `trivy.sarif`
- **`evidence-pack.tgz`:** everything above as one portable bundle.

Because artifact identity is bound to content hashes, any later change to a recorded artifact is detectable even if its filename or location is unchanged.  The signing step on `main` extends the same guarantee of tamper-evidence.  

## Governance inputs

The `governance/` folder holds the human-authored half of the kernel: structured JSON files treated as required evidence and bundled, hashed, and gated like everything else. Filenames are a stable API, which is to say that a check refers to e.g. `governance/human-oversight.json` by name, so renaming a file triggers an explicit gate failure. Each file carries `schema_version`, `title`, and `body`.

## The pipeline

CI is the source of truth. A local run reproduces most of the steps, but the authoritative bundle is the one CI produces.  

### Scope routing (runs first)

Not every change invalidates every piece of evidence. A declarative scope map (`config/file-scope.json`) classifies what a diff touches, so CI routes the build accordingly and runs a scope policy check early, failing fast before the expensive train/scan steps. Which changes count as model-affecting versus governance-affecting is the load-bearing decision here, and it connects directly to the trigger/invalidation problem in [Research relevance](Research-relevance-and-collaboration): re-evaluation triggers on changes in the repo, but evidence is invalidated by changes in the world.

Note that this scoping is deliberately config, not governance evidence.  Routing metadata and compliance evidence are different kinds of things, and keeping them apart stops a CI-plumbing change from reading as a change to the evidence record.  But the _classification_ encoded here (which changes count as model-affecting versus governance-affecting) is the load-bearing decision for the lifecycle claim, and it's where the architecture meets its hardest open problem: re-evaluation triggers on a change in the *repo*, while evidence is invalidated by a change in the *world* (see [Research relevance](Research-relevance-and-collaboration)).

### CI steps

Once scope passes, the PR run proceeds:

1. train + eval (small, deterministic)
2. generate the SBOM
3. run the vulnerability scan (Trivy; the run fails on HIGH/CRITICAL findings)
4. assemble the evidence bundle and manifest
5. run the policy gates
6. upload the evidence artifacts

On push to `main`, the bundle is signed (keyless) and the signatures uploaded.  A local run can omit the supply-chain steps, and the policy gate will fail until they're present. 


## Policy gates

Policies live in `policy/` as OPA/Rego and run under Conftest against `evidence/manifest.json`. They are deliberately strict about a narrow set of things:

- required evidence is present
- governance files are structurally sane (e.g. non-empty)
- CI-only requirements (SBOM and scan outputs) are there

Gate failures must be actionable, naming the missing file, the error, and the fix, so a developer can clear it without a governance interpreter standing by, e.g. "missing required file: `governance/human-oversight.json`". 

## Where the tests are

Test effort is concentrated where the value proposition lives: in the evidence assembly and policy.

- **Evidence assembly.** Tests assert that the manifest covers exactly the expected files (governance inputs, model artifacts, eval report, and the supply-chain outputs when present). This protects the bundle contract against silent drift.
- **Policy.** Rego/Conftest tests guard the gates so a refactor can't quietly disable enforcement.

The ML code in `src/` is a minimal placeholder--just enough to give the pipeline real artifacts to bundle. Testing its determinism or eval schema is optional contract-testing of the placeholder, not the point.

What this architecture can and can't establish, and where it hands off to human judgment and runtime monitoring, is the subject of [Research relevance & open problems](Research-relevance-and-collaboration).