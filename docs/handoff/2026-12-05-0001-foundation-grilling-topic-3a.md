# Handoff — 0001-foundation grilling (paused after topic 3a)

Date: 2026-12-05. Branch: `feature/0001-foundation`. Previous handoff:
`docs/handoff/2026-12-05-0001-foundation-grilling-topic-2.md`.

## Where things are

- The report is the source of truth: `docs/specs/0001-foundation/bilan-grilling.md`
  (status DRAFT). Read it whole; this file does not repeat its content.
- Done: topic 1 (D1–D41), topic 2 (D39, D42–D60), topic 3a (D61–D97): stock,
  admin validation of seller changes, order statuses, WhatsApp orders,
  notifications. OQ10 is resolved (D90–D97). Report commit: `ce8e6b7`.
- The order statuses are a **deduced** table in the report (section "Deduced —
  order statuses"); names are working labels, user-facing wording not decided.
- Pending in the report:
  - blocking, for the edge cases: OQ4, OQ6, OQ7, OQ11, OQ17 (withdrawn product
    or removed variant with orders in progress);
  - non-blocking: OQ5, OQ18 (buyer email, with the buyer-account topic);
  - technical / external, for `/architect` and `/scope`: OQ1, OQ12–OQ16;
  - 20 glossary proposals still await the human's explicit "oui".
- `GLOSSARY.md`, `docs/adr/` and accepted specs do not exist yet.
- Next numbers: **Q98**, D98, OQ19, H17, R3.

## Next session focus: rest of topic 3

Ask one question at a time, in French, options without recommendation:

1. Buyer account: how a buyer is identified (phone number?), needed by D38, D79
   (return request in the application), D88 (restricted buyer on WhatsApp) and
   OQ18 (email address).
2. "Verifiable" reviews and moderation (D45). Who may review: D83 gives a
   candidate moment (item counted as sold), to ask, not assume.
3. Returns and warranty (electronics warranty vs. D4/D18).
4. Delivery: zones, fees, 48 h. No free delivery (D22).
5. Terms of sale and personal data (D58 gives sellers the buyer's contact details).
6. Seed removal when real data depend on it.

Then: edge cases OQ4–OQ7, OQ11, OQ17; actors and journeys (admin vs. « gérant »,
acheteuse vs. client); user-facing status names; workarounds; out of scope;
deferred decisions with criteria. Then the glossary "oui" and the French term for
Seller (the human uses « vendeur ou vendeuse »). Finally, turn the report into
the relay contract (no longer DRAFT).

## Working rules the human enforced (not written elsewhere)

- The report records each decision with: the original question; the answer,
  quoted exactly; for a letter answer, the full text of the chosen option
  verbatim, plus any option it references; the options not chosen when they
  define an exclusion; the interpretation, in English, in a separate field.
- To change an existing item: propose a treatment and wait for the human. Never
  edit quoted text or an existing interpretation without validation; add a
  correction line instead.
- For every value: ask whether it is decided or provisional, never assume.
- Strictly one question per message, including in dialogs (Q95/Q96 were asked
  together by mistake; noted in D95).
- Point out workarounds and consequences as facts, then ask; never recommend on a
  business question.
- Method overrides: `grilling` (whole frontier per round, with recommendations)
  and `domain-modeling` (writes `GLOSSARY.md` inline) are overridden by
  `AGENTS.md`. `/grill-with-docs` is not in the skill list: use those two skills
  with these overrides.

## Suggested skills

- `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling`, with the
  overrides above, to resume topic 3.
- After the report becomes a relay contract: `/to-spec` (not in the skill list
  seen so far; check it exists), then `architect` in a new session.

## Git

- Not touched: `docs/inputs/` and `japandina-repo-files.zip`,
  `.claude/skills/finish-feature/SKILL.md` (human's own change, if still pending).
- No push.
