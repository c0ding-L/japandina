# Visual direction — storefront

Status: **reference, not frozen** (chosen 2026-12-06). It fixes the look of the public
storefront until the founder decides otherwise. The admin and seller spaces reuse the
same tokens and component rules, with a denser layout.

Source: Zite prototype, visual only — https://s98ptx6mzf.zite.so/ (code in
`E:/PROGRAMMING/PROJECTS/japandina-prototype`, not reused: it runs on Zite's stack,
not ours).

**Scope of this document: look and feel only.** Content, features and business rules
come from `docs/specs/0001-foundation/bilan-grilling.md` and `docs/scope/`. Where the
prototype shows a feature or a promise that the report does not contain, it is not part
of this direction (see "Do not carry over").

## 1. Principles

1. **Poster-like and confident.** Big condensed uppercase titles, black and white
   photography for mood, one bright red for action. The tone speaks to customers who
   arrive from TikTok.
2. **One accent, used sparingly.** Red marks the logo dot, primary buttons, badges,
   active links and stars. Everything else is black, white and greys.
3. **Square everything.** Radius 0 on images, cards, buttons, inputs, badges and
   panels. The only round shapes are icons and the WhatsApp brand button.
4. **Photography carries the page.** Products shot in studio on a plain light grey
   background, one object per picture, no props competing. Hero and editorial blocks
   may use people and street scenes, desaturated.
5. **Same grammar on every page.** Eyebrow + big display title + short muted line, then
   content. Empty states, account pages and the checkout follow it too.

## 2. Tokens

Exposed as CSS variables (HSL, shadcn/ui convention) and mapped in Tailwind.

| Token | HSL | Hex | Use |
|---|---|---|---|
| `--background` | `0 0% 100%` | `#FFFFFF` | Page |
| `--foreground` / `--ink` / `--primary` | `0 0% 6%` | `#0F0F0F` | Text, dark buttons, hero ground |
| `--muted` | `0 0% 96%` | `#F5F5F5` | Utility bar, alternate section ground, image placeholder |
| `--muted-foreground` | `0 0% 38%` | `#616161` | Secondary text, eyebrows on light ground |
| `--border` | `0 0% 88%` | `#E0E0E0` | Card and table borders, dividers |
| `--input` | `0 0% 80%` | `#CCCCCC` | Input borders |
| `--brand` / `--cta` | `357 82% 49%` | `#E31621` | Accent (see principle 2) |
| `--brand-foreground` | `0 0% 100%` | `#FFFFFF` | Text on red |
| `--destructive` | `0 74% 46%` | `#CC1E1E` | Form errors |
| WhatsApp | — | `#25D366` border, `#0F7A41` text | WhatsApp buttons only |
| `--radius` | `0rem` | | Everywhere |

Accent decided by the founder on 2026-12-06: red `#E31621`, for now. Burgundy `#791717`
remains the known alternative; switching changes only `--brand` / `--cta`.

Shadows: almost none. A 1 px, 5 % black shadow at most on floating elements (sticky
header on scroll, menus, toasts).

Dark mode: not part of V1.

## 3. Typography

Fonts (Google Fonts): **Anton** for display, **Archivo** 400/500/600/700 for text.
Fallbacks: `Impact, sans-serif` and `'Helvetica Neue', sans-serif`.

| Role | Font | Size (mobile → desktop) | Style |
|---|---|---|---|
| Hero title | Anton | 56 → 112 px | Uppercase, line-height 0.9 |
| Page title (product, checkout, catalogue) | Anton | 48 → 72 px | Uppercase, line-height 0.95 |
| Section title | Anton | 48 → 60 px (40 → 48 for secondary sections) | Uppercase |
| Card title | Anton | 18 → 22 px | Uppercase |
| Price on card | Anton | 20 → 26 px | Uppercase digits |
| Price on product page | Anton | 48 px | |
| Eyebrow / label / nav link | Archivo 600 | 11–12 px | Uppercase, letter-spacing 0.12em |
| Body | Archivo 400 | 14 → 16 px | Line-height 1.5, max ~70 characters |
| Small / meta | Archivo 400–500 | 12–13 px | Muted colour |

Rules: display text is always uppercase with weight 400 (Anton has one weight). Never
set body text in Anton. Prices always use the `18 500 FCFA` format.

## 4. Layout

- Container: max width 1280 px, side padding 16 px (mobile) / 24 px (≥ 768 px).
- Vertical rhythm between sections: 64 px mobile, 96 px desktop.
- Grids: product grid 2 columns (mobile) → 3 (≥ 768 px) → 4 (≥ 1024 px), gap 8 px
  mobile / 16 px desktop. Category mosaic: first tile spans 2×2, others 1×1, 2 columns
  mobile → 4 desktop.
- Alternate grounds: white and `--muted` sections alternate; the hero and one editorial
  block per page may be full-bleed black.
- Breakpoints: Tailwind defaults (sm 640, md 768, lg 1024, xl 1280).

## 5. Components

### Utility bar (top)
Thin `--muted` band, 11 px uppercase eyebrow text. Left: short service line; right:
"Suivre ma commande", "Aide", "Contact". Hidden links on mobile except the left line.
Its wording must state only decided facts (e.g. payment on delivery, delivery area).

### Header
White, sticky, bottom border. Logo "JAPANDINA" in Anton with a red full stop. Category
links in 12 px uppercase Archivo 600, active link in red. Right: search icon, account
icon, cart button (solid red, uppercase "Panier (n)"). Search opens a full-width bar
below the header: 1 px black border, red "Chercher" button attached.
Mobile: menu icon left of the logo, full-screen list of categories in Anton.

### Hero
Full-bleed black, photo desaturated at ~70 % opacity, left-to-right black gradient.
Content bottom-left: red eyebrow tag, hero title, one muted line, two buttons (red
primary, white secondary). Min height 520 px mobile, 620 px desktop.

### Service strip
Under the hero, bordered, 3 columns with vertical dividers (stacked on mobile). Red
line icon + Anton 20 px title + eyebrow subtitle.

### Category mosaic
Photo tiles, image zoom 1.04–1.05 on hover, bottom black gradient, category name in
Anton (white) bottom-left, arrow bottom-right.

### Filter chips
Square chips, 11 px uppercase; inactive: 1 px border at 40 % black; active: solid black,
white text.

### Product card
- Image 4:3 on light grey, zoom on hover; out-of-stock image at 50 % opacity.
- Badge bottom-left of the image, 10 px uppercase on solid colour: red for "Nouveau",
  black for "Épuisé".
- Title (Anton), one uppercase meta line (category, key detail), two-line muted
  description, then price (Anton) and colour squares (12 px) aligned at the bottom.
- The whole card is the link (stretched link on the title).

### Product page
Breadcrumb (eyebrow, chevrons). Two columns ≥ 768 px: square main image + thumbnails
(64 → 80 px); right column: title 48 → 72 px, stars (red) + "4,9 · 21 avis", seller
chip ("Vendu par …", bordered, initials avatar), description, variant selector, price
box (bordered, price in Anton 48 px, stock line with check icon, share button), then a
2-column action row: red "Ajouter au panier" (56 px high, uppercase) and WhatsApp
button (green border). Below: tabs "Détails / Avis / Livraison", details as a bordered
two-column table, then "Produits similaires".

Variant selector: colour as 40 px squares with an outline on the selected one; text
values as square buttons, selected one solid black.

### Buttons
| Kind | Look |
|---|---|
| Primary | Solid red, white 12 px uppercase text, letter-spacing 0.12em, 48–56 px high |
| Secondary | White (on dark) or 1 px black border (on light), same text style; hover inverts to black |
| Dark | Solid black, white text (empty states, "Voir le catalogue") |
| Link | Red uppercase eyebrow + arrow |
| WhatsApp | White, green border `#25D366`, green text `#0F7A41`, WhatsApp icon; floating version bottom-right, solid `#25D366` with black text and icon (white on this green is only 2:1) |

### Forms (checkout, contact, account)
Square inputs, 1 px `--input` border, black focus ring. Labels 14 px semibold above the
field, errors in `--destructive` under it. The checkout groups fields in bordered
blocks numbered by a red 28 px square with the step number, title in Anton 24 px. Order
summary in a sticky 380 px right column (collapsible block on mobile); total line in
Anton.

### Choice cards (delivery area, payment method)
Bordered blocks; selected one has a 2 px black outline and a faint grey ground.

### Empty state
Dashed border block, 56 px grey icon square, Anton 30 px title, muted line, black button.

### Footer
White with top border. Logo left, tagline in Anton right. Four columns of links with red
eyebrow headings. Bottom line in 11 px uppercase muted text.

### Feedback
Toasts bottom-right, black ground, white text, square. Stars: red filled, grey empty.
Skeletons: `--muted` blocks with the same geometry as the content.

## 6. Motion

Hover only: image zoom (500 ms), colour inversion on buttons and chips (150 ms), arrow
nudge 4 px. No entrance animations. Respect `prefers-reduced-motion`.

## 7. Accessibility

Contrast (checked): white on `#E31621` is 4.8:1 and white on `#791717` is 10.8:1, both AA. Muted text `#616161` is 6.2:1 on white and 5.7:1 on `#F5F5F5`. The prototype's WhatsApp text `#128C4B` is only 4.3:1 on white: use `#0F7A41` (5.4:1) instead. Visible focus ring
(black, 2 px) on every control. Touch targets ≥ 44 px (the 36 px favourite-style icon
buttons of the prototype must grow). Alt text on product images; decorative images
`alt=""`.

## 8. Known defects of the prototype (fix, do not copy)

1. **Header overflows around 1024 px**: seven uppercase category links do not fit, the
   page scrolls horizontally and the cart button leaves the screen. Switch to the
   compact menu below 1280 px, or shorten the category list.
2. Icon buttons are 36–40 px; raise to 44 px.
3. Product images are hosted on a third-party CDN; ours will come from our own storage.

## 9. Do not carry over

These appear in the prototype but are not decided in the grilling report, or are out
of scope. The visual style above applies to whatever the report does define.

- Favourites (heart buttons, "Favoris" page and header icon).
- Bank card and bank transfer payment (H9, H1); buyer personalisation (H12).
- Colour **and** size on one product, or a price per variant (D54, D55: one attribute,
  one price).
- Seller ratings; reviews without an account (feature 25).
- Promises such as "Livraison 24–48 h", delivery times per area, "Réponse en moins
  d'une heure", and a "Top ventes" badge.
- Order status names "Commande reçue" / "En préparation" (use the report's names).
