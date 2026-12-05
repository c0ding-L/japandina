---
name: finish-milestone
description: Close a finished milestone - check that all its features and tests are done (unit, Playwright e2e, browser verification), merge develop into main with --no-ff, tag the version, push main. No deployment. Run only when the user types /finish-milestone.
disable-model-invocation: true
argument-hint: "<milestone> [version, e.g. v0.2.0]"
---

# /finish-milestone

Closes one milestone (a set of features, e.g. authentication): `develop` → `main`,
version tag, push. **There is no deployment for now**: the milestone ends at the
push, in the "Prêt pour la release" state of the method. Report in the language set
in `AGENTS.md`.

Never, in this command: force-push, rewrite `main` or a tag, skip a gate, or deploy
anything.

## 1. Start from a clean develop

```text
git fetch origin --tags
git switch develop
git pull --ff-only origin develop
```

The working tree must be clean. Otherwise stop and show `git status`.

## 2. Identify the milestone

Read the milestone and its features in `docs/scope/`. If `docs/scope/` does not
exist or does not define this milestone, stop: the milestone must be written down
by `/scope` first.

## 3. Check the gates (read and run, do not fix)

List each gate as OK or MISSING, with the evidence:

1. Every feature of the milestone: spec **Accepted**, « Avancement » at
   « Développement terminé », and merged into `develop` (`git log --merges`).
2. The checklists their specs triggered (security, migration, privacy…, method
   annex B) are recorded as passed.
3. The full suite passes on `develop`: `npm test`, `npm run lint`,
   `npx tsc --noEmit`, `npm run build`, `npm run test:e2e` (Playwright, mobile and
   desktop projects).
4. A browser verification of the whole milestone on integrated `develop` exists:
   `/check verify` driven with Playwright in a real browser, report in
   `docs/reviews/<date>-<milestone>-verify.md`, no FAIL, every BLOCKED accepted by
   the user. If it is missing or older than the last merge into `develop`, stop and
   propose running it on the milestone's critical paths.
5. A `/retro` was held for the milestone. If not, ask the user to run it or to
   skip it explicitly; record the answer.

If anything is MISSING: stop, show the list and the next step. Do not go on partially.

## 4. Choose the version

Use the argument if given. Otherwise use the next minor version after the latest
`v*` tag (`v0.1.0` if there is none). Versions stay `0.x` until the public launch.

## 5. Summary

Show: milestone, features and their specs, `git log --oneline main..develop`
(count and merges), `git diff --stat main..develop`, migrations added, test and
verification results, version.

## 6. Merge, tag, push

```text
git switch main
git pull --ff-only origin main
git merge --no-ff develop -m "release: vX.Y.Z - <milestone>"
git tag -a vX.Y.Z -m "<milestone>"
git push origin main
git push origin vX.Y.Z
```

On a conflict: `git merge --abort`, show the files, wait for the user. Then bring
the release commit back into develop:

```text
git switch develop
git merge --ff-only main
git push origin develop
```

## 7. Report

Version, release commit, tag, push results, the CI run on `main` if the GitHub CLI
is available (`gh run list --branch main --limit 1`), what was not checked.
Suggest `/sync`.
