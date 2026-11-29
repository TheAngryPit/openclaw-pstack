---
name: pstack-dyl-ready-pr
description: "Bring an existing PR to merge-ready with bounded Dyl review, real checks and exact-head evidence."
user-invocable: true
disable-model-invocation: true
---

# Dyl Ready PR

Resolve the existing PR, its actual base and head, the review requirements and which checks are required. Verify the current state with the repository host. For GitHub, use `gh pr view`, `gh pr diff`, and `gh pr checks`. Follow Fuller's `babysit` for conflicts, checks, and bounded waits.

1. Review the exact head using `pstack-dyl-review`. Address in-scope blockers at their cause, rerun the relevant checks, and keep the work on the existing PR. Re-review each changed tip. After four unsuccessful review passes, report unresolved blockers and the latest checks.
2. Mark a clean draft ready for review when requested by the task and permitted by the forge. For conflicts, integrate the actual base only within the user's Git authority, using `pstack-fix-merge-conflicts` when you own the branch. Recheck the resulting diff and run the relevant tests before pushing approved changes.
3. Check required CI and reviews on the current head, and use `pstack-fix-ci` to fix a failing check when you own the branch. If the repository requires an automated review, allow up to 30 minutes for it to register after the later of the push or marking ready. Use an authorized watcher if available and verify its result against the forge. Report any outstanding checks, review, conflict or ambiguity by name.

Return the exact head, status and remaining blockers. Stop at merge-ready. A merge or auto-merge requires explicit authorization in the current turn.
