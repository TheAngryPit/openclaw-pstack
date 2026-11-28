---
name: pstack-fix-merge-conflicts
description: "Use when the authorized owner of a PR branch needs its merge conflicts resolved against the actual base, validated and handed back at a new exact head."
user-invocable: true
disable-model-invocation: true
---

# Fix merge conflicts

Fuller's `babysit` names a conflict and hands it to the branch owner, and `autopilot-full` and `autopilot-stack` let that owner integrate under an exact-head lease. This skill is the owner's integration step, from Cursor Team Kit's fix-merge-conflicts. Use it only as the sole writer of the branch, with local-change authority in the task's own worktree. A babysitter or coordinator never resolves conflicts on an owner's branch. It reports the conflicting branch and the topology owner. Record the branch, its last pushed SHA and the actual base from forge data. The base is trunk for a root PR and the parent branch for a dependent one. Never retarget a base or submit a stack from here.

1. Integrate the actual base by the route the repo or owner already uses. That is a rebase unless repo policy or the user calls for a merge. Work non-interactively and keep unrelated dirty or unpublished work, with no `reset --hard`. List every conflicting file from `git status` and `git diff --name-only --diff-filter=U`, generated files included.
2. Resolve each file at the cause with the smallest correctness-first edit. Read what each side's commits set out to do before you choose, and do not take `ours` or `theirs` wholesale. Keep both sides when that is safe. Otherwise keep the variant that compiles and leaves public behavior unchanged. Regenerate a lockfile with the package manager, and never hand-edit one. Do not refactor while resolving. Search for leftover `<<<<<<<` and `>>>>>>>` markers.
3. Sweep for drift, as `babysit` does. Look for new callers on the base of code this branch moved or deleted. Changed callers or dependencies need the patch's checks on the actual integrated result, not on the old head.
4. Run compile, lint and the relevant tests on the integrated result. Report the commands and exit statuses. A failure you cannot fix inside the conflict's scope is a named blocker.
5. Stop before publishing. This skill never pushes or tags. Publishing the new head is a separate step with push authority. After a rebase it is a force update, so it needs the exact-head lease on the last pushed SHA and the approval Fuller requires. An unexplained foreign push stops you for the topology owner. If a third rebase beyond merge prep would be needed, hold and let the owner sequence the colliding work.

Return the files resolved, the notable choices, the validation result and the new local head. Tell the topology owner when dependent PRs must restack above this head. Fresh CI at the pushed head follows with `pstack-fix-ci`.
