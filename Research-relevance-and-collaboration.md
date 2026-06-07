Evidence Factory is a concrete research and engineering artifact for exploring executable AI governance: how governance requirements can be translated into machine-verifiable policies, CI/CD gates, provenance-preserving evidence bundles, and auditable system documentation.  The research questions fall into the following categories:

1. [Verification: how deep can decidable checks go?](#verification) 
2. [Validation: are we checking the right thing?](#validation)
3. [Grounding in extralinguistic reality](#grounding)
4. [Evidence epistemics and trust](#epistemics)
5. [Governance of the governance system](#governance)

---

## The four-layer model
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

<a name="verification" />

### 1. Verification: how deep can decidable checks go?

**What is the full set of decidable cross-artifact consistency checks (L3)?** Referential consistency--the model version in the risk assessment matches the model card, the dataset cited in the evaluation is the one the system was trained on--is decidable over the artifact set.  The open question is how far that reaches before it stops being mechanical.  This is closer to cataloguing than to research, and most of it belongs in the issue tracker, e.g. :
    - Buildable cataloguing includes an explicit requirement→evidence map ([#5](https://github.com/navikt/evidence-factory/issues/5)) 
    - Embedding the governing policy version in each attestation ([#31](https://github.com/navikt/evidence-factory/issues/31)), 

**Where exactly is the L3 coherence/L4 grounding boundary?**  A consistency check is decidable as long as everything it compares lives in the artifact set. The moment a check needs to ask whether an artifact matches _the running system_ rather than _another artifact_, it has crossed into grounding and is no longer decidable over the bundle. Drawing that line precisely tells us which coherence claims the factory can actually make.

<a name="validation" />

### 2. Validation: can "are we checking the right thing" be made tractable without faking decidability?

**Which obligations land on the validation axis at all?** Before asking how to validate, we should ask which obligations even need it. Each AI Act obligation falls into one of three buckets: those that admit a decidable check (verification), those that require an interpretive call (validation), and those that require an oracle on the running system (grounding). 

**Construct validity: is there anything systematic between assertion and decision?**  Does passing `human-oversight.json` actually demonstrate that meaningful human oversight under [Article 14](https://explorer.artificialintelligenceact.eu/en/#article-14) has been achieved? Today the answer is "a jurist says so." The question is whether structured argumentation, adversarial review, or inter-rater reliability across jurists can make that judgment _contestable and reproducible_ without pretending it's mechanical. The buildable element of this question (#5), an explicit requirement → evidence map) makes the mapping _queryable_ but not _correct_; whether the mapped evidence actually satisfies the obligation is what we need to figure out.  It would be interesting if we had a method that makes two jurists' disagreement _locatable_--pinned to a specific premise--rather than just a clash of vibes.

**Can LLMs or formal methods do semantic validation in the pipeline?**  This is a tempting mechanism for the construct-validity gap: have a model read the governance documentation and the regulation and judge correspondence, inside CI.  But we can still have compliance theater with robot actors.  Second, formal verification doesn't escape the problem, it relocates it: verifying a document against the AI Act presupposes a formal *specification* of the AI Act, and that specification is an interpretation, and now harder to contest because it's in logic.  

**Coverage: how do we know the encoded set covers the legal corpus? Can coverage be measured, or only asserted?**  Fail-closed guarantees soundness over what's encoded, but it doesn't say anything about what's missing, and obligations missing checks are a dangerous failure mode.  Plus, the corpus isn't a fixed list.  Obligations get interpreted, they overlap, and the set of high-risk obligations grows toward the 2027 deadline.  So this may be irreducibly a matter of argued coverage rather than measured coverage.  A meta-policy layer that proves properties _about_ the policy set could be interesting, for example using an SMT solver like Z3 on a claim like "this policy set is sound with respect to Article 9." But then we're just dealing with the relocation problem again: "sound with respect to Article 9" presupposes a formal *specification* of Article 9, and that specification is itself an interpretation. ([#10](https://github.com/navikt/evidence-factory/issues/10) tracks the internal-soundness element.)

**Can the purpose classification itself be governed?** "Govern the claim, not the construction" relies on intended-purpose classification, which is human-asserted and exactly the kind of thing that "fail-closed" can't validate.  Can that single load-bearing input be evidenced, challenged, version-controlled, and audited like any other claim, or is it a foundation the rest of the system has to take on faith?  The buildable element (cryptographic pre-commitment to the classification before training, issue #9) makes the input _immutable and tamper-evident_, not _valid_. It prevents post-hoc rationalization, but it does nothing to establish that the classification was right in the first place.

**Does one-interpretation-per-obligation survive the ways in which obligations interlock?** Article 9 risk management feeds Article 14 human oversight feeds Article 13 transparency.  If the interpretation artifact ([design principle](Design-principles/) 8) assumes a clean one-note-per-obligation mapping, it may not survive contact with obligations that are genuinely entangled.  What's the artifact model when an interpretation has to span several obligations at once?  Basically, how do interpretations compose?

<a name="grounding" />

### 3. Grounding: the L4 boundary

The deepest cluster, and the one most likely to stay open. Grounding asks whether a claim stays true of the running system as the world moves...and no artifact can answer that about itself.

**The trigger/invalidation mismatch.** Re-evaluation triggers on a change in the code, whereas evidence is invalidated by a change in the _world_: data drift, a shift in deployment context, a model provider silently updating behavior behind an API, a regulatory reinterpretation. How do we detect that evidence has gone stale when nothing in the repo moved? This is the core open problem of the whole lifecycle claim. The buildable element of this issue (re-running a certified eval protocol on trigger and comparing to the evidence-bundle baseline, [#17](https://github.com/navikt/evidence-factory/issues/17)) handles the part where _something in the repo moves_.  Is it possible to find non-code change-sensors that trigger re-evidencing?  We also owe an honest account of what such sensors structurally can't catch.

**What counts as an adequate oracle?** "Stays true of the running system" needs an oracle outside the artifact. For which obligations is runtime monitoring an adequate oracle, and for which is human review required?

**Can the handoff stay inside the evidence trail?** At L4 the factory hands off to runtime monitoring and human review. The risk is that the handoff becomes the place evidence goes to die. Can the _result_ of a human review or a monitoring alert re-enter the trail as a first-class, causal artifact,  so the trail doesn't simply stop at the boundary of what's mechanical?

**Is L4 machine-checkable at all, or only routable?** It may be that grounded validity is always a human or process property, and the most the factory can honestly do is _route to_ it, it can't ever _establish_ it. If so, naming that boundary precisely matters more than pretending to close it. Filing a boundary as a TODO is how a project fails its own falsifiability test.

<a name="epistemics" />

### 4. Evidence epistemics and trust

**Causal byproduct vs. separately-authorable assertion.** A test report from a real run is causally downstream of the work it attests; a hand-authored `human-oversight.json` is an assertion wearing a byproduct's clothes. An L1 presence check can't tell them apart, and that means that "evidence as a byproduct" only carries trust for the artifacts that genuinely are a byproduct. Can the distinction be made machine-_detectable_, or at least machine-_visible_?  A status enum requiring each claim to declare its verification layer (`assertion_only | existence | structure | coherence | grounded_validity`) and status ([#26](https://github.com/navikt/evidence-factory/issues/26)) makes the gap visible.  But declaration of which byproducts are genuine causal byproducts is still self-reported.  Can we figure out a way to attest the provenance of the evidence-generating _step_, not just the evidence itself?  Provenance attestation in the [https://slsa.dev/](SLSA) sense, applied to governance artifacts rather than build artifacts?

**Attestation chaining across a system of systems.** Each AI system carries its own evidence bundle. Can those attestations be _composed_, so we can prove properties about the combination, not just the parts?  Composing attestations whose referents all live in the artifact set is decidable in principle; the formal target is a verifiable claim like "this human-in-the-loop workflow, composed of these three components, satisfies its oversight requirement." (The "satisfies its oversight requirement" clause is where composition touches validation.)  So we can imagine a composition method that states which combined properties are decidable over the bundle and which smuggle in a validation call. (This is premature ATM since the workflow is single-model, so there's nothing to compose, see [#16](https://github.com/navikt/evidence-factory/issues/16).)

**Minimal TCB, and is keyless signing legally sufficient?** What is the smallest trusted computing base for the integrity claim?  With Sigstore keyless signing, that's Fulcio, the Rekor transparency log, and the OIDC identity provider. The open legal question is whether that satisfies the AI Act's technical-documentation and record-keeping obligations (Annex IV), or whether eIDAS-qualified signatures are required for evidence meant to hold up before a supervisory authority ([#35](https://github.com/navikt/evidence-factory/issues/35)). A related precondition underlies the legal question: a complete Annex IV(2)(g) record has to state which governance policy version performed each evaluation ([#31](https://github.com/navikt/evidence-factory/issues/31)).

<a name="governance" />

### 5. Governance of the governance system

**What makes a waiver a control rather than theater?** A waiver that the team can self-approve is recorded, exceptional...and useless. The override path is a major weakness in fail-closed.  Who may grant a waiver, on what grounds, with what expiry, reviewed by whom...and can the _authority_ to grant one be itself bounded and evidenced, not merely the waiver recorded after the fact?

**Does compliance-as-code create a responsibility gap?** When the gate passes green and the system still harms someone, who is accountable? There's a risk that a passing check becomes a moral crumple zone, diffusing the accountability the law assigns to a named provider or deployer into "the system said it was fine."  This is the question most likely to come from outside the engineering frame, which is exactly why it should be named first rather than discovered late.