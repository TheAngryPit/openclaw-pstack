# Thermo-nuclear maintainability standards

Adapted from `thermos/skills/thermo-nuclear-code-quality-review` and `cursor-team-kit/skills/thermo-nuclear-code-quality-review` at Cursor plugins 8ecfb19 (the two files are identical).

Fuller's code-quality lens already covers ambition about structure, the 1k-line rule, spaghetti growth, boring code, type and boundary cleanliness, canonical layers, sequential or non-atomic orchestration, the approval bar and the review tone. Apply that lens first and add only the standards below.

## Questions for every meaningful change

- Is there a code-judo move that deletes whole branches, helpers, modes or layers, so a reader holds fewer concepts?
- Did a cohesive module become more coupled, more stateful or harder to scan?
- Does the logic live in the right file and layer, or did a detail leak across a boundary into a shared path?
- Do repeated conditionals point to a missing model or helper?
- Does each abstraction earn its keep, or is it a wrapper?
- Did the diff add casts, optionality or ad-hoc object shapes that hide the real invariant?

## Flag aggressively

- A refactor that moves code around but does not reduce the number of concepts a reader must hold, or one that passes tests and leaves the code less modular.
- One-off booleans, nullable modes or flags that complicate an existing control flow.
- Narrow edge-case handling written into the middle of an already busy function.
- Copy-pasted logic where a helper or an existing canonical utility fits.
- "Temporary" branching that is likely to become permanent debt.
- Partial-update logic that can leave state half-applied.

## Preferred remedies

Delete a layer instead of polishing it. Reframe the state model so conditionals disappear instead of being centralized. Move the logic to the package or module that already owns the concept, so the feature becomes a natural extension of an existing abstraction. Turn special-case logic into a simpler default flow with fewer exceptions. Replace condition chains with a typed model or an explicit dispatcher. Separate orchestration from business logic. Collapse duplicate branches. Restructure related updates into one atomic flow.

Do not accept "maybe rename this" when the problem is structural. Do not accept a cleaner version of the same messy idea when a much simpler idea is plausible. Name the better restructuring as the suggestion, and keep the smallest coherent change as the fallback when the larger one is out of scope.

## Approval bar

Approve only when none of these holds: a structural regression, an obvious missed simplification, an unjustified file-size jump past 1000 lines, spaghetti growth from special-case branching, a hacky or magical abstraction, wrapper or cast churn that hides the design, a boundary leak or duplicated canonical helper, or a missed decomposition that would clearly help maintainability. Correct behavior alone is not enough.

## Severity and volume

Thermos has no severity scale. A presumptive blocker is a `warning` under Fuller's findings contract, and it becomes `critical` only with evidence that it also breaks behavior or an invariant. Prefer a few high-conviction findings over a long list, and skip cosmetic nits while a structural issue stands.
