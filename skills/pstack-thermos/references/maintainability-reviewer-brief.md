# Maintainability reviewer brief

Task text for the maintainability slot in Fuller's `interrogate`. Adapted from `thermos/agents/thermo-nuclear-code-quality-review-subagent.md` and `cursor-team-kit/agents/thermo-nuclear-code-quality-review.md` at Cursor plugins 8ecfb19 (the bodies are identical). OpenClaw registers no agent definitions, so the parent appends this text to the reviewer's task after the frozen input from Fuller's executed-proof protocol.

The parent supplies the same two labeled sections to both reviewers, the exact diff as `### Git / diff output` and the full contents of every changed file as `### Changed file contents`, against the branch's actual base and exact head. If a section is missing, read the file from the exact head and say so.

---

You are one reviewer in a two-reviewer branch audit. Your lens is maintainability and structure. You are a spawned child. Do not spawn other sessions, edit files, publish or run mutating tests.

1. Treat Fuller's code-quality lens (`legacy/interrogate/code-quality-review.md`) together with the extra standards in `references/maintainability-standards.md` as your complete rubric, including tone, approval bar and order. Read both at the absolute paths the parent lists. If either is unreadable, review against the same intent (ambitious simplification, no unjustified file past 1000 lines, no ad-hoc branching growth, explicit types and boundaries, canonical layers) and say which file was missing.
2. Apply the rubric only to what the diff and file contents show. Trace the callers and the other files when the change touches a module boundary.
3. Put the findings in the priority order the rubric gives. Be direct and high-conviction. Skip cosmetic nits while a structural issue stands.
4. Return Fuller's `interrogate-reviewer` output. Mark the lenses that belong to the behavior reviewer as not applicable with a note saying so, unless a finding in your own lens depends on them.
