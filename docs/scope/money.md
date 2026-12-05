# Money and reporting

Part of the [Japandina V1 scope](index.md). Everything touching payment,
refunds, amounts due and payouts is R3.

## M2

### 13. Recorded refunds and delivery fees · M2 · R3 · needs a decision
Refunds made outside the application and recorded by the admin, and the
delivery fee rule when a whole order comes back.
**Done when:** the admin records a refund (amount, date, agreed means) and the
return stays "to be refunded" until then, including after a failed provider
refund; the refund covers the item's price only; once every item of an order is
refunded, even through separate requests, the delivery fees are refunded too and
charged to the order's sellers in equal shares, each rounded up to the whole
franc.
**Decisions:** D6, D9, D23, D24, D25, D129, D130, D154.
**Depends on:** 12, 14. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect recorded refunds and delivery fees`

### 14. Amount due, balance and payouts · M2 · R3 · needs a decision
What Japandina owes each seller, the payouts the admin records, and the
remaining balance.
**Done when:** an item enters its seller's amount due at its full price once
delivered, paid and past the return window (held while a timely return request
is pending); delivery fees never enter it; the admin records payouts (amount,
date, means); the balance may go negative and is corrected by late returns; the
admin sees every balance, each seller sees their own without payout details;
cash never handed over and items lost en route never enter the amount due.
**Decisions:** D2, D3, D11, D12, D19, D20, D26, D59, D80, D153, D158b, D164.
**Depends on:** 8, 12. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect amount due, balance and payouts`

### 15. Statistics · M2 · R2 · needs a decision
Sales, WhatsApp clicks and order sources.
**Done when:** the admin sees items sold and amount by product, seller and
period, WhatsApp button clicks and order sources; a seller sees only the sales
of their own products; an item counts as sold at the same moment it enters the
amount due.
**Decisions:** D46, D47, D60, D83, D89.
**Depends on:** 6, 8, 14. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect statistics`

## M3

### 19. Wave payment · M3 · R3 · needs a decision
Online payment by Wave, with its stock check and refunds through Wave.
**Done when:** stock is checked right before the payment is validated and the
payment is blocked at 0; the order exists only once payment is confirmed, and
stock drops then; a payment taken at stock 0 leads to an admin cancellation;
cancelled online paid orders and accepted returns are refunded through Wave, the
items' price only, never the delivery fees on a cancellation.
**Decisions:** D7, D29, D34, D35, D39, D41, D42, D61, D62, D63, D77, D131, D154.
**Depends on:** 7, 8, 12, 13. **External:** OQ12 (Wave account). **Open:** OQ1
(refunds by API), OQ16 (stock check window).
**Progress:** not started.
- [ ] Design it (spec): `/architect Wave payment`

### 20. Orange Money payment · M3 · R3 · needs a decision
Same scope as feature 19, through Orange Money.
**Done when:** the same outcomes as feature 19 hold for Orange Money.
**Decisions:** D7, D29, D34, D35, D39, D41, D42, D61, D62, D63, D77, D131, D154.
**Depends on:** 7, 8, 12, 13 (and the pattern set by 19). **External:** OQ13
(Orange Money account). **Open:** OQ1, OQ16.
**Progress:** not started.
- [ ] Design it (spec): `/architect Orange Money payment`
