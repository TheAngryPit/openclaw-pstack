---
name: pstack-work-recap
description: "Use when summarizing an author’s Git work across repositories for a date range. Separate shipped changes from work still on a branch and deduplicate commits across refs."
user-invocable: true
disable-model-invocation: false
---

# Work Recap

Resolve the repository set, ref, author identities, timezone and date range. Use the user's configured Git identity when it is clear. A weekly recap defaults to the last seven days and records the actual dates. Use local Git history or the authorized Git provider when it has the relevant refs.

Select authored commits and exclude merge commits, uncommitted changes and cosmetic-only work. Read commit diffs or PR evidence when a subject alone is ambiguous. Deduplicate the same change across refs and distinguish commits on an unmerged branch from delivered changes. Use explicit repository boundaries for multi-repo recaps.

Return two to five concrete points as appropriate, with dates and evidence. For a weekly review, group work by fixes, maintenance and new capabilities where meaningful. Identify missing repos, unavailable refs or uncertain attribution. Deliver the recap in the current conversation unless the user authorizes another destination.
