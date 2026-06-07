This is the contributor reference: environment, data rules, and how to verify a change. It assumes you've run the project once.  If not, start with the [quickstart in the README](../blob/main/README.md#local-quickstart). 

CI is the source of truth, so local runs are for fast iteration; the authoritative bundle is always the one CI produces.

## Environment

The repo is environment-agnostic. It makes no assumptions about where you develop. One supported setup is a sandbox VM with browser-only access, which keeps the blast radius of a compromised workstation small and mirrors the least-privilege discipline the pipeline itself follows:

- run commands inside the sandbox, not on the host
- keep the workstation a thin client — no local state the build depends on
- use minimal, repo-scoped GitHub credentials
- never store tokens in tracked files

Use Python 3.13 to match CI and the pinned dependencies (see `.python-version`).

## Data handling

This is a public repository. It must contain **synthetic data only** — no secrets, internal URLs, PII, or internal documents. That rule is what lets the project be open at all, and it's enforced, not merely requested.

- if you're unsure whether something is safe to include, omit it and leave a `TODO`
- the full list and the agent-enforcement policy are in [`AGENTS.md` § Anonymity and data handling](https://github.com/navikt/evidence-factory/blob/main/AGENTS.md#anonymity-and-data-handling), which is canonical — this is a summary

## Verifying a change

Test effort is concentrated on the two surfaces where the value lives — evidence assembly and policy. Run both before opening a PR.

Python tests (evidence assembly):

```bash
pip install -r requirements-dev.txt
python -m pytest tests/ -v
```

Policy unit tests (the enforcement surface):

```bash
conftest verify --policy policy
```

(requires [Conftest](https://www.conftest.dev/))

Also run the scope preflight (the same early scope gate CI runs) so routing is settled off the pipeline rather than discovered in it. Those commands, plus the full local run, are in the [README](../blob/main/README.md#local-scope-preflight).

**Local vs CI.** The full policy gate needs the SBOM and vulnerability-scan outputs, which CI produces before assembling the bundle. A quick local run can skip them, but the gate fails until they're present — so for a faithful check, run the full pipeline in the sandbox, or rely on CI.

## Working with AI agents

If you drive changes through an AI agent, the repo's conventions for branching, diffs, verification, and change policy are in [`AGENTS.md`](https://github.com/navikt/evidence-factory/blob/main/AGENTS.md). The anonymity and repo-convention rules there apply to agent-authored changes exactly as they do to human ones.