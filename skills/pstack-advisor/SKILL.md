---
name: pstack-advisor
description: "Use when the user asks for an independent second opinion on a decision, a stuck fix or a proposed conclusion. Run repeated checkpoints only when the user asks for Advisor mode."
user-invocable: true
disable-model-invocation: true
---

# Advisor

A second opinion is a single consultation. Use repeated checkpoints only when the user explicitly asks for Advisor mode. The mode ends when disabled or when the conversation ends. This skill installs no hooks and starts no automatic work.

Use Fuller's `interrogate` for a branch review and `arena` for competing solutions. Use Advisor for a concrete question and an independent recommendation.

## When to ask

- **Decision.** Brief the advisor once you can describe the options, evidence and consequences of a consequential choice.
- **Stuck.** Consult after two unsuccessful fixes, before adding a workaround, or when the observed behavior contradicts the working explanation.
- **Completion.** In Advisor mode, check whether meaningful edits followed the last consultation. If so, include the final test results and remaining uncertainty in one last brief before claiming success.

Combine related questions. Aim for at most four consultations per task. If the user asks for a single opinion, stop after that answer.

## How to consult

1. Fill the [briefing template](references/briefing-template.md) with the smallest authorized evidence set. Remove secrets and unrelated private context. Check model, provider, cost and data permissions before sharing anything.
2. Follow Fuller's `pstack_route` with `hardest tasks`, respecting a user-selected model and the available routes. Use the [advisor brief](references/advisor-brief.md) for one read-only child. If only a same-model opinion is available, label it accurately. If the user required another model, report the gap.
3. For an in-turn consultation, use the native collector contract where supported (`collect: true` and `agents_wait` with `awaitResults: true`). Confirm a completed result. An accepted task alone is pending. A follow-up can clarify one missing piece within the original scope.
4. Check the recommendation against the evidence. Report the verdict, what it changed and any disagreement. Follow Fuller's attribution rules for routed prose. Advice grants no extra authority to act.

Keep the consultation in the conversation. Only write a local record if requested, using an agreed location and a redacted summary.
