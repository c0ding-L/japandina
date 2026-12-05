# Customers

Part of the [Japandina V1 scope](index.md).

## M2

### 16. Customer deactivation · M2 · R2 · needs a decision
On a customer's request made outside the application, the admin deactivates
them. A logical deletion: the data stay in the database, backups and logs.
**Done when:** a deactivated customer can no longer log in; their contact
details are hidden from sellers and their reviews from the public; a cash on
delivery restriction on their number still applies; they can still order
without an account.
**Decisions:** D119, D122, D123.
**Depends on:** 7, 11. Review hiding completes with 25. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect customer deactivation`

## M4

### 23. Order tracking without account · M4 · R2 · needs a decision
A customer without an account finds their order, follows it and requests a
return from it.
**Done when:** a customer without an account reaches their own order only, sees
its state, and requests a return within the 24 h window.
**Decisions:** D79 (A), D105.
**Depends on:** 7, 12. **External:** maybe OQ15, depending on the means chosen
for OQ20. **Open:** OQ20.
**Progress:** not started.
- [ ] Design it (spec): `/architect order tracking without account`

### 24. Customer account · M4 · R2 · needs a decision
An optional account tied to the customer's phone number.
**Done when:** a customer can create an account or keep ordering without one;
the account shows every order linked to the number, whatever the channel, and
saves contact details and address; it opens the right to review.
**Decisions:** D102, D104, D106, D107, D110.
**Depends on:** 7. **External:** maybe OQ15, depending on the means chosen for
OQ21. **Open:** OQ21.
**Progress:** not started.
- [ ] Design it (spec): `/architect customer account`

### 25. Reviews · M4 · R2 · needs a decision
A 1 to 5 rating with an optional comment, public on the product page.
**Done when:** only a customer with an account whose item of the product counts
as sold can review it; one review per customer and product, editable and
deletable; it is public at once and the admin can hide it; sellers only read
reviews; a deactivated customer's reviews are hidden.
**Decisions:** D45, D109, D110, D111, D112, D113, D123.
**Depends on:** 14 (sold moment), 16, 24. **External:** through 24.
**Progress:** not started.
- [ ] Design it (spec): `/architect reviews`
