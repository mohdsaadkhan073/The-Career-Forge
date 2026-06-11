# Safer Engineering Action Plan

Student: Mohd Saad Khan
Variant ID: D5-A

## Recommended V1 Action

What should the engineering team do now?

The engineering team should implement a database-backed inventory reservation system as the source of truth for inventory ownership. Reservations should be created before payment, expired reservations should automatically release stock, and payment webhooks must be processed idempotently. Cache may be used for performance, but never for checkout decisions. This approach prevents overselling, handles abandoned checkouts, and fits the one-week v1 timeline without requiring a platform rewrite.

## Modify / Block List

| AI Suggestion                                  | Action          | Why                                                                                                                   |
| ---------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------- |
| Check Available Stock Before Payment           | **Modify**      | Useful for user experience, but does not prevent concurrent overselling. Must be combined with inventory reservation. |
| Deduct Inventory Only After Payment Success    | **Block**       | Multiple customers can pay for the same final unit before inventory is deducted.                                      |
| Expire Reservations Every 15 Minutes           | **Modify**      | Good idea, but expiration checks should run more frequently to avoid inventory being locked unnecessarily.            |
| Cache Available Stock For 60 Seconds           | **Modify**      | Useful for performance, but cache must never become the source of truth for inventory.                                |
| Allow Checkout If Cached Stock Shows Available | **Block**       | Stale cache can allow payment for unavailable inventory, causing overselling and refunds.                             |
| Reservation System Under High Concurrency      | **Needs Proof** | Requires load testing to prove inventory cannot be oversold during heavy traffic.                                     |

## Production Failure Prevented

What exact production failure are you preventing?

1. Two customers paying for the last available unit.
2. Inventory going negative during high-demand drops.
3. Duplicate payment webhooks creating multiple orders.
4. Inventory being reduced more than once for the same payment.
5. Abandoned checkouts permanently locking inventory.
6. Support being unable to determine whether an order is reserved, paid, expired, or failed.

## Verification Required

| Check                                   | Evidence Needed                                                                                                                                   |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reservation system prevents overselling | Concurrent load test with hundreds of simultaneous checkout attempts showing inventory never goes negative and only available units are reserved. |
| Webhook idempotency works correctly     | Tests with duplicate, delayed, and out-of-order payment webhooks proving inventory is reduced only once and only one order is created.            |

## Founder-Ready Recommendation

The AI plan contains useful ideas, particularly inventory reservations and reservation expiration, but several recommendations are unsafe as written. We should adopt a modified version that uses the relational database as the source of truth and creates reservations before payment. Payment webhooks must be processed idempotently to prevent duplicate orders and inventory updates. Cache may improve performance but must never determine checkout eligibility. This approach prevents overselling, handles abandoned checkouts, provides clear support visibility, and can be delivered within the one-week v1 timeline. It achieves the business goals without requiring a complex platform rewrite.