---
name: pstack-dyl-mode
description: "Use Dyl Stack's engineering approach for one task in OpenClaw. Select the Fuller Pstack playbook, apply The Algorithm and verify the result."
user-invocable: true
disable-model-invocation: true
---

# Dyl Mode

Determine the user's intended result. Use the installed Fuller Pstack skill and the playbook it documents for the task. Reuse its principles, requirements, role selection and proof rules. If the base skill or a required tool is unavailable, identify the missing step and retain any independent work.

- Figma frame implementation uses `pstack-build-figma`.
- Getting an existing PR merge-ready uses `pstack-dyl-ready-pr`.
- Drafting review feedback uses `pstack-dyl-review`.
- Any non-trivial change starts and ends with `pstack-principle-the-algorithm`.
- A helper child for this mode starts from Fuller's `poteto-agent` brief with the [Dyl delegate brief](references/dyl-agent-brief.md) added to its task.

For each failure, record the mechanism that caused it and the evidence before changing behavior. For a UI change, read the repo's UI conventions before editing and inspect the real surface after implementation. For features, identify existing primitives and establish expected behavior before adding new structure. For bug fixes, prove the failure and run the same check after fixing it. For PR work, continue on the existing PR and verify the exact head. Stop or redirect promptly when the user changes direction.

Finish with what changed, the evidence, and any remaining decision. Cite each applied principle through the concrete choice it changed. Apply this mode to the task that invoked it.
