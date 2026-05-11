The [`governance/`](https://github.com/navikt/evidence-factory/tree/main/governance) folder holds structured JSON governance inputs that are treated as **required evidence** and included in the evidence bundle. Filenames are treated as a stable API. Each file has `schema_version`, `title`, and `body`.

Expected files (minimum kernel):

- `governance/intended-purpose.json`
- `governance/human-oversight.json`
- `governance/data-governance.json`
- `governance/risk-notes.json`
- `governance/traceability.json`

For agent conventions and enforcement (e.g. not adding/renaming these without alignment), see AGENTS.md § Repo conventions.