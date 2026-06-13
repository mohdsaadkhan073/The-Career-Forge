# Final Defense Dossier

Student: Mohd Saad Khan

Date: 13/06/2026

Keep this compact. Use evidence bullets, not essays.

## Day 1 - Debugging Discipline

Strongest debugging evidence:

- Identified frontend/backend port mismatch by verifying network requests and environment configuration.
- Traced review creation failure to incorrect request header merging that removed Content-Type.

What this proves:

## Day 2 - Systems Reasoning

Strongest systems reasoning evidence:

- Identified PostgreSQL commit latency as the origin failure instead of treating notification delays as the root cause.
- Mapped the complete failure propagation chain from database writes to recruiter retries, cache mismatch, analytics gaps, and dashboard lag.

What this proves:

I can distinguish root causes from downstream symptoms and reason across interconnected systems.

## Day 3 - Readiness Verification

Readiness judgment evidence:

- Reproduced all three resume analysis failures before applying fixes.
- Verified the complete recruiter workflow end-to-end before making a Ship decision.

What this proves:

I make release decisions based on verified workflow evidence rather than assumptions.

## Day 4 - Ambiguity Ownership

Ambiguity ownership evidence:

- Identified critical unknowns around override permissions, auditability, visibility, and accountability.
- Asked a single high-leverage clarification question about mandatory override reasons.

What this proves:

I actively reduce ambiguity before implementation and focus on the highest-risk unknown first.

## Day 5 - AI Trust Judgment

AI trust judgment evidence:

- Blocked checkout decisions based on cached inventory despite the AI recommendation sounding reasonable.
- Modified inventory-check recommendations by requiring reservations and transactional ownership.

What this proves:

I evaluate AI suggestions through production risk, failure modes, and system correctness.

## Day 6 - Pressure Tradeoff

Pressure tradeoff evidence:

- Prioritized webhook idempotency and duplicate suppression over inventory reconciliation.
- Chose customer trust and payment integrity over short-term revenue protection.

What this proves:

I can make tradeoffs under pressure and focus on the highest-impact risk first.

## Biggest Mistake This Week

What I got wrong:

I initially focused heavily on finding the correct answer and complete evidence before making decisions, instead of balancing certainty with speed and risk ownership.

What I learned:

Engineering is not only about being correct. It is also about making timely decisions under uncertainty, clearly identifying assumptions, and accepting appropriate tradeoffs. Waiting for perfect information can sometimes create more risk than acting with incomplete information.

What I would do differently now:

I would make earlier decisions once I have enough evidence to understand the likely root cause and risk. I would explicitly document assumptions, accepted risks, and next verification steps instead of waiting for complete certainty before acting.

## Strongest Capability

My strongest capability:

Root cause analysis and risk prioritization.

Evidence:

Across multiple scenarios, I consistently traced failures back to their source and prioritized system correctness over surface-level symptoms.

## Weakest Capability

My weakest capability:

Decision speed under time pressure.

Evidence:

The LaunchRoom simulation showed that delayed decisions can create additional operational risk even when the reasoning is correct.

## Next 30-Day Engineering Growth Focus

Growth focus:

Faster decision-making under uncertainty.

Daily/weekly behavior I will practice:

* Making an initial decision within a defined time limit.
* Explicitly documenting accepted risks before acting.
* Challenging assumptions with evidence.
* Asking "What breaks if this is wrong?" before trusting AI recommendations.
* Practicing incident prioritization and containment exercises weekly.