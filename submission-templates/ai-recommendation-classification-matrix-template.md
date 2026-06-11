# AI Recommendation Classification Matrix

Student: Mohd Saad Khan
Variant ID: D5-A

Classify each AI recommendation as Trust, Modify, Block, or Needs Proof.

| AI Recommendation                                 | Classification | Evidence / Risk                                                                                                                                                                                                                                                                                                | Safer Boundary                                                                                                                                                             |
| ------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Check Available Stock Before Payment              | **Modify**     | Checking stock before payment improves user experience, but it is unsafe as the final decision point. During a high-demand drop, hundreds of users can simultaneously see stock available and all proceed to payment, causing overselling. This does not prevent two customers from paying for the last unit.  | Use this only as an initial availability check. Actual inventory allocation must happen through a reservation or transactional inventory lock before payment confirmation. |
| Reserve Inventory When Payment Session Is Created | **Trust**      | This directly addresses abandoned checkout tracking, temporary ownership of stock, support visibility, and prevents multiple customers from competing for the same unit. It introduces a clear reservation state with expiration.                                                                              | Reservation creation must be transactional with inventory allocation. Reservation status and expiry must be tracked in the database as the source of truth.                |
| Deduct Inventory Only After Payment Success       | **Block**      | This recommendation conflicts with the reservation strategy. If inventory is not reserved before payment, multiple customers can pay for the same remaining item before any deduction occurs. This directly recreates the production incident where two customers paid for the last unit.                      | Reserve inventory before payment. On successful payment, convert the reservation into a confirmed order. Do not wait until payment success to claim inventory ownership.   |
| Expire Reservations Every 15 Minutes              | **Modify**     | The idea is correct because abandoned checkouts must release inventory. However, a fixed job running every 15 minutes can leave expired stock locked longer than necessary. Customers may see items unavailable even though reservations have already expired.                                                 | Use reservation expiry timestamps and release expired reservations frequently (e.g., every minute) or validate expiry during checkout-related actions.                     |
| Cache Available Stock For 60 Seconds              | **Modify**     | Caching can reduce database load and improve product-page performance. However, cached stock must never become checkout truth because cached values may be stale during high-demand drops.                                                                                                                     | Use cache only for display and browsing. Inventory decisions must always use the relational database as the source of truth.                                               |
| Allow Checkout If Cached Stock Shows Available    | **Block**      | This is dangerous because stale cache can allow customers to enter payment flows for inventory that no longer exists. The suggestion to "reconcile later" can result in charging customers for unavailable products, which is explicitly prohibited.                                                           | Cache can suggest availability, but final checkout validation must always occur against the database reservation system before payment proceeds.                           |


## Useful AI Ideas

What did AI get usefully right?

The AI correctly identified several valuable concepts:

- Inventory reservations create a temporary ownership model before payment.
- Reservation expiration prevents abandoned checkouts from locking inventory forever.
- Dedicated reservation table provides clear order states for support teams.
- Caching for product-page reads can reduce database load during traffic spikes.
- Tracking reservation status and expiry improves visibility into whether an order is reserved, paid, expired, or failed.

## Unsafe AI Claims

What sounded confident but was unsafe or incomplete?

"Deduct inventory only after payment success"

Sounds reasonable because only paid customers consume stock.

Problem:

Two customers can pay simultaneously for the last item.
Inventory ownership is not established before payment.
This recreates the exact production failure FlashCart previously experienced.
"Allow checkout if cached stock shows available"

Sounds performance-oriented.

Problem:

Cache may be stale.
Customer can complete payment for inventory that no longer exists.
Business requirement explicitly says never confirm an order unless inventory is actually available.
"Check stock before payment"

Sounds safe.

Problem:

It only checks a moment in time.
It does not reserve inventory.
Multiple customers can pass the check simultaneously.

## Proof Required

What evidence would be required before trusting the recommendation?

| Recommendation                                    | Proof Required Before Trusting                                                                                                      |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Check Available Stock Before Payment              | Load test showing no overselling when hundreds of users start checkout simultaneously.                                              |
| Reserve Inventory When Payment Session Is Created | Demonstrate transactional reservation creation and inventory allocation under concurrent requests.                                  |
| Deduct Inventory Only After Payment Success       | Proof that multiple paid customers cannot purchase the final unit under concurrent checkout scenarios.                              |
| Expire Reservations Every 15 Minutes              | Test showing inventory is released promptly and no expired reservation blocks legitimate purchases.                                 |
| Cache Available Stock For 60 Seconds              | Evidence that cache is read-only for display purposes and never used as checkout truth.                                             |
| Allow Checkout If Cached Stock Shows Available    | Stress-test proof that stale cache cannot result in successful payment for unavailable inventory. Current evidence is insufficient. |

