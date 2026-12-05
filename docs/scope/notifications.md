# Notifications

Part of the [Japandina V1 scope](index.md).

## M2

### 18. Notifications: events and email · M2 · R2 · needs a decision
The events that notify the customer, the seller concerned and the admin, sent
through a fallback chain whose first built channel is email.
**Done when:** each event of D90 to D93 and D114 (and the automatic cancellation,
D160) reaches its recipients; the chain is WhatsApp, then SMS, then email, and
skips a channel not yet built; a customer without an email gets no email.
**Decisions:** D43, D44, D90, D91, D92, D93, D97, D107, D114, D160.
**Depends on:** 8, 12, 14. Events of features built later (reviews, online
payment) are wired when those are built. **External:** an email sending
service, chosen by `/architect` (not one of OQ12 to OQ15).
**Progress:** not started.
- [ ] Design it (spec): `/architect notifications: events and email`

## M4

### 21. WhatsApp channel · M4 · R2 · needs a decision
The first channel of the chain, for every recipient.
**Done when:** notifications go out by WhatsApp first; a failure, as defined for
OQ19, passes them to the next channel.
**Decisions:** D94, D95, D96.
**Depends on:** 18. **External:** OQ14 (WhatsApp Business). **Open:** OQ19.
**Progress:** not started.
- [ ] Design it (spec): `/architect WhatsApp channel`

### 22. SMS channel · M4 · R2 · needs a decision
The fallback after WhatsApp, before email.
**Done when:** a notification that fails on WhatsApp goes by SMS; one that fails
by SMS goes by email when there is an address.
**Decisions:** D94, D95, D96, D97.
**Depends on:** 18, 21. **External:** OQ15 (SMS provider). **Open:** OQ19.
**Progress:** not started.
- [ ] Design it (spec): `/architect SMS channel`
