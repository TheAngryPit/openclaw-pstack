---
name: pstack-pr-walkthrough
description: "Use when the user wants a local, interactive HTML walkthrough of a pull request. Group the changes by behavior and tie the review checkpoints to the exact commit."
user-invocable: true
disable-model-invocation: false
---

# PR Walkthrough

Resolve the repository, base and exact head through the authorized forge. Read the change and any authorized review context, then follow [PR walkthrough](references/pr-walkthrough.md) to create and verify the local artifact.

For opening or updating a PR, use Fuller's `opening-a-pr`. For review threads and checks, use Fuller's `babysit`. For landing, use Fuller's `shipping`. The walkthrough uses their evidence and carries the exact head.
