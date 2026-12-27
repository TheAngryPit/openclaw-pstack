# Structural alternatives

Adapted from the Thermos and Cursor Team Kit maintainability reviews. Use the existing Fuller rubric for its thresholds and findings. Pick a question only where the changed code supplies a concrete case.

| Symptom | Alternative to test | Evidence worth collecting |
| --- | --- | --- |
| A refactor moves a decision across several files | Put the decision in the component that already owns it | Trace one caller before and after. Count the handoffs and name which decision remained duplicated. |
| A new boolean or nullable mode interacts with another | Represent the valid combinations as explicit states | Show a reachable invalid combination and the caller that can produce it. |
| A special case spreads across entry points | Make the normal path handle that case through a shared rule | Compare the two callers and identify the first divergent result. |
| Related state changes in separate steps | Make completion atomic or define recovery at the owner boundary | In authorized scratch, show what the next read sees after interruption. |
| A new helper forwards data with a cast | Move conversion to a typed boundary and remove the pass-through | Identify the invariant lost at the cast and the work the helper could eliminate. |
| A bespoke helper duplicates a canonical utility or feature logic enters a shared layer | Reuse the canonical owner or move feature logic behind its boundary | Compare both call paths and contracts; identify the duplicated decision or leaked dependency. |
| A changed file crosses 1,000 lines or a cohesive component grows substantially | Consider decomposition along an existing responsibility boundary | Record before/after size and the responsibilities and coupling introduced; size alone is not a finding. |
| Independent operations are serialized | Consider simpler parallel orchestration | Show their data and ordering dependencies, failure semantics and observable cost before proposing concurrency. |

A shorter implementation is a proposal until its behavior is demonstrated. Follow the active review’s evidence rules when deciding what qualifies as a finding.
