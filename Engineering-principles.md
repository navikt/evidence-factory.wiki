These implementation discipline principles keep the design commitments honest.

## Governance implementation
* **Policy as code.**  Governance rules live in version-controlled source code. They are unit-tested, run locally and in CI, and fail the pipeline when required evidence is missing or invalid.
* **Human-readable audit trail.**  Evidence artifacts and schemas, policy intent documentation, traceability records, and evaluation results are structured or documented so that governance specialists don't need developer support to be able to follow the chain from compliance claim to supporting artifact. 
* **Explicit policy coverage.**  A governance claim counts as verified only when an automated check can fail against the claim.  An unverified claim is an explicit state, not an absence of metadata.

## Evidence integrity 
* **Mandatory provenance.**  Every evidence artifact records where it came from: source inputs, generating script, git commit, and CI run.
* **Generated, append-only evidence semantics.**  Meaningful changes generate new evidence artifacts rather than editing the previous ones.  Evidence is never hand-edited.  Outputs feeding downstream recorded evidence may be rebuilt; once an artifact is recorded as evidence in a governance claim, it is immutable, versioned, or tamper-evident.
* **Reproducible behavior.**  Versions, dependencies, seeds, and inputs are explicit, allowing outputs to be regenerated and compared across machines. Avoid dependencies on local state, network access, or mutable external services.
* **Idempotent automation.**  Automation is safe to rerun. Running a step twice doesn’t corrupt state, duplicate evidence, or produce a different result unless the inputs have changed.
* **Content-addressed artifacts.**  Artifact identity is bound to a cryptographic digest of the contents.  Hashes make changes detectable even when filenames, locations, or metadata change. 

## Hygiene and DevEx
* **Least privilege.**  Credentials are minimized and scoped to what each step actually needs. Build, test, policy, and publishing steps don’t share unnecessary authority. 
* **Test behavior, not scaffolding.**  Unit tests should verify the property a component promises to preserve (e.g. determinism, provenance preservation, validation failure, stable artifact identity) rather than duplicating the component’s internal structure.
* **Fail fast, loud, and actionably.**  A failure stops the pipeline as early, explains what caused the error, and gives the next concrete repair step.  Failures are clear enough for a developer to fix without needing a governance interpreter. 
