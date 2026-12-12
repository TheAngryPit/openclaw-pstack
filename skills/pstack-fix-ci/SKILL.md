---
name: pstack-fix-ci
description: "Use when the authorized branch owner needs to repair a failed PR check. Reproduce the first actionable error, fix its cause and verify the checks on the new head."
user-invocable: true
disable-model-invocation: true
---

# Fix CI as branch owner

Start with the diagnosis from Fuller’s `babysit` or read the current PR checks through the approved forge. Confirm the repository, actual base, failing head, branch owner and worktree. Only the assigned writer with permission to edit this branch can apply a fix. Otherwise return the diagnosis to the owner.

1. Match the failed job to the current head. On GitHub, when the CLI is the approved forge tool, use `gh pr checks <PR> --json name,bucket,state,workflow,link`. For a failed Actions job, read the first actionable error with `gh run view <run-id> --log-failed`. Use the linked provider for other checks. Include only relevant, redacted excerpts in reports.
2. Isolate the cause. Hand a base conflict to `pstack-fix-merge-conflicts` in the owner’s worktree. For unrelated infrastructure or a possible flake follow Fuller's retry limits. Keep unrelated failures out of the patch.
3. Reproduce the failure on the same runtime and surface. Follow `bug-fix` for the cause in this diff. Add a regression test where practical. Keep hooks, checks, gates and allowlists intact.
4. Rerun the failing command and relevant repo checks. Stage only the intended changes. If push authority is absent, give the owner the tested local result and stop. Otherwise verify the remote head is still the expected one before pushing a new commit to this PR.
5. Read the new head and all attached checks from the forge. Pending checks go back to the existing `babysit` owner or Fuller's read-only PR watch. Do not start a parallel watcher. If the same failure returns, reclassify it before another attempt. Report repeated failures instead of repeating an ineffective patch.

Return the PR, root cause, fix commits, commands and exit statuses, checks at the current head and what remains pending. Call CI green only when all required checks have passed there. Reviews and landing stay with Fuller.
