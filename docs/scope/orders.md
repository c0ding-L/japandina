# Orders and returns

Part of the [Japandina V1 scope](index.md).

## M1

### 7. Cart and cash on delivery checkout · M1 · R3 · needs a decision
A customer fills a cart and places a cash on delivery order, with or without an
account. R3: prices, delivery fees and stock are written here.
**Done when:** the order is identified by the customer's phone number (always
required, email optional); the terms of sale box must be ticked and the accepted
version is recorded; prices are frozen at ordering; the customer pays the
delivery fees; stock drops as the order is placed; a restricted number cannot
choose cash on delivery; the order source is recorded; the order enters "to
confirm".
**Decisions:** D22, D38 (restriction check), D60, D61, D68, D73, D102, D104,
D107, D116.
**Depends on:** 4, 5, 6. **External:** none. **Open:** gaps G-b (delivery fee
amount) and G-c (terms of sale text) in [index](index.md).
**Progress:** not started.
- [ ] Design it (spec): `/architect cart and cash on delivery checkout`

### 8. Order lifecycle and cancellations · M1 · R3 · needs a decision
The admin back office runs each order from confirmation to delivery, records the
cash when it arrives, and handles every cancellation case. R3: cash receipt is a
payment fact and stock is written here.
**Done when:** the admin confirms a cash on delivery order, records it ready
(the whole order, D158c), picked up, delivered (the time that starts the 24 h
return window), and cash received as a separate fact; an order left "to confirm"
10 h, night included, is cancelled automatically; the eleven cancellation cases
of D161 and D163 work, always on the whole order; a refusal or absence in cash on
delivery restricts the number, a refusal for a return reason does not; the admin
lifts a restriction case by case; stock comes back as D64 and D165 say.
**Decisions:** D10, D13, D15, D16, D17, D21, D32, D33, D36, D37, D38, D40, D64,
D74, D75, D76, D78, D98, D99, D108, D132, D133, D153, D158a, D158c, D160, D161,
D162, D163, D164, D165.
**Depends on:** 7. **External:** none. Online paid cases (D34, D35, D41, D63,
D131) are completed by features 19 and 20.
**Progress:** not started.
- [ ] Design it (spec): `/architect order lifecycle and cancellations`

### 9. WhatsApp order entry · M1 · R2 · needs a decision
The admin enters an order agreed on WhatsApp for the customer.
**Done when:** the order is cash on delivery only, created directly as
"confirmed", with the source "WhatsApp", and follows the same stock, status,
amount due and return rules; a restricted number cannot have one entered.
**Decisions:** D85, D86, D87, D88, D89. Deferred: R3 (terms of sale for these
orders), not blocking.
**Depends on:** 4, 8. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect WhatsApp order entry`

### 11. Seller orders space · M1 · R2 · needs a decision
Each seller sees the orders that hold their items.
**Done when:** a seller sees only their own items (product, variant, quantity),
the order's state, and the customer's name, phone and address, for all their
orders including old ones; another seller's items stay hidden.
**Decisions:** D57, D58, D118.
**Depends on:** 8. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect seller orders space`

## M2

### 12. Returns · M2 · R3 · needs a decision
Per item returns, recorded by the admin, decided by the admin, with the 24 h
windows. R3: a return holds back and corrects the amount due.
**Done when:** the admin records a request made outside the application with the
time the customer made it; only a defect reason is accepted; a timely request
holds the item out of the amount due until decided; on acceptance the customer
has 24 h to hand the item back to its seller, else the return is cancelled
automatically (undone if a timely hand back is recorded late); the admin records
the hand back and whether the item is resellable; a refusal at the door for a
return reason on an online paid order follows D131.
**Decisions:** D4, D5, D18, D19, D27, D28, D29, D30, D31, D65, D79 (B), D80,
D81, D82, D131, D158b.
**Depends on:** 8. **External:** none. The in application request (D79 A) comes
with feature 23.
**Progress:** not started.
- [ ] Design it (spec): `/architect returns`
