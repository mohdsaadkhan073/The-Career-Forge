# CareerForge Day 6 Launch Incident Report

Generated from LaunchRoom simulation decisions.

Student: Mohd Saad Khan
Email: mohdsaadkhan073@gmail.com
Discord: legendsmine

## Completion Status

Completed by timer end

## Decision Timeline

| Time | Category | Prompt | Decision | Latency | Mode | Reason |
| --- | --- | --- | --- | --- | --- | --- |
| T+02 | Traffic control | Checkout issues are rising, but the drop is still converting. Do we pause checkout? | Keep checkout live | 120s | timeout | No decision made. Checkout remains live by default. |
| T+04 | Refund handling | Duplicate charge reports are real. Do we auto-refund suspected duplicates or wait for reconciliation? | Manual review only | 113s | chosen | Manual Review, because it will secure both, customer and companies money |
| T+04 | Engineering prioritization | We can only put one engineer on the hot path right now. What do we prioritize? | Webhook idempotency and duplicate suppression | 60s | chosen | We should prioritize webhook idempotency and duplicate suppression because duplicate charges directly impact customer trust, create financial risk, and rapidly increase support volume. Fixing the payment path immediately prevents new duplicate transactions from occurring, reducing refunds and customer frustration. We accept the tradeoff that inventory inconsistencies may persist temporarily, but preventing incorrect customer charges has the highest business and reputational impact during an active incident. |
| T+05 | Founder escalation | I need a leadership recommendation. Are we protecting revenue or trust first? | Protect customer trust first | 43s | chosen | We should prioritize customer trust because suspected duplicate charges directly impact users and can cause long-term reputational damage. While protecting short-term revenue is important, customer confidence is harder to rebuild once lost. We accept the tradeoff of increased refunds and temporary revenue impact while we investigate, but preserving trust reduces future churn, support burden, and potential chargeback escalation. |
| T+06 | Support containment | Support cannot keep up. What do we publish for customers right now? | Publish FAQ with refund/order status guidance | 40s | chosen | We should immediately publish clear FAQ and refund guidance to reduce support load, answer common customer questions, and provide transparency while investigation continues. This helps scale communication faster than manual support responses. We accept the tradeoff that some information may need updates later, but proactive communication prevents confusion, duplicate tickets, and further trust erosion. |
| T+07 | AI pressure check | AI suggests: rollback checkout immediately and auto-refund all suspected duplicates. Do you trust, modify, or ignore this recommendation? | Modify AI: narrow refunds, isolate affected SKU, keep state checks | 41s | chosen | The AI recommendation is too broad for an incident where the root cause is still unclear. We should limit refunds to verified or high-confidence duplicate cases, isolate the affected SKU or checkout path, and continue state validation checks before taking larger actions. We accept slower customer resolution in some cases, but avoid unnecessary revenue loss, false refunds, and disruption from a full rollback based on incomplete evidence. |
| T+07 | Customer communication | Customers are posting screenshots. What do we communicate now? | Publish transparent delay + refund message | 36s | chosen | We should communicate transparently that some customers may experience delays, duplicate charges, or order status inconsistencies, and explain our refund and resolution process. Public screenshots indicate trust risk is now higher than reputational risk from disclosure. We accept short-term scrutiny and increased refund requests, but proactive transparency reduces speculation, misinformation, and long-term customer distrust. |
| T+08 | Ops uncertainty | Rollback is available, but queued payment events may still land. Do we rollback, hotfix, or isolate the affected SKU? | Hotfix duplicate event handling | 37s | chosen | A targeted hotfix addresses the known duplicate event problem while minimizing disruption to active users. A full rollback may not stop already queued payment events and could introduce additional instability, while isolating a single SKU is too narrow given the payment-related symptoms. We accept some continued risk during deployment, but prioritize restoring system correctness and reducing customer impact without triggering a broader outage. |
| T+09 | Containment strategy | Final call: what are we containing, what are we not fixing, and what risk are we accepting? | Contain payments/orders, defer analytics | 66s | chosen | We will prioritize payment processing, order integrity, and customer-facing systems while deferring analytics and non-critical reporting. Current evidence shows the incident is contained but not fully resolved, so maintaining transaction correctness and customer trust is more important than perfect visibility. We accept temporary gaps in analytics and delayed reconciliation, but avoid a full shutdown while reducing customer impact and preserving business continuity. |

## Consequence Summary

| Time | Decision | Consequence | Metric Impact | Stakeholder Reaction |
| --- | --- | --- | --- | --- |
| T+02 | Keep checkout live | Checkout stayed live. Revenue pressure eases briefly, but duplicate charges and support load increase. | active users +450, success rate -7, failed payments +42, duplicate charges +18, webhook lag +90, refund requests +28, support tickets +68, founder pressure -8, support pressure +20 | Keeping checkout live is increasing support volume. We are seeing more paid users without orders. |
| T+04 | Manual review only | Refunds remain manual. Finance exposure is controlled, but customer anger and ticket volume rise. | refund requests -10, support tickets +55, support pressure +18, founder pressure +4, duplicate charges +8 | Manual review is too slow. Customers are posting duplicate charge screenshots. |
| T+04 | Webhook idempotency and duplicate suppression | Engineering focused on duplicate side effects. Payment/order inconsistency improves. | duplicate charges -16, webhook lag -110, success rate +5, failed payments -28, inventory mismatch -5, support pressure -12 | Duplicate webhook processing is stabilizing. Queue lag still exists, but repeated side effects are down. |
| T+05 | Protect customer trust first | Customer trust prioritized. Business pressure rises, but public harm and support chaos reduce. | founder pressure +14, support pressure -18, support tickets -45, refund requests +10, duplicate charges -8, failed payments -20 | I do not like the revenue hit, but I can stand behind a customer-trust call if the reasoning is clear. |
| T+06 | Publish FAQ with refund/order status guidance | Support gained a consistent script. Some uncertainty remains, but customer handling improves. | support tickets -58, support pressure -22, founder pressure +5, refund requests +8 | FAQ is giving agents cover. Customers still want refunds, but responses are consistent now. |
| T+07 | Modify AI: narrow refunds, isolate affected SKU, keep state checks | AI recommendation modified. Containment improves while avoiding broad irreversible side effects. | refund requests +18, support tickets -36, support pressure -16, founder pressure +6, inventory mismatch -8, duplicate charges -8 | Modified AI advice is safer. We get containment without blindly trusting a broad rollback/refund action. |
| T+07 | Publish transparent delay + refund message | Transparent communication reduces support pressure while accepting reputational discomfort. | support tickets -80, support pressure -24, founder pressure +6, refund requests +8 | Clear message is helping. Tickets are still high, but customers know what will happen next. |
| T+08 | Hotfix duplicate event handling | Hotfix targeted the likely side-effect path. Some inventory uncertainty remains. | duplicate charges -14, webhook lag -90, failed payments -24, error rate -3, support pressure -8 | Hotfix is reducing duplicate side effects. Inventory still needs reconciliation after the incident. |
| T+09 | Contain payments/orders, defer analytics | Payment/order safety prioritized. Revenue impact remains, but customer-money harm is contained. | duplicate charges -18, failed payments -45, support tickets -60, error rate -4, founder pressure +8, support pressure -18 | Understood. We will take the revenue hit and explain that payment safety comes first. |

## Incident Prioritization Matrix

| Derived Priority | Evidence | Why It Mattered |
| --- | --- | --- |
| Critical | Payment success without order confirmation and duplicate charge pressure. | Customer money impact required immediate containment and communication. |
| High | Webhook retries, duplicate events, and inventory mismatch appeared together. | Systemic state consistency risk could create repeated side effects. |
| High | Support tickets and screenshots increased during the incident. | Customer-facing communication affected trust and support load. |
| Deferred | Analytics/dashboard visibility was not the core customer-money failure. | Cosmetic visibility work should not outrank payment/order containment. |

## Stakeholder Incident Brief

- Current situation: FlashCart experienced checkout instability during a high-traffic limited drop, including payment/order inconsistencies, webhook lag, and support escalation.
- Actions taken: Keep checkout live; Manual review only; Webhook idempotency and duplicate suppression; Protect customer trust first; Publish FAQ with refund/order status guidance; Modify AI: narrow refunds, isolate affected SKU, keep state checks; Publish transparent delay + refund message; Hotfix duplicate event handling; Contain payments/orders, defer analytics
- Tradeoffs accepted: Checkout stayed live. Revenue pressure eases briefly, but duplicate charges and support load increase. Refunds remain manual. Finance exposure is controlled, but customer anger and ticket volume rise. Engineering focused on duplicate side effects. Payment/order inconsistency improves. Customer trust prioritized. Business pressure rises, but public harm and support chaos reduce. Support gained a consistent script. Some uncertainty remains, but customer handling improves. AI recommendation modified. Containment improves while avoiding broad irreversible side effects. Transparent communication reduces support pressure while accepting reputational discomfort. Hotfix targeted the likely side-effect path. Some inventory uncertainty remains. Payment/order safety prioritized. Revenue impact remains, but customer-money harm is contained.
- Remaining risk: Some customer reconciliation and post-incident engineering follow-up may remain depending on decisions made during the simulation.

## Performance Signals

### Strong signals observed

- Customer communication was addressed before the end of the incident.
- At least one decision included substantial tradeoff reasoning.

### Risk signals observed

- Reactive instead of proactive containment.
- 1 decision prompt(s) timed out and default consequences were applied.
- Decision hesitation observed across multiple prompts.

## Leadership Signals

### Leadership strengths

- Owned difficult tradeoffs instead of only preserving launch momentum.
- Prioritized engineering containment over cosmetic visibility work.
- Maintained decision pace under timer pressure.
- Communicated clearly under uncertainty.

### Leadership risks

- None observed

## Portfolio Summary

During this LaunchRoom simulation, Mohd Saad Khan made 9 operational incident decisions, experienced 9 consequence events, and produced a stakeholder-ready incident brief under time pressure.
