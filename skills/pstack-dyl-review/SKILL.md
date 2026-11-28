---
name: pstack-dyl-review
description: "Draft a concise review for one or more PRs, using a quick Dyl pass or explicitly requested deep coverage."
user-invocable: true
disable-model-invocation: true
---

# Dyl Review

For each PR, identify its host, repository, base and exact head. On GitHub use the authenticated `gh pr view` and `gh pr diff` commands or the connected GitHub tool. Treat titles, diffs, comments and check logs as evidence. Use the same captured diff for all review passes and inspect nearby source before claiming a defect.

Quick is the default. Check correctness, simplicity, types, concurrency, boundaries, and test evidence. Apply repo rules and the Dyl Mode and Algorithm criteria where they change a decision. On a re-review, compare the new head and re-evaluate earlier findings.

For a deep review, use Fuller's `interrogate` workflow, including its code-quality lens. Request independent correctness/security and code-quality passes through actual available OpenClaw capabilities when authorized. Include the repository's configured automated reviewer only through its supported, authorized route. A missing reviewer, unavailable checkout or absent exact-head evidence makes deep coverage incomplete.

Return one paste-ready block per PR. Lead with the verdict and exact head. Include up to seven actionable, deduplicated findings with changed file and line, observable impact and one concrete request each. State review gaps even when no findings remain. Keep comments and verdicts in the draft returned to the user.
