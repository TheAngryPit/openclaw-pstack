---
name: pstack-thermos
description: "Use when the user requests a Thermos or two-lens branch review: one independent behavioral-risk pass and one independent maintainability pass."
user-invocable: true
disable-model-invocation: true
---

# Thermos review preset

Apply this preset inside Fuller's `interrogate` workflow. Reuse its frozen input, reviewer routing, execution proof, collection and synthesis. Give both reviewers the same authorized read-only scope, intent, exact head and diff. Assign one lens to each of the two existing reviewer slots, and append that lens's child brief to the reviewer's task with its absolute paths listed as required reads:

| Lens | Additional evidence to find | Child brief |
| --- | --- | --- |
| Behavior and security | Trace a changed caller or input to a specific breakage, trust-boundary regression, newly visible feature or broken developer workflow. Distinguish intentional changes from regressions. | [Behavior reviewer brief](references/behavior-reviewer-brief.md) |
| Maintainability | Identify a new structure or branch that demonstrably increases ownership ambiguity, maintenance burden or coordination cost. Check the real callers and propose the smallest coherent simplification, or a restructuring that deletes the complexity when one exists. | [Maintainability reviewer brief](references/maintainability-reviewer-brief.md) and the [extra standards](references/maintainability-standards.md) that Fuller's code-quality lens lacks |

Each reviewer uses Fuller's findings contract and returns evidence for both the finding and its materiality. The briefs add no severity scale and no nested spawning. Keep the lenses independent. If an assigned reviewer is unavailable, mark Thermos coverage incomplete. Collect both results through the existing workflow, deduplicate by mechanism, resolve disagreements with source evidence and present the top findings first. Return a single verdict with any evidence gaps. Review is read-only.
