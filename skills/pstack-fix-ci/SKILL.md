---
name: pstack-fix-ci
description: "Use when the authorized owner of a PR branch wants failing PR checks diagnosed, fixed at their cause, pushed and re-checked until the required checks are green at the exact head."
user-invocable: true
disable-model-invocation: true
---

# Fix CI

Fuller's `babysit` diagnoses CI and hands the fix to the branch owner. This skill is that owner's fixing loop, covering Cursor Team Kit's fix-ci and loop-on-ci. It runs only when you are the sole writer of the PR branch and the task grants local-change authority, plus `pr` authority to push the task PR. A coordinator, a babysitter or another lane never pushes onto an owner's branch. Send them the diagnosis with `sessions_send` and stop. Resolve the forge once, then record the PR, its actual base and the exact head.

1. Read all attached checks with the forge tool, or `gh pr checks --json name,bucket,state,workflow,link` through approved exec. This list is the source of truth, because `gh run list` covers only GitHub Actions. Read it before waiting. For pending checks plan a CI watcher child from the [ci-watcher brief](references/ci-watcher-brief.md), spawn it as an announcing child and collect it under Fuller's bounded-wait handoff. Do not poll or sleep in this session, and hand off when the wait ends with the child pending. Unattended continuation stays BLOCKED.
2. Classify each failure before you change code, as `babysit` does. A plausible flake or infrastructure failure earns at most one authorized fresh build, reported as flake evidence. The same failure twice means reclassify and read the child logs. A failure outside the diff, such as a stale base or a failure already fixed on trunk, is not fixed in this PR. Integrate the actual base with `pstack-fix-merge-conflicts` when you own the branch, otherwise report the needed rebase to its owner. Only a failure in the diff's own code gets a fix commit.
3. Take one failure cause at a time, starting with the first actionable error. Reproduce the failing command locally on the same surface, find the mechanism with Fuller's `bug-fix` steps and fix it there with the smallest safe change. Use a red-first test when a cheap local one exists. Do not use `--no-verify`, skip or weaken a check, or loosen a gate or allowlist. Fuller's `autopilot-full` needs verifier proof and a countersign for those.
4. Before each push run the failing check's own command and the applicable repo checks on the committed head. Stage scoped files and keep hooks on. Push a new commit to the task PR only. A force update after a rebase needs the exact-head lease on your last pushed SHA and the approval Fuller requires. Read back the pushed head, then read the whole check set again at that head, because the set can change after a push.
5. Repeat from step 1. If the same failure returns at the next head, stop, reclassify it and report instead of trying a third fix of the same shape.

Stop when the required checks are green at the exact head. Merge and auto-merge belong to `shipping`, review threads to `babysit`. Return the PR URL, the primary failing check and its root error, each fix in order with its commit, any flake evidence, the check status at the exact head and the next owner action.
