# Japandina

A marketplace where several sellers sell their products to customers through one
site, with Japandina collecting every payment and handling delivery. Each entry
gives the English name used in code, then the French business term. Sources are
the decisions of `docs/specs/0001-foundation/bilan-grilling.md`.

## Language

### Actors

**Admin** — « admin »:
A person holding the admin role, which runs Japandina's operations; several people may hold it, with identical rights (D143).
_Avoid_: gérant, manager

**Seller** — « vendeur » / « vendeuse »:
A person whose products are sold on Japandina and who is owed the full price of their sold items; the founder is one (D11, D20, D150).
_Avoid_: merchant, vendor

**Customer** — « client » / « cliente »:
A person who buys on Japandina, identified by their phone number, with or without an account (D104, D148).
_Avoid_: buyer, acheteuse

**Courier** — « livreur »:
An external person, neither seller nor admin, who picks up an order's items at the sellers and delivers it (D13, D15).

### Orders and delivery

**Order** — « commande »:
What a customer buys in one go, possibly from several sellers; it has at most one delivery (D13, D149).

**Delivery** — « livraison »:
The courier's single trip handing an order to the customer, as recorded by the admin (D16, D149).

**Pickup** — « récupération »:
The courier collecting an order's items at the sellers, as recorded by the admin (D75).

**WhatsApp order** — « commande WhatsApp »:
An order agreed on WhatsApp and entered by the admin, paid cash on delivery (D85–D89).

**Order source** — « provenance »:
Where an order comes from: TikTok, WhatsApp, direct or other (D46, D60, D89).

**Cancellation** — « annulation »:
The ending of a whole order, never at the customer's request: by the admin before delivery, by the admin at delivery after a delivery refusal or absence, or automatically when left unconfirmed (D33, D36, D38, D41, D98, D132, D158a).

**Delivery refusal** — « refus de livraison »:
The customer refusing the order at the door, or being absent, at delivery (D37, D38).

**Cash-on-delivery restriction** — « restriction du paiement à la livraison »:
The state of a customer who may no longer pay cash on delivery, after a first delivery refusal (D38, D108).

### Catalogue

**Variant** — « variante »:
One value of a product's single attribute (e.g. size M), with its own stock and the product's price (D53–D55).

**Stock** — « stock »:
The quantity of a variant available for sale (D61).

**Price validation** — « validation du prix »:
The admin's approval required before a seller's price change applies (D67).

**Sample data** — « données d'exemple »:
Fictitious products, sellers and categories shown at launch, not orderable, and later removed by the admin (D124–D128).
_Avoid_: seed

### Money

**Central collection** — « caisse centrale »:
The principle that Japandina receives the full payment of every order (D1).

**Amount due** — « dû »:
What Japandina owes a seller for their items that are delivered, paid and past the return window (D3, D19).

**Payout** — « reversement »:
A transfer made outside the application by the admin to a seller, and recorded in the application (D2).

**Seller balance** — « solde »:
A seller's amount due minus the payouts already recorded; it may be negative (D2, D26).

**Refund** — « remboursement »:
Giving the customer back the price of an item whose return is accepted, or of a cancelled order paid online (D6, D34).

### Returns

**Return** — « retour »:
A customer's request, within the return window, about a defective, damaged, non-conforming or wrong item (D4).

**Return window** — « délai de retour »:
The 24 hours following the recorded delivery (D18, D32).

**Restitution window** — « délai de restitution »:
The 24 hours following the admin's acceptance of a return, within which the customer brings the item back to its seller (D31).

**Resellable** — « revendable »:
The admin's verdict on a returned item; only a resellable item goes back into stock (D65).

### Customers

**Customer account** — « compte client »:
An optional account giving a customer their order history, saved details and the right to review (D102, D106).
_Avoid_: compte acheteuse

**Review** — « avis »:
A 1–5 rating with an optional comment by a customer whose item of the product counts as sold; one per customer and product (D45, D109, D111).

**Customer deactivation** — « désactivation »:
The admin's logical deletion of a customer: no login, details and reviews hidden, data kept (D122, D123).
_Avoid_: suppression
