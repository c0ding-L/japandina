# Handoff — 0001-foundation: ready for /to-spec

Date: 2026-12-05. Branch: `feature/0001-foundation`. Previous handoff:
`docs/handoff/2026-12-05-0001-foundation-g1-validated.md` — read it first; it
is still accurate, this file only adds what changed after it.

## What changed since the previous handoff

- Git rule changed (commit `5f94afb`): `feature/*` and `fix/*` branches may be
  pushed to `origin` as a backup after each significant commit; `develop` and
  `main` are pushed only by `/finish-feature` and `/finish-milestone`; never
  `--force`. See `AGENTS.md` (section Git) and `docs/ai-interaction.md`
  (section Commits; written in English per the language rules).
- `feature/0001-foundation` now exists on `origin` and tracks
  `origin/feature/0001-foundation`. No pull request opened.

## Where things are

- Report: `docs/specs/0001-foundation/bilan-grilling.md` (G1 validated, every
  [HUMAIN] decision signed; next numbers Q165, D166, OQ23, H20, R4).
- Glossary: `GLOSSARY.md`.
- Working tree clean after this handoff's commit.

## Next step

The human runs `/to-spec` (user-invocable only; the agent cannot call it) to
write `docs/specs/0001-foundation/index.md`, then `/architect` in a **new**
session (R3 / unknown-domain route, `AGENTS.md`). Before planning, read
`GLOSSARY.md`, the report and any accepted spec, and say which and why.

Non-blocking points still open: see the previous handoff, section
"Non-blocking points still open".

## Suggested skills

- `mattpocock-skills:to-spec` (run by the human).
- `architect`, in a new session, after `/to-spec`.
- `mattpocock-skills:grilling` + `mattpocock-skills:domain-modeling` only if a
  business rule or glossary term must change (`GLOSSARY.md` needs the human's
  explicit « oui »).

Note: written in `docs/handoff/` as `AGENTS.md` requires, not in the OS temp
directory the `handoff` skill asks for (`AGENTS.md` wins).
