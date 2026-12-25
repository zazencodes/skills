---
name: spec-writing
description: Use when writing a spec, building from one in docs/specs/, or opening or merging its PR.
---

# Spec Writing

Specs live in the repo during the build, then move to the PR. Do each step at its moment, without being asked. Load `git-commit-conventions` before committing.

## Write

Save the spec as `docs/specs/YYYY-MM-DD-<topic>-spec.md` and commit it. Commit later edits too.

## Build

When the build starts, create `<spec-file-name>-diff.md` beside the spec and commit it. Record what was changed, added or dropped compared with the spec, and why. Update and commit it as the build departs from the spec, and leave the spec itself as agreed.

## Finish

When the feature is done:

1. Bring the diff up to date, push, and open a PR with `gh`.
2. Post the full spec and the full diff as separate PR comments. Check that both posted completely.
3. `git rm` both files, commit and push.

The files must be gone from the branch before the PR is merged. If the build changes during review, update the diff comment.
