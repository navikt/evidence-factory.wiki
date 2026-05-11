CI is the source of truth.  Here's a high-level explanation of what happens on PR:

1. train + eval (small, deterministic)
2. generate SBOM
3. run vuln scan (Trivy; workflow fails on HIGH/CRITICAL — fix or ignore before merge)
4. assemble evidence bundle + manifest
5. run policy gates
6. upload evidence artifacts

On push to `main`:

- optionally sign the evidence bundle (keyless signing) and upload signature artifacts

