# Handoff — 0001-foundation grilling (closed, awaiting diff validation)

Date: 2026-12-05. Branch: `feature/0001-foundation`. Previous handoff:
`docs/handoff/2026-12-05-0001-foundation-grilling-topic-3a.md`.

## Where things are

- The report is the source of truth: `docs/specs/0001-foundation/bilan-grilling.md`.
  Read it whole; this file does not repeat its content. Its header now says
  "Relay contract — grilling complete" and lists the next numbers (Q152, D152,
  OQ23, H20, R4).
- Last session (topic 3c) added: the reopening criterion of R3 (Q138), sample
  data removal as an in-app admin action (D139–D142), actors (D143–D149: one admin
  role held by several people with a per-action trail; admin and seller roles
  exclusive per account, the founder holding two accounts; « client » / « cliente »
  is the business term for the buyer; order vs. delivery), the Seller term
  (D150), and the glossary approval (Q151).
- `GLOSSARY.md` was written at the repo root after the human's « oui » to Q151
  (28 terms).
- Final review done: 22 stale references are corrected by
  "Update after the final review" lines, original interpretations untouched;
  DRAFT removed from the status.

## Pending — do this first

- **Nothing is committed.** `git status`: `docs/specs/0001-foundation/bilan-grilling.md`
  modified, `GLOSSARY.md` untracked. The human was asked to validate the final
  review diff (and the status change from DRAFT to relay contract) and did not
  answer before running `/handoff`. Ask for that validation once; on « oui »,
  commit the two files one by one on `feature/0001-foundation`
  (e.g. `docs: close 0001-foundation grilling report` and
  `docs: add GLOSSARY.md`). If the human changes something, edit, show the diff,
  then commit.
- Two points flagged to the human, not yet acknowledged: the two-line intro of
  `GLOSSARY.md` was written by the agent (not in the approved list); OQ22 (how
  long the admin action trail is kept, who reads it) is new and non-blocking.

## Next step after the commit

R3 / unknown domain route (AGENTS.md): `/to-spec` from the relay contract, then
`/architect` in a **new** session. `/to-spec` was not found in the skill list
(neither `.claude/skills/` nor the plugin list seen): check it exists before
relying on it, and ask the human how to proceed if it does not.

## Working rules the human enforced (still apply)

See the previous handoff, section "Working rules the human enforced". In short:
one question per message; quote answers and chosen options verbatim, options
copied exactly from the question as displayed; never edit an existing quote or
interpretation, add a correction line; ask decided vs. provisional for every
value; no recommendation on business questions.

Note: this handoff is written in `docs/handoff/` as `AGENTS.md` requires, not in
the OS temp directory the `handoff` skill suggests (AGENTS.md wins).

## Suggested skills

- None needed to finish the commit.
- Then `/to-spec` (if it exists) and `architect` (new session).
- `mattpocock-skills:domain-modeling` only if a glossary term changes (writing
  `GLOSSARY.md` still needs the human's explicit « oui »).

## Git

- Not touched: `docs/inputs/`, `japandina-repo-files.zip`.
- No push.
