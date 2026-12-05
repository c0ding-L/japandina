# Handoff — 0001-foundation grilling (paused)

Date: 2026-12-05. Branch: `feature/0001-foundation` (created from `develop` at `7fa03de`).

## What this session was doing

`/grill-with-docs` (mattpocock-skills 1.3.1: `grilling` + `domain-modeling`) on
Japandina's domain and V1 scope. Classification: unknown domain → grilling,
`/to-spec`, then `/architect` in a new session.

Input: `docs/inputs/japandina-build-plan-v1.0.md`, a starting point only. Every
rule from it must be confirmed by the human before entering the report.

## Where things are

- Report: `docs/specs/0001-foundation/bilan-grilling.md`, status DRAFT.
  - Decisions D1–D41 (topic 1 + follow-ups). D8 moved to OQ2, D14 withdrawn,
    D39 reserved (Q39 unanswered). D10, D13, D33 were revised; their first
    answers are kept as "replaced".
  - Open questions OQ1–OQ9 (OQ8, OQ9 resolved by D40, D41).
  - Out of scope H1–H8 (H1 is only a candidate, pending OQ2). Deferred R1.
  - Glossary proposals (13 terms) in the report, awaiting the human's explicit
    "oui". `GLOSSARY.md` does NOT exist yet and must not be written before that "oui".
- Nothing committed in this session except this handoff and the report (see Git).

## Next step on resume

1. Re-read, and say you did: `AGENTS.md`, `docs/coding-standards.md`,
   `docs/ai-interaction.md`, the build plan, the report. No `GLOSSARY.md`, ADR or
   accepted spec exists yet.
2. Ask **Q39** again (first question of topic 2): « Quels moyens de paiement la V1
   propose-t-elle ? » — options: Wave, Orange Money, carte bancaire (Stripe per
   the build plan; provider choice is technical), virement, paiement à la
   livraison (espèces), other. Its answer resolves OQ2 and H1.
3. Rest of topic 2 (real V1 scope, build plan §4): notification channels
   (WhatsApp, SMS, email) and events, reviews and ratings, internal statistics,
   languages FR/EN, search, multi-categories, variants, seller accounts and
   dashboard, back-office, order-source tracking.
4. Topic 3 (announced but undefined rules): stock and reservation; validation of
   seller price and stock changes; "verifiable" reviews; buyer account (needed by
   D38 to recognise a restricted buyer); ordering through WhatsApp; order statuses
   (D3, D21, D29–D41 constrain them); returns and warranty (electronics warranty
   vs. D4/D18); delivery (zones, fees, 48 h); seed removal when real data depend on it.
5. Then: actors and journeys (admin vs. « gérant » — same person or two roles?;
   acheteuse vs. client), definitions, invariants, edge cases (OQ4, OQ5, OQ6, OQ7
   are queued for this), workarounds, out of scope, deferred decisions with criteria.
6. Glossary: ask "oui" on the proposals, and the French business term for
   Seller (« vendeuse », « vendeur » or neutral; the founder says « vendeur » for
   himself).
7. Finish by turning the report into the relay contract (status no longer DRAFT).

## Working rules the human enforced in this session

- One question at a time; on business questions, options without any recommendation.
- In the report, each decision carries: the original question, the answer quoted
  exactly, and for a letter answer the full chosen option text copied verbatim
  from the question (plus any option it references). Interpretation in English,
  separate field.
- Stable identifiers: `Qn` = question asked (decision source); open questions use
  `OQn` to avoid colliding with `Qn` (validated by the human). Withdrawn or moved
  items keep a line so numbering stays stable.
- A value the human leaves undecided goes to `src/config/` as PROVISIONAL; ask
  whether each value is decided or provisional, never assume. 24 h (D18, D31) and
  "first refusal" (D38) are decided.
- Show the report diff when the human asks before continuing.

## Method deviations to keep in mind

- `grilling` asks a whole frontier per round with recommendations, and
  `domain-modeling` writes `GLOSSARY.md` inline. Both overridden by `AGENTS.md`
  (one question at a time, no business recommendation, glossary only after "oui").
- No `/handoff` skill exists in this repo; this file was written by hand at the
  path `AGENTS.md` prescribes.

## Suggested skills

- `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling` — together
  they are `/grill-with-docs`; load both to resume the grilling (apply the
  overrides listed above).
- After the grilling ends and the report is a relay contract: `/to-spec`, then
  `/architect` in a new session (unknown domain, per `AGENTS.md`). `/to-spec` was
  not found among this session's skills; check it exists before relying on it.

## Git

- Untracked, not touched: `docs/inputs/` (the build plan), `japandina-repo-files.zip`.
- Uncommitted human change carried over from `main`, not touched:
  `.claude/skills/finish-feature/SKILL.md`.
- No push.
