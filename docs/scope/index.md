# Scope: Japandina V1

A marketplace where several sellers sell their products to customers through one
site; Japandina collects every payment, organises one delivery per order, and
pays sellers outside the application. Every business rule comes from
`docs/specs/0001-foundation/bilan-grilling.md` (G1 validated); this scope adds
none. Terms follow `GLOSSARY.md`.

**Build approach:** Tracer Bullet (each feature is built end to end, data, logic
and screen, and works on its own).
**Rigor:** no workflow tier line. Each feature carries its risk class (R0 to R3)
from `AGENTS.md`, which decides its route (grilling, `/to-spec`, `/architect`)
and its checks. Risk classes below are proposals; each one is confirmed when its
work starts.

_These are recommendations to keep the build orderly. A feature's next step is
its first unticked box._

Milestones validated by the founder on 2026-12-05 (G2).

## At a glance

| # | Feature | Milestone | Risk | Status | File |
|---|---------|-----------|------|--------|------|
| 1 | Foundation | M1 | R3 | in-progress | [foundation](foundation.md) |
| 2 | Dev and test seed | M1 | R1 | planned | [foundation](foundation.md) |
| 3 | Categories | M1 | R2 | planned | [catalogue](catalogue.md) |
| 4 | Seller catalogue | M1 | R2 | planned | [catalogue](catalogue.md) |
| 5 | Admin validations | M1 | R3 | planned | [catalogue](catalogue.md) |
| 6 | Storefront | M1 | R1 | planned | [catalogue](catalogue.md) |
| 7 | Cart and cash on delivery checkout | M1 | R3 | planned | [orders](orders.md) |
| 8 | Order lifecycle and cancellations | M1 | R3 | planned | [orders](orders.md) |
| 9 | WhatsApp order entry | M1 | R2 | planned | [orders](orders.md) |
| 10 | Product and variant withdrawal | M1 | R2 | planned | [catalogue](catalogue.md) |
| 11 | Seller orders space | M1 | R2 | planned | [orders](orders.md) |
| 12 | Returns | M2 | R3 | planned | [orders](orders.md) |
| 13 | Recorded refunds and delivery fees | M2 | R3 | planned | [money](money.md) |
| 14 | Amount due, balance and payouts | M2 | R3 | planned | [money](money.md) |
| 15 | Statistics | M2 | R2 | planned | [money](money.md) |
| 16 | Customer deactivation | M2 | R2 | planned | [customers](customers.md) |
| 17 | Sample data | M2 | R3 | planned | [catalogue](catalogue.md) |
| 18 | Notifications: events and email | M2 | R2 | planned | [notifications](notifications.md) |
| 19 | Wave payment | M3 | R3 | planned | [money](money.md) |
| 20 | Orange Money payment | M3 | R3 | planned | [money](money.md) |
| 21 | WhatsApp channel | M4 | R2 | planned | [notifications](notifications.md) |
| 22 | SMS channel | M4 | R2 | planned | [notifications](notifications.md) |
| 23 | Order tracking without account | M4 | R2 | planned | [customers](customers.md) |
| 24 | Customer account | M4 | R2 | planned | [customers](customers.md) |
| 25 | Reviews | M4 | R2 | planned | [customers](customers.md) |

## Milestones

`/finish-milestone` reads the feature list of each milestone below. A milestone
never holds a feature that waits for an external account it cannot wait for.

### M1: Sell with cash on delivery

No external account needed. Sellers publish products, customers order and pay
cash on delivery, the admin runs each order from confirmation to delivery or
cancellation, and WhatsApp orders are entered by the admin.

Features: 1 Foundation · 2 Dev and test seed · 3 Categories · 4 Seller
catalogue · 5 Admin validations · 6 Storefront · 7 Cart and cash on delivery
checkout · 8 Order lifecycle and cancellations · 9 WhatsApp order entry ·
10 Product and variant withdrawal · 11 Seller orders space.

### M2: Returns and money owed

No external account needed (the email channel of feature 18 needs a sending
service, chosen by `/architect`; it is not one of OQ12 to OQ15). Returns,
recorded refunds, amounts due, payouts, statistics, sample data and the
notification events.

Features: 12 Returns · 13 Recorded refunds and delivery fees · 14 Amount due,
balance and payouts · 15 Statistics · 16 Customer deactivation · 17 Sample
data · 18 Notifications: events and email.

### M3: Online payment

Waits for OQ12 (Wave) and OQ13 (Orange Money).

Features: 19 Wave payment · 20 Orange Money payment.

### M4: WhatsApp and SMS channels, customer space

Waits for OQ14 (WhatsApp Business) and OQ15 (SMS provider). Features 23 and 24
sit here because their verification means (OQ20, OQ21) may rely on SMS; if
`/architect` picks a means with no external account for OQ20, feature 23 can
move to M2 (through `/scope`).

Features: 21 WhatsApp channel · 22 SMS channel · 23 Order tracking without
account · 24 Customer account · 25 Reviews.

### Site opening

D42 makes Wave, Orange Money and cash on delivery all available when the site
opens, so the public opening cannot come before M3. No deployment is planned
for now (`AGENTS.md`): a milestone ends at the push of `main`.

## External dependencies

| Id | What | Features that wait for it |
|----|------|---------------------------|
| OQ12 | Wave merchant account and API access | 19 |
| OQ13 | Orange Money merchant account and API access | 20 |
| OQ14 | WhatsApp Business API: verified account, approved templates, cost | 21 |
| OQ15 | SMS provider: choice and cost | 22; maybe 23 (OQ20) and 24 (OQ21) |

Technical open questions for `/architect`, attached to their feature: OQ1 and
OQ16 (19, 20), OQ19 (21, 22), OQ20 (23), OQ21 (24). Business, non blocking:
OQ22, how long the admin action trail is kept and who reads it (1).

## Gaps found while scoping (not decided)

These are not in the grilling report. None is guessed here; each goes back to
the founder through `/grill-with-docs` before the feature that needs it is
specified.

- **G-a** Who creates seller accounts and admin accounts (D57, D143). Needed by
  1 and 4.
- **G-b** The delivery fee amount the customer pays (D22 says only that the
  customer always pays it). Needed by 7. Until decided, it lives in
  `src/config/` marked `PROVISIONAL — not a business rule`.
- **G-c** The terms of sale text and its first version (D116). It comes from the
  founder or the counsel the founder chooses. Needed by 7.

## Sample data vs dev and test seed

Two distinct things, never mixed:

- **Sample data** (feature 17, D124 and following) is a business feature that
  runs in production: fictitious products, sellers and categories shown at
  launch, not orderable, removed by the admin. `GLOSSARY.md` says to avoid the
  word "seed" for it.
- **Dev and test seed** (feature 2) is a technical tool that fills the
  development and throwaway test databases. It never runs in production, and a
  seed that deletes rows never runs against a database that holds real data
  (`docs/coding-standards.md`).

## Out of scope for V1

Copied from the grilling report.

- **H1** Bank transfer as a V1 payment method (D39).
- **H2** Payout execution inside the application (D1).
- **H3** Courier accounting inside the application: fees owed to the courier and cash he holds (D17).
- **H4** Courier account or access to the application (D16).
- **H5** Free delivery above an order amount, in V1 (D22).
- **H6** Cancellation by the buyer, or at the buyer's request (D33).
- **H7** Partial cancellation of an order (D36).
- **H8** Commission taken by Japandina (D20).
- **H9** Bank card payment, in V1 (D39).
- **H10** Product page visit statistics, in V1 (D46).
- **H11** English, or any language other than French, in V1 (D48).
- **H12** Buyer personalisation of an item at order time, in V1 (D56).
- **H13** A final "completed" order status after delivery (D78).
- **H14** Online payment for an order entered by the admin after a WhatsApp exchange (D86).
- **H15** The courier's identity recorded in the application (D76).
- **H16** Stock reservation while an online payment is pending (D61).
- **H17** Any warranty handled in the application beyond the 24 h return window, electronics included, in V1 (D115).
- **H18** Seller replies to reviews, or flagging of reviews in the application (D113).
- **H19** A buyer deleting her own account, in V1 (D119).

## Deferred decisions

Copied from the grilling report, with their reopening criterion.

- **R1** Who pays the courier when delivery is free (D22). Reopen when free delivery enters scope (announced for V2).
- **R2** Refund of a bank transfer payment (OQ2, D8). Reopen if bank transfer enters scope (D39, H1).
- **R3** How the terms of sale apply to an order the admin enters after a WhatsApp exchange (D85, D116). Reopen when the terms of sale text is available (Q138). Neither the construction nor the launch of WhatsApp order entry (feature 9) is tied to it.

## Legend

- **Status** (set by the pipeline): `planned` → `in-progress` → `done`, plus
  `dropped` (kept for history). **Progress** (in each feature) is the plain
  words state of the work.
- **needs a decision**: run the decision box first; it ends with `(spec)`.
- **Next step**: the first unticked box of a feature.
- When `/architect` captures a spec, it ticks `Design it (spec)`, links the
  spec, and adds `Build it` with 2 to 5 milestone sub items, then `Verify it`
  and `Test it`. Atomic build tasks stay in the spec.
