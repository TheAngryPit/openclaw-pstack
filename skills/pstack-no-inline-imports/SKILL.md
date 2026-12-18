---
name: pstack-no-inline-imports
description: "Use when reviewing or editing JavaScript and TypeScript imports. Keep static dependencies at module scope while preserving deliberate lazy loading and avoiding runtime cycles."
user-invocable: true
disable-model-invocation: false
---

# No inline imports

Check the changed modules for `import(`, `require(` and nested imports. Inspect each hit in context, including type annotations and interface fields. Ignore string literals, examples and generated output.

Move static dependencies to the module header. Use `import type` for type-only dependencies. If moving an import would introduce a cycle, first try moving the shared dependency to its owning module. If the cycle is unavoidable, document the specific dependency at the exception.

Check load timing before changing a dynamic import. Turning an optional dependency into a mandatory one or pulling a lazy chunk into startup changes the product. Flag those cases for a decision under the repository’s loading policy.

For a review, return the file, line, impact and proposed change for each hit that needs work. For an edit, run the project’s linter and type check, plus a loading or bundling check when relevant. Report the observed results. Use Fuller’s `typescript-best-practices` for exhaustive switches.
