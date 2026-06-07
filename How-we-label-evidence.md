"Evidenced" is not black and white. A requirement backed by a file that merely exists and a requirement backed by a claim a jurist has confirmed corresponds to the law can both be called "evidenced".  Treating those two things as equivalent, however, is the compliance theater this project exists to prevent.  So every evidence claim carries two coordinates: how deep the evidence goes, and whether what's being checked is the _right thing_ to check.

## Depth: L1–L4

How far a check reaches before it stops being mechanical.

- **L1 presence.** The evidence exists.
- **L2 structure.** The evidence is well-formed.
- **L3 coherence.** The claims are mutually consistent across artifacts.
- **L4 grounded validity.** The evidence stays true of the running system as the system, data, and context change. 

### Verification
L1–L3 are decidable over the artifact set: everything a check compares lives in the bundle. These answer "are we doing things right?" and "how thoroughly?"

### Grounding 
The moment a check has to ask whether an artifact matches *the running system* rather than *another artifact*, it has crossed into L4 and is no longer decidable over the bundle.  L4 can only be settled by examining extralinguistic reality: the running system, its data, its drift.  The question here is "does this statement represent what's actually happening?"  L4 is where the Evidence Factory hands off to runtime monitoring and human review.

## Validation

Depth isn't the whole story, because a check can be perfectly deep and still be the wrong check.  *Validation** asks whether the check corresponds to the legal obligation at all: "are we checking the right thing?"  It's the second axis in this model.

For example, `human-oversight.json` can exist (L1), match its schema (L2), and cite the same model version as every other artifact (L3), but none of that establishes that _meaningful human oversight under [Article 14](https://explorer.artificialintelligenceact.eu/en/#article-14) has actually been achieved_. That correspondence is settled by a jurist, not a hash.  It's inherently contestable, interpretive, and not machine-decidable.

So the two axes are independent. A claim has a depth coordinate (L1–L4) and a validation status (a jurist has or hasn't confirmed the check fits the obligation).  A claim can be L3-and-unvalidated, or L1-and-validated. Conflating these two axes, e.g. reading a green L3 gate as if it answered the validation question, is exactly the error this vocabulary exists to stop.

## Where the Evidence Factory sits

The factory is strong on verification, deliberately modest about validation, and necessarily bounded on grounded validity. These are structural limitations. They can't be engineered away.  Verification is what policy-as-code can decide. Validation is handed to human legal judgment by design. Grounding is bounded because no artifact can answer whether it stays true of a world that keeps moving. Each [design principle](Design-principles/) section about "what it doesn't establish" names which of the three it reaches for, and where it stops.