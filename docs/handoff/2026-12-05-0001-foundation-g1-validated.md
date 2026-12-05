# Handoff — 0001-foundation: critical review processed, G1 validated

Date: 2026-12-05. Branch: `feature/0001-foundation`. Previous handoff:
`docs/handoff/2026-12-05-0001-foundation-grilling-closed.md` (superseded on the
points below).

## Where things are

- The report is the source of truth: `docs/specs/0001-foundation/bilan-grilling.md`.
  Read it whole; this file does not repeat its content. Its header carries the
  G1 lines (all 34 [HUMAIN] decisions signed by the human) and the next numbers
  (Q165, D166, OQ23, H20, R4).
- This session added, in the report:
  - "Critical review follow-ups" (D152–D160): answers to the reviewer's points
    triaged by the human, plus the deduced lines D158a–c, D159, D160. The
    reviewer's R3 point was not asked (Q138 already sets its criterion).
  - "Cancellation review" (D161–D165): eleven order cancellation cases; the
    eleventh (picked up, not delivered, for a reason not coming from the
    customer) comes from D163; D164 [HUMAIN] puts the loss on the seller;
    D165 applies the resellable check (D65) to items coming back after it.
    From here `Dn` no longer matches `Qn` (a note in the report says so).
  - "Update after the critical review" / "Update after the cancellation review"
    lines under the existing decisions they touch; no quote or interpretation
    was edited.
- `GLOSSARY.md`: committed; the "Cancellation" definition was widened after
  the human's « oui » (Q161).
- G1 gate run: mechanical checks reported to the human; all OK except the
  remarks below. G1 lines are in the report header.
- Everything is committed (last commit `d9262e0`). Nothing pushed.

## Next step

R3 / unknown-domain route (`AGENTS.md`): the human runs `/to-spec` (skill
`mattpocock-skills:to-spec`; it exists but is user-invocable only, the agent
cannot call it), then `/architect` in a **new** session.

## Non-blocking points still open

- OQ22 (business): how long the admin action trail (D144) is kept, who reads it.
  It does not fit "only technical and external" open questions; the human
  accepted G1 with it open.
- The two-line intro of `GLOSSARY.md` was written by the agent, outside the
  approved term list; never acknowledged by the human.
- The 28 approved glossary terms cannot be checked mechanically against the
  list shown at Q151 (that list lives only in a past conversation).
- The admin cancelling an online-paid order for a reason not coming from
  Japandina is, per D161, not a cancellation case; nothing else covers it.

## Working rules the human enforced (still apply)

See `docs/handoff/2026-12-05-0001-foundation-grilling-topic-3a.md`, section
"Working rules the human enforced". Also: show the diff before any change to
the report during a gate; the human signs [HUMAIN] decisions in a French table
(id, question, quoted answer, one-sentence interpretation); any new [HUMAIN]
decision after G1 needs its own signature line.

Note: this handoff is in `docs/handoff/` as `AGENTS.md` requires, not in the OS
temp directory the `handoff` skill asks for (`AGENTS.md` wins).

## Suggested skills

- `mattpocock-skills:to-spec` (run by the human) to write
  `docs/specs/0001-foundation/index.md` from the report.
- `architect`, in a new session, after `/to-spec`.
- `mattpocock-skills:grilling` + `mattpocock-skills:domain-modeling` (what
  `/grill-with-docs` calls) only if a review changes a business rule or a
  glossary term; `GLOSSARY.md` still needs the human's explicit « oui ».

## Git

- Not touched: `docs/inputs/`, `japandina-repo-files.zip`.
- No push.
