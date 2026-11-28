---
name: pstack-no-inline-imports
description: "Use when writing or reviewing TypeScript or JavaScript modules that must keep imports at the top of the file, with exhaustive switches over unions and enums."
user-invocable: true
disable-model-invocation: true
---

# No inline imports

Cursor Team Kit shipped two always-on rules for TypeScript edits. OpenClaw has no always-on rule, and this add-on runs no code, so nothing applies them for you. Select this skill when you write or review a module, or ask the repository owner to put the rule in the repo's own AGENTS.md if it should be standing.

**Exhaustive switches.** Fuller's `typescript-best-practices` already requires the rule: a switch over a discriminated union or enum ends in a `never` check, so a new variant fails compilation until it is handled. Apply that route's Exhaustiveness row and `type-system-discipline` as written. This skill adds nothing to it.

**Imports stay at the top.** Place every import at the top of the module. Do not write `import()` or `require()` inside a function body, an `import("x").Type` annotation, or an inline type on an interface field. Import types with `import type` at the top. The only exception is a strict circular-dependency reason, and it is documented at the line that needs it with the cycle it breaks. Prefer breaking the cycle at its cause by moving the shared piece into its own module.

For a review, list each inline import with its file and line from the diff. Search only the changed files for `import(`, `require(` and indented `import` statements, then confirm each hit in context. Leave a lazy `import()` that exists for code splitting or an optional dependency when the repo already uses that pattern on purpose, and name it as a repo decision instead of a defect. For an edit, hoist the import, run the project's linter and type check, and report the command and exit status.

Use Fuller's `pstack-thermos` maintainability lens or `interrogate` when the same review needs more than this rule.
