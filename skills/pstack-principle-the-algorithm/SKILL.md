---
name: pstack-principle-the-algorithm
description: "Use when applying Dylan Gattey’s five-step engineering principle. Question requirements, remove unnecessary work and simplify the remaining steps before optimizing or automating."
user-invocable: true
disable-model-invocation: true
---

# The Algorithm

Start with the requested outcome, its owner and the evidence for each requirement. Work through these steps in order.

1. Question the requirement. Find who owns it and what would fail without it. Bring unresolved changes to scope or authority to that owner.
2. Delete avoidable parts and steps. Check their callers and the behavior users depend on before removing them.
3. Optimize what remains. Simplify the most expensive or duplicated part after the earlier steps.
4. Accelerate the remaining work. Follow a real change through edit, build, verification and review to find where it waits.
5. Automate only a stable, repeated step with a measurable cost and a verifiable result.

Repeat the sequence on the result. Report the requirement you questioned, who owns it, what you could remove and the evidence that the outcome still holds.
