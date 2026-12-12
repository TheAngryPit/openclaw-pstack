---
name: pstack-thermos
description: "Use when a Fuller interrogate review needs Thermos questions about developer workflows, partial updates and structural simplification. Keep the existing reviewers and proof rules."
user-invocable: true
disable-model-invocation: true
---

# Thermos review preset

Use Fuller’s installed `interrogate` route for the review. Read its current contract before choosing a brief. Preserve the protocol already recorded for a review in progress. This preset adds questions to the two existing reviewers. It never replaces a required check or starts a parallel review.

Give both reviewers identical frozen inputs and the same required rubric. Add a different emphasis to each assignment.

| Reviewer | Extra material |
| --- | --- |
| A | [Behavior brief](references/behavior-reviewer-brief.md) with a focus on changed developer workflows |
| B | [Maintainability brief](references/maintainability-reviewer-brief.md) with [structural alternatives](references/maintainability-standards.md) |

On the executed-proof route, each reviewer tests independently in disposable scratch. The independent lead reruns each candidate from fresh frozen inputs. Keep the source worktree read-only. Preserve Fuller's command, artifact, hash, attribution and per-origin evidence requirements. If a required reviewer or lead cannot run, report incomplete coverage.

Return Fuller's verdict and its Intent, Findings and Dropped sections for executed reviews. Keep optional design ideas separate from proven failures. On a legacy record use the preserved format. Do not edit the change, publish a review or merge.
