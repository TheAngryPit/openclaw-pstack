---
name: pstack-build-figma
description: "Implement a specific Figma design node using the project's UI primitives and compare the rendered result to the Figma screenshot."
user-invocable: true
disable-model-invocation: true
---

# Build Figma

Resolve the file or branch key and node ID from the design link. Ask for the frame or node if the link only identifies a file.

1. Discover the connected Figma tools and read their actual input schemas. Obtain the node's design context and screenshot before editing product UI. When a frame is too large, inspect implementable child nodes. Keep authorized assets and screenshots in the workspace.
2. Record the target source files, route, viewport, theme and way to exercise the UI. Inspect the repo's existing components, tokens and styling conventions. Write an intake note mapping visible nodes to components and measured values to existing tokens or exact local values. Explain any genuinely new primitive.
3. Implement with the repo's components and styling system. Keep generated Figma code as design evidence. Use the supplied brand assets and keep unrelated component defaults intact.
4. Capture the running UI with an available browser or desktop tool at the same viewport, theme and state as the reference. Compare structure, spacing, dimensions, typography, color, assets and relevant interactions. Fix differences and recapture.

Return the intake, reference and actual capture paths, and any remaining mismatch. If Figma access, local rendering or the visual comparison is blocked, name the missing capability and label the visual proof incomplete.

Use `pstack-verify-product` for shared evidence capture and smoke tests. The Figma intake and matching reference capture stay part of this workflow.
