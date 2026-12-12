---
name: pstack-fix-merge-conflicts
description: "Use when the assigned branch owner needs to resolve conflicts against a PR’s actual base. Preserve both sides’ intended behavior, test the integrated result and stop before pushing."
user-invocable: true
disable-model-invocation: true
---

# Fix merge conflicts

Start from Fuller’s `babysit` handoff. Confirm you are the sole authorized writer of this branch. Record the worktree, remote head and actual base. For a dependent PR the base is its parent branch. Leave the stack order and publication to the existing owner.

1. Follow the repository’s authorized integration method. Check for unrelated edits, unpublished commits and any operation already in progress. Stop if ownership is unclear or starting would overwrite work. Use `git status` and `git diff --name-only --diff-filter=U` to identify every conflicted path, including generated files.
2. Trace the behavior each side introduced. Preserve both where compatible. If the two intents conflict, name the precise decision required and keep the affected path unresolved. Regenerate lockfiles with the repository’s package manager. Confirm that no unmerged entries or conflict markers remain.
3. Sweep for drift, as `babysit` does. Look for new callers on the base of code this branch moved or deleted. Changed callers or dependencies need the patch's checks on the actual integrated result, not on the old head.
4. Run compile, lint and the relevant tests on the integrated result. Report the commands and exit statuses. A failure you cannot fix inside the conflict's scope is a named blocker.
5. Before handing back, read the resulting local head and compare it with the intended base. A rebase may have rewritten commit IDs. Record the original remote head for the owner's lease check.

Return the resolved files, decisions, test results and local head. Report any dependent branches that need restacking. Stop before pushing, tagging or merging the PR. After an authorized push, the owner can use `pstack-fix-ci` for a failed check.
