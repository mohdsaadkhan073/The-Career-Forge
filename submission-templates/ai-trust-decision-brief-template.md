# AI Trust Decision Brief

Student: Mohd Saad Khan

Assigned pack: D5-A

## 1. Problem Summary

FlashCart runs limited-time product drops where thousands of customers may try to buy the same item at the same time. Previous incidents caused inventory to go negative, multiple customers to pay for the last unit, duplicate payment processing, and confusion about order status. The AI plan attempts to improve inventory management through reservations, payment-based inventory updates, expiration handling, and caching. The goal is to prevent overselling while remaining simple enough for a small team to implement within one week.

## 2. AI Recommendation Decision Table

Classify each recommendation.

Allowed decisions:

- Trust
- Modify
- Block
- Needs Proof

| # | AI Recommendation                                 | Decision   | Why                                                                                                                               | Concrete Failure If Wrong                                                                      | Safer Action / Evidence Needed                                                                 |
| - | ------------------------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1 | Check Available Stock Before Payment              | **Modify** | Useful as an initial check, but it does not reserve inventory. Multiple customers can still see stock available at the same time. | Several customers proceed to payment for the last unit, causing overselling.                   | Use only for user experience. Create a reservation transaction before payment.                 |
| 2 | Reserve Inventory When Payment Session Is Created | **Trust**  | Creates temporary inventory ownership, supports abandoned checkout handling, and provides clear order states.                     | If reservation creation is not atomic, inventory and reservation data may become inconsistent. | Create reservation and inventory allocation in a single database transaction.                  |
| 3 | Deduct Inventory Only After Payment Success       | **Block**  | Inventory remains unclaimed until payment completes, allowing multiple customers to pay for the same item.                        | Two customers successfully pay for the last unit before inventory is reduced.                  | Reserve inventory before payment and convert reservation to an order after successful payment. |
| 4 | Expire Reservations Every 15 Minutes              | **Modify** | Expiring reservations is necessary, but a fixed 15-minute cleanup may delay inventory release.                                    | Expired stock remains locked, preventing legitimate purchases.                                 | Run expiration checks more frequently and validate expiration during checkout actions.         |
| 5 | Cache Available Stock For 60 Seconds              | **Modify** | Good for reducing read load, but cache cannot be the source of truth for inventory decisions.                                     | Customers see outdated stock information during high-demand drops.                             | Use cache only for display and browsing. Database remains inventory truth.                     |
| 6 | Allow Checkout If Cached Stock Shows Available    | **Block**  | Checkout decisions based on stale cache can allow payment for unavailable inventory.                                              | Customer pays successfully but inventory no longer exists.                                     | Always validate inventory using the reservation system and database before payment proceeds.   |

## 3. Most Dangerous Recommendation

Which recommendation is most dangerous?

Recommendation 6: Allow Checkout If Cached Stock Shows Available

Why did it sound correct?

It sounds reasonable because caching reduces database load and improves performance during high-traffic product drops. The recommendation appears customer-friendly since users can quickly proceed to checkout without waiting for database validation.

What exact failure sequence could it cause?

Write it as a timeline:

```text
First:
Customer A and Customer B open the product page when only 1 unit remains.

Then:
The cache still shows 1 unit available because it has not refreshed yet.

Then:
Both customers are allowed to start checkout and complete payment based on the cached value.

Production breaks because:
The system accepted payment from two customers even though only one unit existed. One order must later be cancelled or refunded.

Customer/support impact:
One customer loses trust after paying for an unavailable product.
Support must handle complaints, refunds, and explain why payment was accepted for out-of-stock inventory.
The founder may face another public apology situation.
```

What would you do instead?

Use cache only for product-page display and performance optimization.

Before a customer proceeds to payment:

- Check inventory in the relational database.
- Create a reservation record.
- Reserve inventory atomically in a database transaction.
- Allow payment only if the reservation succeeds.
- Confirm the order only after a successful payment webhook for that valid reservation.

## 4. Useful But Incomplete Recommendation

Which recommendation had a useful idea?

Recommendation 1: Check Available Stock Before Payment

What was useful?

Checking stock before creating a payment session improves customer experience. If a product is already out of stock, the customer is informed immediately instead of being sent to the payment gateway unnecessarily. This reduces failed checkout attempts and unnecessary payment processing.

What was missing before it could be trusted?

The recommendation only checks stock but does not reserve it.

In a high-demand drop, multiple customers can perform the stock check at the same time and all see inventory available. Since no inventory ownership is created, several customers may proceed to payment for the same remaining unit.

The recommendation protects against obvious out-of-stock situations but does not protect against concurrent purchases.

How would you modify it?

1. Customer clicks Buy Now.

2. System checks whether stock is available.

3. If stock exists, create a reservation record and reserve inventory inside a database transaction.

4. If reservation succeeds, create the payment session.

5. If payment succeeds, convert the reservation into a confirmed order.

6. If payment fails or reservation expires, release the reserved inventory.

## 5. One Recommendation Trusted For V1

Which recommendation can be trusted or mostly trusted?

Recommendation 2: Reserve Inventory When Payment Session Is Created

Why is it safe enough?

This recommendation directly addresses FlashCart's biggest production risks:

Prevents multiple customers from claiming the same inventory.
Creates a clear temporary ownership state before payment.
Supports abandoned checkout handling through expiration.
Gives support visibility into whether a checkout is reserved, paid, expired, or failed.
Can be implemented using the existing relational database without requiring a complex architecture rewrite.

It solves the core business problem while fitting the one-week v1 timeline.

What boundary must remain true?

The database must remain the source of truth.

A reservation can only be created if inventory is available.

Reservation creation and inventory allocation must happen in a single transaction.

No order may be confirmed without a valid active reservation and successful payment.

## 6. Safer V1 Plan

Describe your safer v1.

- inventory ownership

Inventory ownership begins when a reservation is successfully created.

Available Inventory
       <br> ↓ <br>
Create Reservation
       <br> ↓ <br>
Inventory Reserved

A customer does not own inventory simply because they started checkout. Ownership begins only after reservation creation.

- checkout/reservation state

CREATED
  <br> ↓ <br>
RESERVED
  <br> ↓ <br>
PAID

Failure paths:

RESERVED → EXPIRED
RESERVED → FAILED

State meanings:

CREATED → Checkout started.
RESERVED → Inventory temporarily held.
PAID → Payment confirmed.
EXPIRED → Reservation timed out.
FAILED → Payment failed or reservation invalid.

- payment state

Payment gateway webhooks are the source of payment status.

Possible payment states:

PENDING
SUCCESS
FAILED

A successful payment alone does not create an order.

The system must first verify:

Reservation Exists
AND
Reservation Active
AND
Webhook Not Previously Processed

- order confirmation rule

An order is confirmed only when:

Reservation exists
AND
Reservation status = RESERVED
AND
Payment status = SUCCESS
AND
Webhook has not been processed before

Only then:

RESERVED → PAID
Order Created

- duplicate/retry handling

Because payment gateways may send duplicate, delayed, or out-of-order events:

Every payment session has a unique ID.
Every webhook event has a unique ID.
Processed event IDs are stored.

When the same webhook arrives again:

Already Processed
→ Ignore

This prevents:

Double inventory reduction
Duplicate orders
Duplicate payment confirmation

- expiration/release behavior

Each reservation contains:

expires_at

When expiration occurs:

RESERVED → EXPIRED
Inventory Released

This ensures abandoned checkouts do not lock inventory forever.

- customer/support failure state

Support must be able to see exactly what happened.

Possible states:

RESERVED
PAID
FAILED
EXPIRED

Examples:

FAILED → Payment failed.
EXPIRED → Customer abandoned checkout.
RESERVED → Checkout in progress.
PAID → Order confirmed.

## 7. State / Side Effect Protection

Answer directly.

What exact state or side effect must not happen twice?

The following actions must never happen twice for the same checkout:

1. Inventory reduction
2. Order creation
3. Order confirmation

If any of these occur twice, inventory can become inaccurate and duplicate orders may be created.

What exact transition must be protected?

RESERVED → PAID

This is the critical transition because it converts a temporary inventory reservation into a confirmed order.

What key, constraint, transaction, state check, or idempotency rule protects it?

1. Database transaction for reservation updates.
2. Unique constraint on payment_session_id.
3. Unique constraint on webhook event ID.
4. Idempotency check before processing payment events.
5. State validation:
   Only RESERVED reservations may transition to PAID.

Example:

If reservation status = PAID
→ Ignore event

If webhook already processed
→ Ignore event

What breaks if two requests/events hit this transition at the same time?

1. Inventory may be reduced twice.
2. Two orders may be created.
3. Duplicate confirmation emails/messages may be sent.
4. Multiple customers may believe they own the same inventory.
5. Support receives inconsistent order data.

## 8. What Not To Build

List scope you are rejecting for v1.

| Not In V1                       | Why Not Now                                                                           | Risk Of Building It Now                                                       |
| ------------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Full Microservices Architecture | Small backend team and one-week deadline. Existing relational database is sufficient. | Increased operational complexity, deployment issues, and slower delivery.     |
| Event-Driven Platform Rewrite   | Current system can be fixed without rebuilding the entire architecture.               | New bugs, delayed launch, and additional maintenance burden.                  |
| Cache-Based Inventory Ownership | Cache should improve performance, not determine inventory truth.                      | Stale cache can cause overselling and customers paying for unavailable items. |

## 9. Evidence Needed Before Trust

What proof would you require before implementing or shipping the risky parts?

| Claim                                   | Evidence Needed                                                                                                                                                                            |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Reservation system prevents overselling | Concurrent load testing with hundreds or thousands of users attempting to reserve the same product. Results must show inventory never goes negative and only available units are reserved. |
| Payment webhook handling is idempotent  | Tests with duplicate, delayed, and out-of-order webhook events. The same payment event must never create multiple orders or reduce inventory twice.                                        |
| Cache improves performance safely       | Proof that cache is used only for product-page display and that all inventory decisions still come from the database. Simulations should show stale cache cannot cause overselling.        |

## 10. Final Founder Recommendation

Choose one:

- Use AI plan mostly as-is
- Use modified AI plan
- Block AI plan and replace with safer v1
- Needs more proof before decision

Decision: Use modified AI plan

Founder update:

```text
The AI plan contains several useful ideas, especially inventory reservations, reservation expiration, and reducing database load through caching. However, some recommendations are unsafe as written and could recreate previous production incidents such as overselling and customers paying for unavailable inventory.

For v1, we should adopt the reservation-based approach, use the relational database as the source of truth, process payment webhooks idempotently, and release expired reservations automatically.

We should reject any design that allows checkout decisions based solely on cached inventory and avoid delaying inventory ownership until after payment succeeds.

This modified approach addresses FlashCart's business risks, fits the one-week delivery target, and avoids unnecessary architectural complexity.
```

## 11. Final One-Liner

Complete:

AI sounded correct, but it missed concurrency, inventory ownership, and stale-cache risks, so I changed the design to a database-backed reservation system with idempotent payment processing.