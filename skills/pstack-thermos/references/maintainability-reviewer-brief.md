# Maintainability emphasis

Adapted from Cursor Thermos `thermo-nuclear-code-quality-review-subagent` and Cursor Team Kit’s `thermo-nuclear-code-quality-review`. Follow the complete Fuller reviewer contract.

Use the [structural alternatives](maintainability-standards.md) to trace a change from the caller to the component that owns the invariant. Explain the cost of the new structure using concrete paths through this diff. Where the route requires execution, test the observable consequence in assigned scratch.

For each actionable issue, name the smallest coherent repair and the simplification that would remove the whole class of error if different. Keep the latter as an optional design note when it goes beyond the assignment. Return through Fuller’s assigned reviewer contract. Never publish or delegate from this role.
