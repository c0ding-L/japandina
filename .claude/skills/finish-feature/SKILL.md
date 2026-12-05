---
name: finish-feature
description: Close the current feature or fix branch - check the done criteria, merge it into develop with --no-ff, push develop. Run only when the user types /finish-feature.
disable-model-invocation: true
argument-hint: "[spec number or slug, optional]"
---

# /finish-feature

Closes one feature: `feature/<slug>` or `fix/<slug>` → `develop`, then pushes
`develop`. This is the "Développement terminé" state of the method (gate G5).
Report in the language set in `AGENTS.md`.

Never, in this command: push to `main`, force-push, rebase a pushed branch,
skip a gate, or run `git add -A` / `git add .`.

## 1. Identify the feature

- The current branch must match `feature/*` or `fix/*`. Otherwise stop.
- Find its spec: from the argument if given, otherwise the `docs/specs/NNNN-slug/`
  whose slug matches the branch name. If several match, ask.
- No spec: allowed only for light-lane work (R0/R1: tooling, config, wording).
  Ask the user to confirm the R0/R1 classification; then gates 1 to 4 below do
  not apply, gate 5 does, and the merge message says `(R0)` or `(R1)` instead of
  the spec slug. Anything else without a spec: stop.

## 2. Check the gates (read and run, do not fix)

List each gate as OK or MISSING, with the evidence (file, line, command output):

1. The spec status is **Accepted**.
2. No spec "Assumed" linked to it is still unratified.
3. The latest verify report `docs/reviews/*-<slug>-verify.md` exists and has no
   FAIL. Each BLOCKED carries the user's explicit acceptance; if one does not,
   ask the user now and record the answer in the report.
4. The spec's « Avancement » line reflects the build (regularisation done).
5. These commands pass: `npm test`, `npm run lint`, `npx tsc --noEmit`,
   `npm run build`.

If anything is MISSING: stop, show the list and the next step that would fix it
(`/check verify`, `/architect` regularisation, `/debug`…). Do not go on partially.

## 3. Commit what is left

The feature's commits were made during development; this step commits what remains
(usually the regularised spec and the verify report).

- Run `git status` and show it. A file outside the feature's scope: ask before
  staging it. A file that looks like a secret or local data (`.env*`, `*.db`,
  `backups/`): never stage it.
- Stage files by name. Conventional Commits (`feat:`, `fix:`, `test:`,
  `refactor:`, `docs:`, `chore:`). Show the message before committing.
- No "Generated with Claude" and no Claude co-author line in the messages.

## 4. Merge into develop

```text
git fetch origin
git switch develop
git pull --ff-only origin develop
git merge --no-ff <branch> -m "merge: <branch> (<NNNN-slug>)"
```

- If `pull --ff-only` fails, stop: `develop` has diverged, the user decides.
- On a merge conflict: run `git merge --abort`, list the conflicting files and
  what each side changed, propose a resolution, and wait for the user's go.
  Never resolve a conflict alone.

## 5. Check develop, then push

- Run again: `npm test`, `npm run lint`, `npx tsc --noEmit`, `npm run build`.
- If anything is red: do not push. Report, propose `/debug`, and ask before undoing
  the local merge.
- `git push origin develop`.

## 6. Clean up

- `git branch -d <branch>` (refuses an unmerged branch: never use `-D` here).
- If the branch exists on `origin` and is fully merged, `git push origin --delete <branch>`.

## 7. Report

Merge commit, push result, the CI run on `develop` if the GitHub CLI is available
(`gh run list --branch develop --limit 1`), branches deleted, anything not checked.
Suggest `/sync` if the project context changed.
