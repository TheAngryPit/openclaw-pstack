---
name: pstack-control-cli
description: "Use when driving or profiling a local CLI or TUI. Check startup time, interactive prompts, keyboard input, hangs, responsiveness and memory use with a real terminal."
user-invocable: true
disable-model-invocation: false
---

# Control CLI

Identify the command, host, renderer, revision and scenario from repo evidence. Prefer a scripted noninteractive invocation for simple output and exit-code checks. When interaction matters and the tool schema supports it, launch a PTY using OpenClaw `exec`, then use that session's `process` operations to read output and send input. Use a repo-owned harness if it already provides the right terminal semantics. Respect the target host and requested execution policy.

Capture the initial prompt, send one documented input, read the resulting state and repeat until the requested behavior is proved. Set a time limit and input size for each test. Keep credentials out of captured output. For profiling, record time to prompt, idle and peak memory, or another directly observed metric. Use the host's approved process inspection tool when available. Compare equivalent commands and inputs between the baseline and change.

Report exact commands, visible state transitions, exit statuses, proof paths and limits. Stop only the processes and sessions created for the check. If a PTY or profiler is unavailable, identify the missing operation and report the noninteractive evidence separately.
