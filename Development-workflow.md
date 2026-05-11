This repo is environment-agnostic. One supported workflow is developing inside a sandbox VM with browser-only access.

Guidelines:

- run commands in the sandbox environment
- keep the workstation a thin client
- use minimal, repo-scoped GitHub credentials
- do not store tokens in tracked files

For how AI agents should work in this repo (branching, diffs, verification, change policy), see AGENTS.md.

## Anonymity and data handling

This repo must not contain sensitive data: synthetic data only; no secrets, internal URLs, PII, or internal docs. Full list and agent enforcement: [AGENTS.md § Anonymity and data handling](https://github.com/navikt/evidence-factory/blob/main/AGENTS.md#anonymity-and-data-handling). If unsure, omit the material and leave a TODO.