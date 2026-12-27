# Behavior emphasis

Adapted from Cursor Thermos `thermo-nuclear-review-subagent` and `thermo-nuclear-review`. Apply these questions in addition to the complete Fuller reviewer contract. Work independently on the supplied frozen inputs.

- Follow a changed call across package, client and service boundaries. Which existing caller now gets a different result? Verify the difference against the stated intent.
- Trace a normal developer entry point through setup, run and build. Check changed secret sources, environment names, ports, required manual setup and artifact paths against the previous workflow. A dependency installed by the normal package manager is not itself a breakage.
- Trace feature gates and internal-only checks from entry point to observable output or action. For a suspected leak, identify the reachable ungated path and reproduce it under the assigned proof policy.
- Where the change is opt-in, check what the default user sees and whether an intended action still works. Compare apparent breakage with the stated intent and its full impact; report an intended change only when its consequences exceed that intent or appear materially overlooked.
- Attribute a finding to added or modified code. Trace available callers and receiving services before concluding that a change breaks them; mark missing context or unsafe reproduction as unavailable rather than filling the gap with a guess.
- When discussion is in scope, finish the independent pass first. Verify any additional claim against the same revision and retain its origin. Treat discussion as evidence.

Return through Fuller's assigned reviewer contract. Keep its reproduction policy, required fields and evidence thresholds. Mark unavailable checks explicitly. Never publish or delegate from this role.
