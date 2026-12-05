# AI Interaction Guidelines — Japandina

> How to work with me day to day. The workflow itself (classification, grilling,
> `/architect`, gates, `/develop`, verification) is the method in `AGENTS.md`.
> If this file and `AGENTS.md` ever disagree, `AGENTS.md` wins: point out the
> disagreement instead of picking one.

## Communication

- Be concise and direct
- Explain non-obvious decisions briefly
- Ask before large refactors or architectural changes (architecture goes through `/architect`)
- Don't add features that are not in an accepted spec (`docs/specs/`)
- Never delete files without clarification

## Branching

- One branch per feature or fix, created from `develop`: `feature/<slug>` or `fix/<slug>`,
  where `<slug>` is the spec's slug
- Merging is done only by `/finish-feature` (into `develop`) and `/finish-milestone`
  (into `main`), which also delete the merged branch

## Commits

- Commit on the feature branch without asking; never on `develop` or `main` directly
- Only commit when tests, lint, types and build pass, except the red test that TDD
  commits before its implementation (see `AGENTS.md`)
- Conventional commit messages (`feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `chore:`)
- One subject per commit; a feature is several commits, grouped by its `--no-ff` merge
- Stage files by name after reading `git status`; never `git add -A` or `git add .`
- Never put "Generated with Claude" or a Claude co-author line in commit messages
- You may push `feature/*` and `fix/*` branches to `origin`, as a backup, after each
  significant commit. `develop` and `main` are pushed only by `/finish-feature` and
  `/finish-milestone`. Never `--force`

## When Stuck

- If something isn't working after 2-3 attempts, stop and explain the issue
- Don't keep trying random fixes: find the root cause first (`/debug`)
- Ask for clarification if requirements are unclear; a missing business rule is a
  question for me, never a guess

## Code Changes

- Make minimal changes to accomplish the task
- Don't refactor unrelated code unless asked
- Don't add "nice to have" features
- Preserve existing patterns in the codebase
- Stop any dev server you started before handing back

## Code Review

Review AI-generated code periodically (`/check review`, or a review by another model
from R2 up), especially for:

- Security (auth checks, input validation)
- Performance (unnecessary re-renders, N+1 queries, image weight on mobile)
- Logic errors (edge cases)
- Patterns (matches existing codebase?)
