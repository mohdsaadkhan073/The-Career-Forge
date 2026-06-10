# Stakeholder Decision Update

Student: Mohd Saad Khan
Variant ID: D4-A

## Decision

- [ ] Proceed
- [x] Proceed conditionally
- [ ] Block pending clarification

## Message To Founder / Stakeholder

```text
We can proceed with a minimal safe v1 for the pilot.

Recruiters will be able to manually shortlist candidates even when AI scores are low. To maintain transparency and accountability, an override reason will be required, the AI score will remain visible, and each override will be logged.

We will not build role-based permissions, approval workflows, audit dashboards, analytics, or bulk override functionality for the pilot. This keeps scope small while addressing recruiter control, fairness, and audit concerns.
```

## Key Ambiguity

What is the most dangerous unclear point?

The most dangerous unclear point is whether recruiters can override AI scores without providing a reason.

## Clarification Question

What one question would reduce the most execution risk?

Should manual override require a mandatory reason that is recorded and visible, or can recruiters override AI scores without providing justification?

## Safe Assumptions

| Assumption                                                 | Why It Is Safe Enough                                  | What Could Break It                                           |
| ---------------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| Recruiters in the pilot can manually shortlist candidates. | Matches the founder's request and recruiter needs.     | Different recruiter permission levels are introduced later.   |
| Override reasons are mandatory and logged.                 | Supports accountability, fairness, and auditability.   | Founder later decides reasons are optional.                   |
| AI scores remain visible after overrides.                  | Preserves transparency between AI and human decisions. | Product requirements later require hiding AI recommendations. |

## Scope Boundary

What will you not build yet?

Role-based permission system
Approval workflows
Audit dashboards
Override analytics
Bulk overrides
Notification systems

Why?

These features add significant complexity, increase delivery risk, and are not required for a safe pilot. A minimal solution with mandatory reasons, visible AI scores, and basic logging addresses the core problem without delaying launch.