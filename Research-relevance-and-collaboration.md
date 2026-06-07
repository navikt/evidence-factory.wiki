Evidence Factory is a concrete research and engineering artifact for exploring executable AI governance: how governance requirements can be translated into machine-verifiable policies, CI/CD gates, provenance-preserving evidence bundles, and auditable system documentation.

## Areas of interest

The project is relevant to research on trustworthy AI, public-sector AI governance, compliance-as-code, AI assurance, model documentation, auditability, and the boundary between automated verification and human/legal judgment.

Contributions and critique are especially useful around evidence semantics, policy formalization, auditability, verification limits, and realistic public-sector scenarios.

Researchers in the following areas will find relevant open questions to explore, and are encouraged to contribute their insights to the project:

- **Legal scholars:** construct validity, coverage against the corpus, interpretation entanglement, the responsibility gap.
- **Formal methods/math:** the decidable L3 predicate set, the L3/L4 boundary, whether grounding is checkable at all.
- **AI assurance / security:** grounding oracles, the change-sensor problem, the TCB and provenance-attestation questions.
- **Ethicists:** the responsibility gap, and whether routing-to-human-review at L4 is an honest handoff or a way to launder a hard problem.

### Research vs. engineering problems

Open research problems and open engineering problems should be handled differently.   Engineering problems are unbuilt but tractable. We can say what would count as solving them.  Those problems live in the [issue tracker](https://github.com/navikt/evidence-factory/issues). Research problems are different: genuinely unsolved, sometimes unsolvable in principle, and not closable by writing more code. Some, if answered, would change how we understand the whole approach. This page is for those.

As questions get answered or reframed they should migrate:
- into the issue tracker if they turn out to be engineering problems
- into the [design principles](Design-principles/) if they reshape a principle
- into a sharper form in this list

A question that stops being falsifiable doesn't belong here at all.

## Open research questions