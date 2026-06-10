# Safe Execution Decision

Student: Mohd Saad Khan
Variant ID: D4-A

## Minimal Safe V1

What is the smallest safe version of the work?

The smallest safe version is to allow recruiters to manually shortlist candidates even when the AI score is low, while requiring a mandatory reason for the override. The AI score should remain visible, and each override should be logged with the recruiter, reason, and timestamp. No role-based permissions, approval workflows, audit dashboards, analytics, or bulk override functionality should be included in v1. This provides recruiter control while maintaining transparency, fairness, and basic auditability.

## Risks Prevented

| Risk            | How Your Decision Reduces It                                                                                     |
| --------------- | ---------------------------------------------------------------------------------------------------------------- |
| Permission risk | Limits v1 to a simple recruiter override flow and avoids introducing a rushed, poorly defined permission system. |
| Fairness risk   | Requires a mandatory reason for every override and keeps the AI score visible for transparency.                  |
| Audit risk      | Logs each override with recruiter, reason, and timestamp, creating a basic audit trail.                          |
| Overbuild risk  | Excludes role-based permissions, approval workflows, audit dashboards, analytics, and bulk overrides from v1.    |

## Rejected Scope

What did you reject or defer?

I rejected/deferred the full override management module, including role-based permissions, approval workflows, audit dashboards, override analytics, bulk overrides, and notification systems.

Why?

These features are too broad for the pilot, increase development time and complexity, and do not solve the core ambiguity. A minimal safe v1 with mandatory reasons, visible AI scores, and basic logging meets the pilot requirements while reducing delivery risk and maintaining transparency and accountability.

## Final Judgment

Defend your decision in 5-7 lines.

The decision is to Proceed Conditionally with a minimal safe v1. Recruiters need the ability to manually shortlist candidates, but overrides should require a mandatory reason to maintain accountability. The AI score should remain visible so decisions are transparent and fair. Basic logging provides an audit trail without adding unnecessary complexity. Large features such as role-based permissions, approval workflows, and analytics are deferred because they are not required for the pilot. This approach balances recruiter control, fairness, auditability, and delivery speed.