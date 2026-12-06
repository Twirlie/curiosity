# Git policy

Status: Draft for review.

## Branches

- Use `main` as the default branch. Start each change from the latest `origin/main` and merge through a pull request.
- Keep branches short-lived and focused on one change. Use `<issue-number>-<short-description>` for tracked work, such as `42-inquiry-directive`. A small change without an issue can use a descriptive name such as `docs-fix-starter-links`.
- Update a branch when it conflicts with `main` or when upstream changes affect its verification. Preserve shared branch history. Use `--force-with-lease` only on a branch you own that nobody else is using. Keep `main` history intact.

## Issues and commits

- Use GitHub Issues for work that needs a decision, acceptance criteria, or coordination. Apply the relevant [task-type and triage labels](agents/triage-labels.md) to the issue.
- Keep each commit focused and use an imperative subject, such as `Document the inquiry directive`. Keep unrelated edits out of the branch.
- This repository is public. Check diffs for secrets, private source material, and local artifacts before pushing. Include external material only when it is cleared for publication.

## Pull requests and merges

- Open a draft pull request when you want early feedback. Mark it ready when the change is complete and you have reviewed the diff.
- Describe what changed and why, how you verified it, and any merge or rollback risks. Use `Closes #42` when merging completes the issue or `Refs #42` when the work is partial. For documentation changes, preview the Markdown and check affected links. For code changes, run the relevant tests, build, or lint checks and record any gaps.
- Merge once applicable checks pass and review feedback is resolved. Maintainers can self-merge routine, reversible changes when working solo after reviewing the diff. Seek a second reviewer for changes that are difficult to reverse or affect permissions, releases, or published data.
- Squash merge into `main` with a descriptive title, then delete the merged branch. Use a revert pull request to undo a merged change. If a revert alone cannot restore affected data, document the recovery steps before merging the revert.
- Agents follow the same branch, verification, and pull request rules. They may push a topic branch, open a pull request, or merge when the maintainer has authorized that action. The maintainer makes the final merge decision.

## Changelog and releases

- Record notable changes for users or contributors under `[Unreleased]` in [CHANGELOG.md](../CHANGELOG.md). Leave routine cleanup out of the changelog.
- When publishing a release, move its entries into a dated version section and tag the released `main` commit as `vX.Y.Z`.

## Proposed GitHub enforcement

Require pull requests for `main` and block force pushes and deletion. Require stable CI checks once they exist. Enable squash merging and automatic deletion of merged branches. Keep mandatory approval counts off while the repo has a single active maintainer.
