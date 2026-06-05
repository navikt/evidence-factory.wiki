Goals say something about _what_ a project intends to accomplish; design principles[*](#aims) guide our choices about _how_ to achieve those goals.  In order to stay grounded in reality, every principle specifies what this project would look like if the choice had been made differently.  Additionally, at the bottom of the page you can see the PoC [implementation status](#status) for every principle.

## 1. Falsifiability

*What it means:* For each requirement, we define what counts as fulfilled and what counts as a deviation. The evidence either confirms or contradicts the claim.

*How we could have chosen differently:* The alternative is compliance as narrative, where the system's ostensible fulfillment of the requirements is described in prose that can't be contradicted. 


## 2. Transparency and independent verifiability
*What it means:* The code that shows the organization's interpretation of the legal requirements, the evidence manifest, and the checks that gate the build are all public.  The manifest is content-addressed and signed, so its existence and integrity can be independently verified.  Anyone reviewing the evidence can check it themselves (recompute the hashes, verify the signature) without trusting the organization's word or pipeline.

*How we could have chosen differently:* The alternative is a database or report the producer can author at will, which is all well and good as long as you trust the producer.  In high-risk public-sector use, however, the auditor is adversarial by design: a supervisory authority (Nkom), an appeals body (Nav klageinstans), a journalist exercising right of access.  Evidence that depends on trusting the producer fails exactly when trust is insufficient. 

## 3. Fail-closed

*What it means:* When required evidence is missing, the build stops.  _Blocked-until-shown-compliant_ is the default, not _allowed-until-shown-otherwise_.  This mirrors the [AI Act's own requirement](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng) that a high-risk system registers its conformity assessment documentation before it is put into service.

*How we could have chosen differently:* The alternative is "fail-open", where we by default allow deployment with failing checks.  That usually ends up as "ship first, document later".  In other words, systems in production whose evidence is hypothetical or simply false.


## 4. Substrate-agnostic governance 

*What it means:*  Governance is based on what the law actually cares about: outcomes and claims.  We encode what the system must demonstrate, not how it's built. This means that a rules engine, a gradient-boosted model, and a foundation-model integration face identical evidence requirements so long as they serve the same purpose. The factory translates between pipeline outputs and legal obligations.

*How we could have chosen differently:* We could couple the checks to model internals, but then governance requirements must be reinterpreted every time the technology changes.  Alternatively we could use bespoke checklists per architecture type.  Both approaches result in multiple interpretations of the same requirements, which will lead to inconsistencies at scale.  


## 5. Centrally defined requirements, locally generated evidence

*What it means:* A central governance team turns legal requirements into machine-checkable criteria; the systems that integrate the Evidence Factory emit the required evidence as a byproduct of their normal build and deployment, in the formats those pipelines already produce.  

*How we could have chosen differently:*  Rather than defining centrally what it means to be compliant, we could leave the legal interpretation up to the teams building the systems.  That would lead to multiple interpretations and a massive duplication of effort.


## 6. Easy to do right; hard to make mistakes

*What it means:* No motivation or memory required.  The factory is built so the compliant path is the easy one.  Documentation is an output of the work a team already does, not a separate, manual process. Error messages say what to fix, policies are readable for their target audience.  No deployment without passing the checks.  

*How we could have chosen differently:* We could leave compliance dependent on expertise, vigilance, patience, motivation, or threat of punishment, but then it's likely to get bypassed or completed in a perfunctory manner.


## 7. Continuous evidence over the lifecycle

*What it means:* Governance is integrated with the system from the first commit to decommissioning.  Version-controlled policies define what counts as a meaningful change. Each such change produces a new evidence package; previously-generated evidence is never overwritten. And a rollback is not an exit from the evidence trail; it's a new entry. Each evidence artifact records both the system version evaluated and the governance policy version that defined the criteria. The machine-checkable rules that encode governance requirements are versioned and amendable; corrections are treated and tracked as changes.

*How we could have chosen differently:* The alternative is periodic or ad-hoc analysis.  But systems drift, get repurposed, get updated, get deprecated.  If the compliance documentation isn't tied to the actual changes that affect outcomes, it's likely to be out of date (which is to say, false).  If the governance criteria aren't version-controlled as well, we can't tell which criteria the system was evaluated up against. And we certainly don't want to keep those static: governance criteria that can't be updated can't be improved.


---
<a name="status" />

## Implementation status  

The current PoC implementation level for each principle uses the four-layer framework from the project's research framing:
- **L1 presence:** the evidence exists
- **L2 structure:** the evidence is well-formed
- **L3 coherence:** the claims are internally consistent and makes sense
- **L4 grounded validity:** the evidence stays true of the running system as the system, data, and context change

1. **Falsifiability:** Gates encode pass/fail criteria against the evidence manifest, so a missing or malformed artifact fails the build. This is  falsifiability at **L1–L2**.
2. **Transparent rules and independent verifiability:** Each run emits a content-addressed manifest bound to a commit and a CI run; on `main` the bundle is signed for tamper-evidence. This establishes existence and integrity at **L1–L2**. 
3. **Fail-closed:** Presence gates fail the pipeline on any missing required artifact, with an actionable message naming the file, the nature of the error, and how to fix the issue.  The PoC is currently strict at **L1**. Override paths exist to ease DevEx, but a waiver is itself evidence: auditable, exceptional, recorded, and not a quiet way of bypassing the gate. 
4. **Substrate-agnostic governance:**  The PoC is uses a synthetic binary classifier as a stand-in target system.  The factory's checks are based on the governance requirements and do not reference any aspects of the system's internals.  This is substrate-agnostic governance at **L1–L2**.    
5. **Centrally defined requirements, locally generated evidence:** Compliance logic lives in policy-as-code. This code is currently only in this repo, but the system design allows for central definition.  Evidence of the system's compliance is produced automatically in the normal development process.  The current implementation is working at **L1–L2** for a small subset of requirements.
6. **Easy to do right; hard to do wrong:**  Gate failures are actionable (e.g. `missing required file: governance/human-oversight.json`) Policies are public and human-readable, **L1–L2**. The wider claim is still partly aspirational: the factory is navigable by engineers, less so by the auditor reading the bundle cold. 
7. **Continuous evidence over the lifecycle:**  New evidence is produced per run.  Local runs save evidence to the `evidence` folder.  Runs on push to main currently store evidence attached to the [workflow run](https://github.com/navikt/evidence-factory/actions?query=workflow%3Aevidence-factory+branch%3Amain); those artifacts are only retained for 90 days, so we'll need to figure out a new solution for that ([Issue #11](https://github.com/navikt/evidence-factory/issues/11)). Policy version is not yet embedded in evidence artifacts (see [Issue #31](https://github.com/navikt/evidence-factory/issues/31)).  We also need to figure out how to handle changes requiring updated evidence that don't involve changes to the source code!

Check out the wiki page on [Research questions](Research-questions/) to see more about where we want to go.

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
    - *Governance force where it's needed:* Stricter requirements for assessment, documentation, decision authority, and control apply when the potential for serious harm is high or when uncertainty is substantial.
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