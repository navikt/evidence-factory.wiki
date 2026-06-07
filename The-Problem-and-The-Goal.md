Non-compliance with documentation requirements rarely has a single cause. It's a convergence of independent failure modes.  Each of those failure modes is enough, on its own, to result in a system running in production with documentation that's missing, wrong, or out of date.  Fixing one failure mode doesn't fix the others.

## Why the documentation isn't there

- **Reach.** Governance requirements that aren't actionable are wishful thinking.  A regulation can be perfectly drafted and still change nothing on the ground, because the people who have to act on it never receive it in a form they can act on.
- **Comprehension.** Even when a requirement does reach the correct parties, people don't comply with rules they don't understand the purpose or value of.
- **Competence.** Producing compliance documentation is its own discipline. The people who built a system aren't necessarily the people qualified to document that system's legal compliance.  Assuming otherwise is how you get confident documentation that's quietly wrong.
- **Incentive.** Documentation is experienced as a hindrance rather than a property of the system.  When reporting is hard and nothing in the organization supports it, it gets treated as extra work and, quite understandably, falls by the wayside.


## Even when documentation exists, it stops being true

Documentation that's complete and accurate at launch doesn't stay that way.  Systems drift: they get retrained, repurposed, updated, pointed at new data sources. If the documentation isn't tied to the changes that actually affect how the system behaves, it goes out of date without anyone noticing...which is to say, it becomes false.

The nastier version of this is after-the-fact documentation. A letter arrives from a regulator, trickles down through the organization, and eventually someone tells a team to produce a report for a system that's been running for months or years. That documentation--reconstructed under pressure to demonstrate compliance that may or may not have existed at the time--isn't just incomplete.  It's structurally untrustworthy.  Nobody reading it later can tell whether the system actually _was_ compliant when it mattered, or whether the report was just written to make it look that way.

## The gap is invisible until it isn't

A system in production with missing documentation looks identical to one with complete documentation...to everyone except the person who eventually tries to audit it.  There's no signal until something breaks, and by then the trail back to the decision that let an un- or incorrectly documented system ship is murky enough that no one in particular can be held accountable.  The cost of the absence lands on no one until the audit--or the harm--arrives.  Closing this gap means making compliance status legible *before* that point, so the question "who is responsible for this" has an answer that doesn't depend on a forensic reconstruction after the fact.

## Enter The AI Act

These failure modes aren't AI Act-specific--they show up in any compliance domain.  What the AI Act changes is the stakes and the clock.

- **Compliance isn't a one-time stamp.** A high-risk system has to run a risk-management process across its whole lifecycle ([Article 9](https://explorer.artificialintelligenceact.eu/en/#article-9)) and stay monitored after it's in use ([Article 72](https://explorer.artificialintelligenceact.eu/en/#article-72)).  Even if a system is compliant at launch, it can be non-compliant six months later without a single line of code changing.
- **A significant change means re-doing the assessment.** When a high-risk system is substantially modified, the formal check that it still meets its requirements has to be done again ([Article 43(4)](https://explorer.artificialintelligenceact.eu/en/#article-43)).  That trigger only fires if someone notices the change, however. 
- **Responsibility crosses organizational lines.** The Act splits obligations between the organization that develops a high-risk system (the provider) and the one that puts it to use (the deployer). The accountability chain can already span two parties before any time has passed at all.  The seam between those two is an inherent weakness, not just a gap that develops over the lifecycle of the system.

## The solution is structural, not aspirational

"Gjør det lett å gjøre rett" (make it easy to do right) is a good instinct, but it still relies on goodwill.  The stronger principle is "gjør det vanskelig å gjøre feil" (make it hard to do wrong).  Build the system so the compliant path is the convenient one, and so documentation is a byproduct of the work a team is already doing, not a separate task they have to remember, understand, and find time for.  This is the hypothesis the Evidence Factory exists to test: that compliance theater can be mitigated by governance as infrastructure, encoded into the delivery pipeline so the evidence is produced where the work happens.