---
name: pstack-pr-walkthrough
description: "Explain a change at a pinned revision, including a short paste-ready PR verdict from supplied reports or a two-angle behavior and maintainability assessment. Create a local interactive HTML walkthrough only when requested."
user-invocable: true
disable-model-invocation: false
---

# PR Walkthrough

## Review evidence

Work from the supplied material for a draft, example or plan. No HTML, forge access, new review or delegation for those requests. Separate demonstrated failures from proposed tests. Identify unavailable evidence. Never publish a draft.

- **Paste-ready verdict.** One self-contained block per PR, even for a short request. Lead with the PR identifier, exact supplied revision and 🔴 for a blocker, 🟡 for changes, 🟢 for clear or optional polish only, or “incomplete” if undecidable. Keep a confirmed harmful failure blocking even alongside nits. Merge identical findings and credit all reporters. Give at most seven distinct requests with file and line where known, impact and action. Preserve every blocker in the full report. Never apply another revision’s verdict.
- **Two-angle brief.** Freeze one revision for both perspectives. For behavior, compare the same existing caller before and after, including omitted options and a permitted action through a second entry point. For structure, locate who owns the invariant, reason through an interruption between effects and progress recording, then predict the retry result. Specify a disconfirming result for each concern. Report structural advice separately from demonstrated defects. A plan authorizes no execution.

## Interactive HTML, only on request

Resolve the repository, base and exact head through the authorized forge. Read the change and any authorized review context, then follow [PR walkthrough](references/pr-walkthrough.md) to create and verify the local artifact.

For opening or updating a PR, use Fuller's `opening-a-pr`. For review threads and checks, use Fuller's `babysit`. For landing, use Fuller's `shipping`. The walkthrough uses their evidence and carries the exact head.
