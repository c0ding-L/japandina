# Catalogue

Part of the [Japandina V1 scope](index.md).

## M1

### 3. Categories · M1 · R2 · needs a decision
The admin manages a two level category tree; every product sits at the lowest
level.
**Done when:** only the admin creates, renames and deletes categories; at most
two levels; a first subcategory takes the products of its parent; a category
holding products cannot be deleted.
**Decisions:** D50, D51, D52, D134, D135.
**Depends on:** 1. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect categories`

### 4. Seller catalogue · M1 · R2 · needs a decision
Each seller manages their own products: one freely named attribute, variants
with their own stock, one price per product.
**Done when:** a seller creates a product visible at once; adds or removes
variants; a stock increase applies at once; name, description, photos, category
and variant changes apply at once; price changes and stock decreases are sent
to validation (feature 5).
**Decisions:** D53, D54, D55, D56, D57, D66, D69 (increase), D70, D71, D72, D157.
**Depends on:** 1, 3. **External:** none. **Open:** gap G-a (seller account
creation) in [index](index.md).
**Progress:** not started.
- [ ] Design it (spec): `/architect seller catalogue`

### 5. Admin validations · M1 · R3 · needs a decision
Price changes and stock decreases wait for an admin before they apply. R3
because a price decides what customers pay.
**Done when:** a pending price change leaves the old price shown and applied
until an admin validates it; a pending stock decrease leaves the old stock on
sale until validated; an order keeps the price frozen when it was placed; a cart
shows the current validated price before ordering.
**Decisions:** D67, D68, D69 (decrease), D93 (D, E).
**Depends on:** 4. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect admin validations`

### 6. Storefront · M1 · R1 · needs a decision
The public site: category browsing, keyword search, filters, product page and
its prefilled WhatsApp button, with the order source marker read from shared
links.
**Done when:** a visitor browses by category, searches by keyword and filters by
category, price, seller and availability; the product page WhatsApp button
reaches Japandina's number and each click is counted; a link marked TikTok or
WhatsApp tags the visit's source, otherwise "direct"; French only.
**Decisions:** D46 (B, clicks counted), D48, D49, D60, D84.
**Depends on:** 3, 4. **External:** none (a prefilled WhatsApp link needs no
Business API).
**Progress:** not started.
- [ ] Design it (spec): `/architect storefront`

### 10. Product and variant withdrawal · M1 · R2 · needs a decision
The admin hides a product; a seller removes a variant; orders in progress that
contain them are cancelled by the admin.
**Done when:** a withdrawn product or removed variant is hidden, kept in the
database; the admin cancels each order in progress before delivery that holds
it; delivered orders and returns in progress are untouched; the admin can undo a
seller's immediate change.
**Decisions:** D66, D70, D71, D72, D136, D137, D159.
**Depends on:** 4, 8. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect product and variant withdrawal`

## M2

### 17. Sample data · M2 · R3 · needs a decision
Fictitious products, sellers and categories shown in production at launch so
the site does not look empty, then removed by the admin from the back office.
R3: the removal is a real, irreversible deletion, built under G-Irr.
**Done when:** sample products are visible, marked as samples and cannot be
ordered; sample sellers have no usable account and only sample products; the
admin sees the inventory (products, sellers, categories, WhatsApp clicks), then
one click deletes them all; the removal is refused while a real product sits in
a sample category; G-Irr rehearsal on a throwaway copy done before delivery.
**Decisions:** D124, D125, D126, D127, D128, D139, D140, D141, D142, D155, D156.
**Depends on:** 3, 4, 6. **External:** none.
**Progress:** not started.
- [ ] Design it (spec): `/architect sample data`
