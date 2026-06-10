# Ambiguity Resolution Brief

Student: Mohd Saad Khan

Assigned packet: D4-A

## 1. Founder Request

The founder wants recruiters to have the ability to manually override AI-generated candidate scores and shortlist candidates themselves before the pilot launch, so recruiters feel they have control over hiring decisions even when they disagree with the AI's assessment. The founder also wants this change implemented quickly due to pilot timelines.

## 2. Known Facts

List facts you can safely rely on.

| Known Fact                                                                                             | Source                                          |
| ------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| The founder wants recruiters to override AI scores and manually shortlist candidates before the pilot. | HireSignal Scenario Package, D4-A Evidence Pack |
| Recruiters want control because AI scores may miss important context.                                  | HireSignal Scenario Package, D4-A Evidence Pack |
| Engineering is concerned that overrides without a reason could create trust and audit problems.        | HireSignal Scenario Package, D4-A Evidence Pack |
| It is unclear who is allowed to override AI scores.                                                    | D4-A Evidence Pack                              |
| It is unclear whether an override reason is mandatory.                                                 | D4-A Evidence Pack                              |
| It is unclear whether overrides should be logged.                                                      | D4-A Evidence Pack                              |
| It is unclear whether the AI score should remain visible after an override.                            | D4-A Evidence Pack                              |
| No major redesign should be done before the pilot.                                                     | HireSignal Scenario Package                     |
| A minimal safe v1 solution is acceptable for the pilot.                                                | HireSignal Scenario Package                     |
| A full override management system is considered too broad and risky for the pilot.                     | HireSignal Scenario Package, D4-A Evidence Pack |

## 3. Open Ambiguities

List the unclear points that could change implementation.

| Ambiguity                                             | Why It Matters                                       | Risk If Ignored                                                   |
| ----------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------- |
| Who is allowed to override AI scores?                 | Determines who can manually shortlist candidates.    | Unauthorized users may make hiring decisions.                     |
| Is an override reason mandatory?                      | Affects accountability, transparency, and fairness.  | Decisions may appear arbitrary and cannot be justified later.     |
| Should overrides be logged?                           | Determines whether there is an audit trail.          | The team may not know who overrode AI decisions or why.           |
| Should the AI score remain visible after an override? | Affects transparency between AI and human decisions. | Recruiters may lose context about the original AI recommendation. |
| Can overrides be applied to any candidate?            | Defines the scope of recruiter control.              | Inconsistent use of overrides may affect fairness and trust.      |
| Is an override reversible?                            | Determines how mistakes are handled.                 | Incorrect overrides may be difficult to correct.                  |

## 4. One Clarification Question

Question Asked:

Should manual override be allowed only when the recruiter provides a mandatory reason that is recorded, or can recruiters override AI scores without providing any justification?

Why this was the highest-leverage question:

This question directly addresses the biggest risk in the requirement: balancing recruiter control with auditability, trust, and candidate fairness. If overrides can happen without a reason, the system may create trust and audit problems. The answer helps determine whether a minimal safe v1 can proceed without building a large permissions system.

Founder Response Received:

Recruiters can manually shortlist candidates, but a reason should be required and visible so we understand why the AI recommendation was overridden.

## 5. Bounded Assumptions

| Assumption                                                                               | Why It Is Reasonable                                                                                                                                                       | Risk If Wrong                                                                                                   |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| All recruiters participating in the pilot are allowed to manually shortlist candidates.  | The founder specifically requested that recruiters be able to override AI scores and manually shortlist candidates, and no separate permission model exists for the pilot. | Unauthorized users may gain override capability, creating trust and governance issues.                          |
| A mandatory reason will be captured and stored whenever an override occurs.              | Engineering raised concerns about overrides without reasons, and candidate fairness requires explanation.                                                                  | Lack of justification may create audit, trust, and fairness concerns.                                           |
| The original AI score will remain visible after an override.                             | Engineering specifically questioned whether AI scores should remain visible, and keeping them visible is the safest minimal approach for transparency.                     | Recruiters may not understand whether a decision came from AI or manual judgment, reducing trust in the system. |
| Overrides are logged in a simple audit record (candidate, recruiter, reason, timestamp). | A minimal log satisfies audit needs without requiring a complex audit dashboard.                                                                                           | The team may be unable to investigate or explain override decisions later.                                      |
| Overrides apply only to individual candidates and not bulk actions.                      | Bulk override functionality is part of the overbuilt AI recommendation that should be avoided for the pilot.                                                               | Additional development effort and higher risk may delay the pilot.                                              |

## 6. Minimal Safe V1

What can safely move forward now?

| V1 Behavior                                                                                    | Why It Is Safe Enough                                                                                  |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Recruiters can manually shortlist a candidate even if the AI score is low.                     | Meets the founder's goal of giving recruiters control while supporting real recruiting workflows.      |
| A mandatory reason is required before an override can be submitted.                            | Provides accountability, supports fairness, and addresses engineering's audit concerns.                |
| The AI score remains visible alongside the manual shortlist decision.                          | Maintains transparency and allows users to distinguish between AI recommendations and human decisions. |
| Each override is logged with recruiter name, reason, and timestamp.                            | Creates a basic audit trail without requiring a complex audit dashboard.                               |
| No approval workflow, role-management system, bulk overrides, or analytics are included in v1. | Keeps scope small, reduces delivery risk, and aligns with the pilot's minimal safe v1 requirement.     |

## 7. What Not To Build Yet

| Not In V1                              | Why Not Now                                                                                                         | Risk Of Building It Now                                                   |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Full role-based permission system      | The pilot only needs a minimal safe override feature, and no full admin permission system is planned before launch. | Increases development time and may delay the pilot.                       |
| Approval workflow for overrides        | There is no evidence that manager approval is required for the pilot.                                               | Adds complexity and slows recruiter workflows.                            |
| Audit dashboard and override analytics | Basic logging is sufficient for v1; a full dashboard is unnecessary.                                                | Creates extra scope without resolving the core ambiguity.                 |
| Bulk override functionality            | Recruiter needs are focused on reviewing individual candidates.                                                     | Higher risk of mistakes and additional engineering effort.                |
| Candidate notifications for overrides  | Not required to solve the immediate recruiter control problem.                                                      | Adds unnecessary workflow and implementation complexity before the pilot. |
| Complex override management module     | The evidence pack specifically identifies this as an AI recommendation trap.                                        | May delay the demo and distract from delivering a safe minimal solution.  |

## 8. Minimal Interface Expectation

Keep this light. No full API spec.

Describe the smallest product/interface expectation needed to support your v1 decision.

Example format:

```text
Action:
Recruiter clicks "Manual Shortlist" on a candidate profile.

Required fields:
- Candidate ID (existing)
- Override reason (mandatory text field)

Visible result:
- Candidate status changes to "Manually Shortlisted"
- Original AI score remains visible
- Override reason is displayed alongside the manual decision

Error/blocked state:
- Recruiter cannot submit the override if the reason field is empty
- Show message: "Override reason is required"

Audit/risk note:
- Log recruiter name, candidate ID, override reason, and timestamp
- Maintain visibility of AI score for transparency and fairness
- No approval workflow, role management, analytics, or audit dashboard in v1
```

## 9. AI / Founder Assumption Challenge

Founder assumption you challenged:

Giving recruiters override capability quickly does not automatically mean overrides should happen without accountability or explanation.

AI recommendation you rejected or modified:

Rejected the recommendation to build a complete override management module with role-based permissions, approval workflow, audit dashboard, override analytics, bulk override support, and notification systems.

Why:

The recommendation is too broad for the pilot and does not address the core ambiguity: how to allow safe manual overrides. The project constraints explicitly state that no major redesign, full admin permission system, or complex audit dashboard should be built before the pilot. A minimal safe v1 with mandatory override reasons, visible AI scores, and basic logging satisfies recruiter needs while reducing delivery risk and maintaining trust, transparency, and fairness.

## 10. Founder-Ready Decision

Choose one:

- Proceed
- Proceed conditionally
- Block pending clarification

Decision: Proceed Conditionally

Founder Update:

```text
We can proceed with a minimal safe v1 for the pilot.

Recruiters can manually shortlist candidates, but an override reason must be required and logged. The AI score should remain visible alongside the manual decision for transparency.

To keep the pilot on track, we will not build role-based permissions, approval workflows, audit dashboards, analytics, or bulk override functionality at this stage.

This provides recruiter control while addressing trust, audit, and fairness concerns with minimal implementation risk.
```
