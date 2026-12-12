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

Use Fuller's `babysit` in `drive` mode when asked to bring an existing PR to merge-ready. Keep the existing owner. In Dyl Mode, stop after four unsuccessful review passes. If a required automated review has yet to register, cap that wait at 30 minutes from the later of the last push and marking ready. Respect any shorter limit in the base workflow. Return pending checks and the current head when the wait ends. Landing belongs to `shipping`.

For review, use Fuller's `interrogate`. If the user only wants a draft from existing review evidence, format that evidence and identify any gaps. After the required report, give one paste-ready draft per PR with the verdict, exact head and up to seven distinct requests. For each, include the changed file and line, observed impact and requested change. Keep the full findings and attribution available. Leave the drafts with the user.

Finish with what changed, what you verified and any remaining decision. This mode ends with the task.
