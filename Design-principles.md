Goals say something about _what_ a project intends to accomplish; design principles[*](#aims) guide our choices about _how_ to achieve those goals.  

In order to stay intellectually honest, every principle specifies what this project would look like if the choice had been made differently.  We list the PoC implementation status for every principle.  And since this is a governance system whose own claims have to survive scrutiny, we also address what the principle does _not_ establish.  

Check out the wiki page on [Research questions](Research-relevance-and-collaboration/) to see more about where we want to go.

<details><summary>Two axes: how deep the evidence goes, and what kinds of claim it supports:</summary>
<br>

This project uses a four-layer model to label the _depth_ of evidence:

- **L1 presence:** The evidence exists.
- **L2 structure:** The evidence is well-formed.
- **L3 coherence:** The claims are mutually consistent across artifacts (referential consistency, e.g. the model version in the risk assessment matches the model card).
- **L4 grounded validity:** The evidence stays true of the running system as the system, data, and context change. This is where the factory hands off to runtime monitoring and human review.

The _kinds of claim_ evidence can support are on a different axis:   

- **Verification:** Does the artifact satisfy the check?  This kind of claim is decidable and mechanical, and is what we're talking about at **L1 - L3**.  Verification answers the questions "Are we doing things right?" and "How thoroughly?".
- **Validation:** Does the check correspond to the legal obligation?  These kinds of claims are subject to interpretation, contestable, and are not machine-decidable.  They're determined by a jurist, not a hash. Validation asks: "Are we doing the right thing?"  
- **Grounding:** Does the artifact stay true of the running system as data, context, and providers drift? These are claims that can only be assessed by accessing extralinguistic reality. This is **L4**.  Grounding asks: "Does this represent what's actually happening in the real world?"  

Validation is the odd one out. Verification and grounding are really regions of the depth axis (L1–L3 and L4); validation sits off the stack entirely. A system can pass L1–L3 flawlessly and still fail validation, because validation asks whether the checks were the _right_ checks, not whether they ran _correctly_.

The Evidence Factory is strong on verification, deliberately modest about validation, and necessarily bounded on grounding. Each "What it doesn't establish" section below says which of the three a principle is reaching for, and where it stops.

</details>

## 1. Falsifiability

*What it means:* For each requirement, we define what counts as fulfilled and what counts as a deviation. The evidence either confirms or contradicts the claim.

*How we could have chosen differently:* The alternative is compliance as narrative, where the system's ostensible fulfillment of the requirements is described in prose that can't be contradicted. 

*Where we are now:* Gates encode pass/fail criteria against the evidence manifest, so a missing or malformed artifact fails the build. This is falsifiability at **L1–L2**.  

*What's not established:* Falsifiable checks are necessary, but they're not sufficient.  The check can be perfectly decidable ("Does human-oversight.json exist and match the schema?") and still be a poor proxy for the obligation it stands in for (real-life, meaningful human oversight under [Article 14](https://explorer.artificialintelligenceact.eu/en/#article-14)). That gap is _construct validity:_ does passing the check mean the obligation has actually been met? That's settled by a jurist, not by the check passing. Principle 8 is where we flesh out that claim.


## 2. Public rules, adversary-checkable integrity
*What it means:* The files that encode the organization's interpretation of the legal requirements, the evidence manifest, and the checks that gate the build are all public.  The manifest is content-addressed and signed, so its existence and integrity can be independently verified.  Anyone reviewing the evidence can recompute the hashes and verify the signature without taking the producer's word for it.

*How we could have chosen differently:* If the evidence exists at all, it often lives as a PDF report in an Enterprise Content Management system, or maybe even in a proper Governance, Risk, and Compliance system with role-based access control, audit logs, and tamper-resistant storage.  We still have to trust the producer's systems.  In high-risk public-sector use, however, the auditor is adversarial by design: a supervisory authority (Nkom), an appeals body (Nav klageinstans), a journalist exercising right of access.  Controls you have to trust fail precisely when trust is insufficient; evidence you can recompute does not.

*Where we are now:* Each run emits a content-addressed manifest bound to a commit and a CI run; on main the bundle is signed for tamper-evidence. Existence and integrity at L1–L2. The TCB composition (TCB = "trusted computing base", the components you have to trust for the integrity claim to hold) has not yet been specified.

*What's not established:* Signing and content-addressing give integrity and tamper-evidence. They do not give validity. A signature proves the bytes are unchanged since signing, not that they were true when signed. So this principle relocates trust, it does not remove it.  Verifying evidence validity still rests on the build environment and the legal interpretations.

## 3. Fail-closed

*What it means:* When required evidence is missing, the build stops.  _Blocked-until-shown-compliant_ is the default, not _allowed-until-shown-otherwise_.  This mirrors the AI Act's structure: a high-risk system must clear its conformity assessment and registration obligations before it is placed on the market or put into service.

*How we could have chosen differently:* The alternative is "fail-open", where we by default allow deployment with failing checks.  That usually becomes "ship first, document later": systems in production whose evidence is hypothetical or simply false.

*Where we are now:* Presence gates fail the pipeline on any missing required artifact, with an actionable message naming the file, the error, and the fix. Strict at L1. Override paths exist for DevEx, but a waiver is itself recorded evidence. 

*What's not established:* "Fail-closed" can make claims about the system's evidence as measured against the encoded requirement set, but it's silent about the _completeness_ of that set against the legal corpus.  Coverage of the encoding against the law is a separate, unguaranteed property that has to be tracked somewhere other than the gate.  Additionally, a waiver that the team can self-approve is exactly the kind of compliance theater we're trying to avoid by using this system: recorded, exceptional, and useless as a control. The authority to grant a waiver must itself be bounded and evidenced. 


## 4. Govern the claim, not the construction

*What it means:*  Governance is based on what the law actually cares about: outcomes and claims.  We encode what the system must demonstrate, not how it's built. A rules engine, a gradient-boosted model, and a foundation-model integration face identical evidence requirements so long as they serve the same purpose. The factory translates between pipeline outputs and legal obligations.

*How we could have chosen differently:* We could couple the checks to model internals, but then governance requirements must be reinterpreted every time the technology changes.  Or we could keep bespoke checklists per architecture type.  Both approaches result in multiple interpretations of the same requirements, which will lead to inconsistencies at scale.  

*Where we are now:*  The checks reference governance requirements, not system internals. Substrate-agnostic at L1–L2.

*What's not established:* This whole abstraction rests on one phrase: "so long as they serve the same purpose." Substrate-agnosticism relocates all of the interpretive burden onto the classification of intended purpose...exactly the kind of human-asserted, contestable input "fail-closed" cannot validate.


## 5. Central interpretation, local emission

*What it means:* A central governance team turns legal requirements into machine-checkable criteria; the systems that integrate the Evidence Factory emit the required evidence as a byproduct of their normal build and deployment, in the formats those pipelines already produce.  

*How we could have chosen differently:*  Rather than defining centrally what it means to be compliant, we could leave the legal interpretation up to the teams building the systems.  That would lead to multiple interpretations and a massive duplication of effort.

*Where we are now:* Compliance logic lives in policy-as-code. Currently only in this repo, but the design allows central definition. Evidence is produced automatically in the normal development process. Working at L1–L2 for a small subset of requirements. 

*What's not established:* Two limits here, both deliberate trade-offs rather than oversights: 
- Consistency cuts both ways: when the central interpretation is wrong, every integrated system is consistently, confidently wrong.
- The "byproduct" only carries trust when it's causally downstream of the thing it attests.  How we differentiate between causal byproducts vs. separately-authorable assertions is a major open issue.


## 6. The compliant path is the easy path

*What it means:* No motivation or memory required.  The factory is built so the compliant path is the easy one.  Documentation is an output of the work a team already does, not a separate, manual process. Error messages say what to fix, policies are readable for their target audience, and there is no deployment without passing the checks.  

*How we could have chosen differently:* We could leave compliance dependent on expertise, vigilance, patience, motivation, or threat of punishment, but then it's likely to get bypassed or completed in a perfunctory manner.

*Where we are now:*  Gate failures are actionable (e.g. `missing required file: governance/human-oversight.json`) Policies are public and human-readable, **L1–L2**. The wider claim is still partly aspirational: the factory is navigable by engineers, less so by the auditor reading the bundle cold. 

*What's not established:* "Hard to make mistakes" addresses accidental non-compliance. More sinister is the waiver path mentioned in principle 3 ("Fail-closed").  The mentioned waiver model needs to be decided upon: who may grant it, on what grounds, with what expiry, and reviewed by whom?

## 7. Evidence is append-only and lifecycle-long

*What it means:* Governance is integrated with the system from the first commit to decommissioning.  Version-controlled policies define what counts as a meaningful change. Each such change produces a new evidence package; previously-generated evidence is never overwritten. And a rollback is not an exit from the evidence trail; it's a new entry. Each evidence artifact records both the system version evaluated and the governance policy version that defined the criteria. The rules that encode governance requirements are versioned and amendable; corrections are tracked as changes, because governance criteria that can't be updated can't be improved.

*How we could have chosen differently:* The alternative is periodic or ad-hoc analysis.  But systems drift, get repurposed, get updated, get deprecated.  If the compliance documentation isn't tied to the actual changes that affect outcomes, it's likely to be out of date (which is to say, false).  If the governance criteria aren't version-controlled as well, we can't tell which criteria the system was evaluated up against.

*Where we are now:*  New evidence is produced per run.  Local runs save evidence to the `evidence` folder.  Runs on push to `main` currently store evidence attached to the [workflow run](https://github.com/navikt/evidence-factory/actions?query=workflow%3Aevidence-factory+branch%3Amain). Those artifacts are only retained for 90 days, however, so we'll need to figure out a new solution for that ([Issue #11](https://github.com/navikt/evidence-factory/issues/11)). Policy version is not yet embedded in evidence artifacts (see [Issue #31](https://github.com/navikt/evidence-factory/issues/31)). 

*What's not established:* Our trigger for re-evaluation is anchored to changes in the code, but it's largely real-world changes that invalidate the evidence: data drift, a shift in deployment context, a model provider silently updating behavior behind an API, a regulatory reinterpretation. This mismatch between what triggers a re-run and what actually invalidates evidence is the core open problem of the whole lifecycle claim, and it is where this principle hands off to grounding (L4).

## 8. Interpretation is a versioned artifact, separate from the check

*What it means:* The legal interpretation (what the obligation requires, and why) is a distinct, versioned, reviewable artifact addressing the question, the alternatives considered, the conclusion, and the consequence for the evaluation.  Checks reference the interpretations by ID and version.  This ensures that implementation bugs (check ≠ interpretation) and legal errors (interpretation ≠ law) can be contested independently.    

*How we could have chosen differently:* We could fuse the interpretation into the policy code. Then an interpretation dispute and a coding bug look identical to anyone reading the bundle cold — and the jurist has nowhere to register a disagreement except by editing executable code, which is the wrong instrument.

*Where we are now:* Not implemented (L0). No interpretations written yet; interpretation and check are currently fused in the policy code.

*What's not established:* Separating the interpretation makes it locatable, attributable, and contestable, but the validity of an interpretation is argued, not computed.  This principle just guarantees that there's a specific, versioned artifact to argue about.


***

<details id="aims">
<summary><strong>Nav's AI Management System's Design Principles</strong></summary>
<br>

The Evidence Factory (EF) is one of the ways we're operationalizing Nav's AI Management system (AIMS).  This means EF needs to be developed in concordance with Nav's AIMS Design Principles.

An AI governance system is more than a collection of requirements and documentation. It's the infrastructure for how we organize processes, assign responsibilities, and deploy tooling. While regulations and standards specify *what* we must achieve, these design principles set the direction for *how* we manage AI, given the context and constraints within which we operate. 

These principles act as a compass for developing the governance system itself. They ensure that Nav's employees, regardless of team or department, experience the AI governance system as coherent and recognizable. They help us make consistent choices about what to standardize, what needs flexibility, and what should be built directly into the workflow. 

*Note: These principles shape how we design and improve the governance system as a whole. They don't replace the specific assessments made for individual AI systems.* 

1. **Systematic and integrated:** AI governance can't happen ad hoc or in isolation. It has to connect with everything else Nav does, grounded in shared agency-level frameworks for management, quality, and internal control. Shared ground rules make it possible to compare results and learn across the organization.
    - *Reuse and adaptation:* We don't reinvent the wheel. Where possible, we use existing processes and roles and adapt them to cover the AI domain.
    - *Shared framework, local autonomy:* There's a clear balance between central control and local ownership. Principles, requirements, and templates are set at agency level; individual risk owners find the best solutions within those boundaries.
   - *Holistic perspective:* Quality and internal control are connected. The governance system should help us assess how changes in one process affect Nav as a whole.

2. **Proportionate and risk-based:** Governance must balance the drive to explore opportunities with the responsibility to operate safely and lawfully, taking users, society, employees, suppliers, and public trust into consideration. Requirements and oversight scale with uncertainty, risk, and consequence, with clear prioritization criteria so we're consistent about what triggers stricter requirements.
    - *Firmer governance where it counts:* Stricter requirements for assessment, documentation, decision authority, and control apply when the potential for serious harm is high or when uncertainty is substantial.
    - *Resources where the need is greatest:* We direct support, capacity, and expertise to where risk or complexity warrants it, while avoiding making low-risk work unnecessarily burdensome.

3. **Lifecycle-oriented and learning:** Governance is not a one-time exercise at launch. It must follow systems from start to finish. We continuously use what we learn to make governance simpler and more precise.
    - *The whole journey, from concept to retirement:* We shift focus from a single checkpoint at launch to continuous oversight. When governance and support accompany a solution throughout its lifecycle, we catch risks and changes as they emerge rather than cleaning up afterward.
    - *Thresholds and sensors:* Governance must have built-in mechanisms that signal when something changes materially. When technology, regulation, or scope of use cross a defined threshold, the system should automatically trigger a reassessment.
    - *Systematic improvement:* We don't just perform governance, we evaluate whether it actually works. By learning from failures and successes, we adjust requirements and tools so the governance system becomes more practical and less cumbersome with each iteration.

4. **Built-in verifiability and traceability:** It's the facts that count, not the narrative. We build governance into our workflows and systems so that quality can be verified with data, not just described after the fact. Status must be testable: if we claim everything is in order, we must be able to prove it, and the data must be capable of disproving us.
    - *Evidence-based, testable governance:* We make requirements and controls concrete by way of clear criteria and indicators. For each requirement, we define exactly what constitutes compliance and what counts as a deviation.
    - *Built-in and automated evidence generation:* Traces and evidence must arise continuously in the tools we use, not as manual follow-up work.
    - *Traceability with integrity:* We can follow decisions and controls back to their source: who did what, when, why, and in what context. Critical evidence must be technically immutable.


</details>