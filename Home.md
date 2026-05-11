## Conceptual foundations

### The Problem

Most AI governance today works like this: a team builds a system, someone fills in a compliance template, a reviewer checks the template (maybe!), and everyone moves on. The documentation exists, but nothing structurally connects it to the system it describes. Nothing prevents it from going stale. Nothing verifies that the claims in it are true.

This is compliance theater. It produces artifacts that look like evidence but function as narrative.  

The Evidence Factory asks a different question: what if governance requirements were executable, and compliance failures were build failures?

### Compliance as infrastructure

At Nav, we often say that we want to make it "lett å gjøre rett" ("easy to do right").  The goal of the Evidence Factory is to make it "vanskelig å gjøre feil" ("difficult to mess up"). We're not building speed bumps on the road, we're engineering banked curves that allow teams to follow the curves at full speed and enjoy the ride.

In practice this means encoding governance requirements as policy-as-code (OPA/Rego) and enforcing them as CI/CD pipeline gates. A system cannot be built and deployed without producing the evidence that governance requires. It's like automated tests: developers don't need to remember to test, since the automated tests make untested code unshippable.

The phrase "make governance compile" is meant literally. Governance requirements are treated as a specification that the development process must satisfy. The requirements are verified automatically and continuously, not checked once in a review meeting.

### Verifiability is not traceability

**Traceability** is the ability to follow a chain of artifacts: this model was trained on this data, evaluated with this metric, documented in this file. Traceability is a technical property of the pipeline.  **Verifiability** is stronger. Verifiability asks if an independent party can determine whether a compliance claim is actually true or not.  A document that says "a risk assessment was conducted" may be *traceable* (it exists, it's linked to the system), but it's only *verifiable* if someone can check whether the risk assessment actually covers what it claims to cover, and whether its conclusions hold.

Traceability is a necessary precondition for verifiability, but it isn't sufficient. The verification layers in this project map directly onto this gap:

| Layer | What it checks | Property |
|-------|---------------|----------|
| 1. Existence | The required files are present and non-empty | Traceability |
| 2. Structure | The files contain the sections and fields the regulation requires | Traceability + |
| 3. Coherence | The content is internally consistent and semantically valid | Approaching verifiability |
| 4. Grounded validity | The claims in the documentation are true, given the current state of the system and the world | Verifiability |
 
Layers 1–2 are engineering problems; layers 3–4 are research problems. We know how to check whether documentation exists and is structured correctly, but checking whether it's *true* is fundamentally a much more difficult problem that requires verifying claims against reality.
 
### Lineage
 
The policy-as-code approach comes from infrastructure-as-code and DevSecOps practices, where security policies are enforced in CI rather than reviewed manually. Tools like [Open Policy Agent](https://www.openpolicyagent.org/) and [Conftest](https://www.conftest.dev/) were built for this pattern; the Evidence Factory applies them to AI governance rather than cloud infrastructure.

