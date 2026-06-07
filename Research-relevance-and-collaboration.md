Evidence Factory is a concrete research and engineering artifact for exploring executable AI governance: how governance requirements can be translated into machine-verifiable policies, CI/CD gates, provenance-preserving evidence bundles, and auditable system documentation.

This project uses a four-layer model to label the depth of evidence:

- **L1 presence:** The evidence exists.
- **L2 structure:** The evidence is well-formed.
- **L3 coherence:** The claims are mutually consistent across artifacts (referential consistency, e.g. the model version in the risk assessment matches the model card).
- **L4 grounded validity:** The evidence stays true of the running system as the system, data, and context change. This is where the factory hands off to runtime monitoring and human review.

## Areas of interest

The project is relevant to research on trustworthy AI, public-sector AI governance, compliance-as-code, AI assurance, model documentation, auditability, and the boundary between automated verification and human/legal judgment.

Contributions and critique are especially useful around evidence semantics, policy formalization, auditability, verification limits, and realistic public-sector scenarios.

Researchers in the following areas will find relevant open questions to explore, and are encouraged to contribute their insights to the project:

- **Legal scholars:** construct validity, coverage against the corpus, interpretation entanglement, the responsibility gap.
- **Formal methods/math:** the decidable L3 predicate set, the L3/L4 boundary, whether grounding is checkable at all, and the limits of meta-policy verification for coverage (§2).
- **AI assurance / security:** grounding oracles, the change-sensor problem, attestation composition, the TCB and provenance-attestation questions.
- **Ethicists:** the responsibility gap, and whether routing-to-human-review at L4 is an honest handoff or a way to launder a hard problem.

### Research vs. engineering problems

Open research problems and open engineering problems should be handled differently. Engineering problems are unbuilt but tractable. We can say what would count as solving them. Those problems live in the [issue tracker](https://github.com/navikt/evidence-factory/issues). Research problems are different: genuinely unsolved, sometimes unsolvable in principle, and not closable by writing more code. Some, if answered, would change how we understand the whole approach. This page is for those.

As questions get answered or reframed they should migrate:

- into the issue tracker if they turn out to be engineering problems
- into the [design principles](Design-principles/) if they reshape a principle
- into a sharper form in this list

A question that stops being falsifiable doesn't belong here at all.

Where a research question has a buildable element that makes the question sharper or more visible without closing it, that element is referenced in the issue tracker. Be mindful of such buildable elements that can look like an answer while leaving the actual question open, e.g. by naming what building that element does *not* establish.

## Open research questions