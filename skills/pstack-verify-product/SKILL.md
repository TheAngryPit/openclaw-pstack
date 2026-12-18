---
name: pstack-verify-product
description: "Use when exercising a product change on a specific revision. Run the existing compiler checks, browser smoke tests or interactive UI checks and capture the observed results."
user-invocable: true
disable-model-invocation: false
---

# Verify product behavior

Use Fuller's `swarm` or `shipping` for independent acceptance and its `visual-parity` for a visual comparison. This skill supplies concrete control steps for an existing project surface.

- **Compile and type checks.** Find the project's actual command and locked toolchain. Run the smallest supported check on the target revision through approved OpenClaw `exec`, and collect its output with `process` if needed. Record command, revision, exit status and the first actionable file/line diagnostics. Separate setup failures from compiler errors.
- **Browser smoke suite.** Use the existing runner and application entry point. For Playwright, start with the nearest existing smoke case. Retain trace and screenshots on failure and verify the affected suite after any authorized repair.
- **Direct UI control.** Use the available OpenClaw browser with the chosen authorized profile. Get a fresh snapshot before acting on refs. Record viewport, theme, state and screenshot paths. For a native application, use an approved desktop or node tool when that surface is available. Use the same state on the comparison revision.

Give the verifier your observations and the paths to the evidence. If the requested surface is unavailable, report that gap so the owning playbook can record an inconclusive result.
