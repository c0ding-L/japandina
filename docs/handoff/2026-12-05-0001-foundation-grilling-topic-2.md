# Handoff — 0001-foundation grilling (paused after topic 2)

Date: 2026-12-05. Branch: `feature/0001-foundation`. Previous handoff:
`docs/handoff/2026-12-05-0001-foundation-grilling.md` (its working rules and
method deviations still apply; they are repeated below).

## What this session did

Resumed `/grill-with-docs` (mattpocock-skills 1.3.1: `grilling` +
`domain-modeling`, with the `AGENTS.md` overrides) on Japandina's domain.
Covered topic 2, the real V1 scope.

## Where things are

- Report: `docs/specs/0001-foundation/bilan-grilling.md`, status DRAFT, committed
  in `07daa1c`.
  - Topic 2 decisions: D39 (in its numbering slot) and D42–D60:
    - payments: Wave, Orange Money and cash on delivery, all three at launch (D39, D42);
    - notifications: WhatsApp, SMS and email, sent to the buyer, the seller and the admin (D43, D44);
    - reviews: public rating 1–5 with an optional comment (D45);
    - statistics: sales, WhatsApp clicks and order source; the admin sees all, a seller sees her own sales only (D46, D47);
    - French only (D48);
    - search with keywords and filters (D49);
    - categories: one category per product, at most two levels, product at the lowest level, admin only (D50–D52);
    - variants: one freely named attribute, shared price, stock per variant (D53–D55);
    - no personalisation (D56);
    - seller accounts (D57); a seller sees her own items in an order plus the buyer's name, phone number and address (D58);
    - amount due and balance seen by the admin and by each seller for her own (D59, resolves OQ3);
    - order source detected automatically from marked links (D60).
  - Effects of D39 on topic 1, as validated by the human: OQ2 resolved and
    deferred as R2; D8 moot, see R2; H1 confirmed out of scope; OQ1 limited to
    Wave and Orange Money; D7 interpretation corrected (bank card moot in V1).
  - New open questions: OQ10 (notification events and channels, blocking, asked
    after the order statuses), OQ11 (category edge cases, blocking, with edge
    cases), OQ12–OQ15 (external: Wave, Orange Money, WhatsApp Business API, SMS
    provider; non-blocking for the grilling, for `/architect` and `/scope`).
  - Out of scope H1–H12 (H9 card, H10 page-visit stats, H11 English, H12
    personalisation). Deferred R1, R2.
  - Glossary proposals unchanged (13 terms), still awaiting the human's explicit
    "oui". `GLOSSARY.md` does NOT exist and must not be written before that "oui".
- Next question number: **Q61**. Next decision number: D61.

## Next step on resume

1. Re-read, and say you did: `AGENTS.md`, `docs/coding-standards.md`,
   `docs/ai-interaction.md`, the build plan, this handoff, the report. No
   `GLOSSARY.md`, ADR or accepted spec exists yet.
2. Topic 3, one question at a time: stock and reservation; validation of seller
   product creation and price/stock changes (D57 leaves it open); "verifiable"
   reviews and moderation (D45); buyer account (needed by D38 to recognise a
   restricted buyer); ordering through WhatsApp (the prefilled button: to whom it
   goes, how the order enters the application, its source vs. D60); order
   statuses (D3, D21, D29–D41 constrain them), including when an item counts as
   "sold" for statistics (D46); returns and warranty (electronics warranty vs.
   D4/D18); delivery (zones, fees, 48 h; no free delivery, D22); terms of sale and
   personal data (D58 gives sellers buyers' contact details); seed removal when
   real data depend on it.
3. Right after the order statuses: OQ10 (which events notify whom, by which channel).
4. Then the remaining open questions (OQ4–OQ7, OQ11), actors and journeys (admin
   vs. « gérant »; acheteuse vs. client), workarounds, out of scope, deferred
   decisions with criteria.
5. Glossary: ask "oui" on the proposals, and the French business term for Seller.
   The human has been using « vendeur ou vendeuse » in questions this session.
6. Finish by turning the report into the relay contract (status no longer DRAFT),
   then `/to-spec` (check it exists) and `/architect` in a new session.

## Working rules the human enforced

- One question at a time; on business questions, options without any recommendation.
- In the report, each decision carries: the original question, the answer quoted
  exactly, and for a letter answer the full chosen option text copied verbatim
  (plus any option it references); options not chosen are listed when they
  define an exclusion. Interpretation in English, separate field.
- Stable identifiers; `OQn` for open questions. Withdrawn or moved items keep a
  line so numbering stays stable.
- Changing an existing decision: propose the treatment (resolved, out of scope,
  deferred, interpretation to correct) and wait for the human's decision; quoted
  answers and options are never changed, a correction is added as a separate line.
- A value the human leaves undecided goes to `src/config/` as PROVISIONAL; ask
  whether each value is decided or provisional, never assume.

## Method deviations to keep in mind

- `grilling` asks a whole frontier per round with recommendations, and
  `domain-modeling` writes `GLOSSARY.md` inline. Both overridden by `AGENTS.md`.
- No `/handoff` skill exists in this repo; this file was written by hand at the
  path `AGENTS.md` prescribes.

## Git

- Commits this session: `07daa1c` (report), plus this handoff.
- Untracked, not touched: `docs/inputs/` (the build plan), `japandina-repo-files.zip`.
- Uncommitted human change, not touched: `.claude/skills/finish-feature/SKILL.md`.
- No push.
