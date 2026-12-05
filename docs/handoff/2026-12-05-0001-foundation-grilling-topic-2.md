# Handoff — 0001-foundation grilling (paused after topic 2)

Date: 2026-12-05. Branch: `feature/0001-foundation`. Previous handoff:
`docs/handoff/2026-12-05-0001-foundation-grilling.md`.

## Where things are

- The report is the source of truth: `docs/specs/0001-foundation/bilan-grilling.md`
  (status DRAFT). Read it whole; this file does not repeat its content.
- Done: topic 1 (D1–D41) and topic 2, real V1 scope (D39, D42–D60). Topic 2's
  effects on topic 1 were applied with the human's validation (OQ2 → R2, D8, H1,
  OQ1, D7). Commits `07daa1c` (report) and this handoff.
- Pending in the report:
  - OQ10 (notification events and channels) is blocking and waits for the order statuses;
  - OQ4–OQ7 and OQ11 are queued for the edge cases;
  - OQ12–OQ15 are external and non-blocking for the grilling (for `/architect` and `/scope`);
  - the 13 glossary proposals still await the human's explicit "oui".
- `GLOSSARY.md`, `docs/adr/` and accepted specs do not exist yet.
- Next numbers: **Q61**, D61. Next out-of-scope H13, next deferred R3, next open question OQ16.

## Next session focus: topic 3

Ask one question at a time, in French, options without recommendation:

1. Stock and reservation (stock is per variant, D54).
2. Validation of seller product creation and price/stock changes (D57 leaves it open).
3. "Verifiable" reviews and moderation (D45).
4. Buyer account (D38 needs to recognise a restricted buyer).
5. Ordering through WhatsApp: whom the prefilled button reaches, how the order
   enters the application, its source vs. D60.
6. Order statuses, constrained by D3, D21, D29–D41; include when an item counts
   as "sold" for statistics (D46). Then **OQ10** right away.
7. Returns and warranty (electronics warranty vs. D4/D18).
8. Delivery: zones, fees, 48 h. No free delivery (D22).
9. Terms of sale and personal data (D58 gives sellers the buyer's contact details).
10. Seed removal when real data depend on it.

Then: OQ4–OQ7 and OQ11, actors and journeys (admin vs. « gérant », acheteuse vs.
client), workarounds, out of scope, deferred decisions with criteria. Then the
glossary "oui" and the French term for Seller; the human uses « vendeur ou
vendeuse ». Finally, turn the report into the relay contract (no longer DRAFT).

## Working rules the human enforced (not written elsewhere)

- The report records each decision with:
  - the original question;
  - the answer, quoted exactly;
  - for a letter answer, the full text of the chosen option, verbatim, plus any option it references;
  - the options not chosen, when they define an exclusion;
  - the interpretation, in English, in a separate field.
- To change an existing item: propose a treatment (resolved, out of scope,
  deferred, interpretation to correct) and wait for the human. Never edit quoted
  text; add a correction line instead.
- For every value: ask whether it is decided or provisional, never assume.
- Method overrides: `grilling` (whole frontier per round, with recommendations) and
  `domain-modeling` (writes `GLOSSARY.md` inline) are overridden by `AGENTS.md`.

## Suggested skills

- `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling` — together
  `/grill-with-docs`, to resume topic 3, with the overrides above.
- `mattpocock-skills:handoff` — if the session gets heavy, to write the next file
  in `docs/handoff/<date>-<topic>.md`.
- After the report becomes a relay contract: `/to-spec` (not found in this
  session's skill list; check it exists), then `architect` in a new session.

## Git

- Not touched: `docs/inputs/` and `japandina-repo-files.zip` (untracked),
  `.claude/skills/finish-feature/SKILL.md` (uncommitted human change).
- No push.
