---
name: pstack-dyl-mode
description: "Use when the user asks for Dyl Mode. Apply Dyl’s engineering principles to one Fuller task, bound review passes and draft concise feedback for each pull request."
user-invocable: true
disable-model-invocation: true
---

# Dyl Mode

Name the result the user wants. Read the installed Fuller Pstack contract and the selected route. Follow its permissions, ownership, reviewer selection and proof requirements. If the route is unavailable, name the gap and keep independently verified work.

## Implementation

- For a nontrivial change, apply `pstack-principle-the-algorithm` before editing and again when checking the result. Name the decision each principle changed.
- For a selected Figma node use `pstack-build-figma`. Read the project’s UI conventions and inspect the actual surface after the change.
- Look for an existing primitive before adding structure. Reproduce a defect, identify its cause and repeat the same check after the fix.
- When Fuller calls for an implementation delegate, add the [Dyl brief](references/dyl-agent-brief.md) to its `poteto-agent` task.

## Pull requests

- **Draft only.** Use the supplied evidence. Attribute each report to its author and revision. Keep a confirmed blocking defect separate from optional advice. Identify gaps. Never imply a new review ran.
- **Quick review.** Use Fuller’s `interrogate` with its required checks. Follow a changed caller, defaults and user-visible failures. Prefer a concrete request over a speculative redesign.
- **Deep review, when requested.** Apply the eligible `pstack-thermos` briefs to those same reviewers. Verify the real Bugbot result for that head. Name any missing reviewer, permission or result and mark deep coverage incomplete. Never substitute another opinion or start duplicate reviews.
- **Merge readiness.** Use Fuller’s `babysit` in `drive` only when asked to bring the PR to readiness. Keep its owner. Require a ready, mergeable PR without conflicts, unresolved threads or missing, pending or failed applicable checks, including advisory CI. Confirm review on the current head. Stop after four unsuccessful passes. For an unregistered required automated review, wait at most 30 minutes from the later of last push and marking ready. Respect shorter native limits. Return outstanding checks and the exact head. Only separately authorized `shipping` can land it.

On a new head, recheck the diff, findings, reviews and checks. Keep stale evidence attributed to its original revision.

After the required report, use the eligible `pstack-pr-walkthrough` § Review evidence for the paste-ready verdict. If unavailable, keep the full findings and still draft one short verdict per PR with its supplied revision, severity, attributed evidence, gaps and up to seven distinct requests. Never post or approve on the strength of a review request.

Finish with what changed, what you verified and any remaining decision. This mode ends with the task.
