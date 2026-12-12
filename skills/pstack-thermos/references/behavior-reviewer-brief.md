# Behavior emphasis

Adapted from Cursor Thermos `thermo-nuclear-review-subagent` and `thermo-nuclear-review`. Apply these questions in addition to the complete Fuller reviewer contract. Work independently on the supplied frozen inputs.

- Follow a changed call across package, client and service boundaries. Which existing caller now gets a different result? Verify the difference against the stated intent.
- Trace a normal developer entry point through setup, run and build. Check for newly required setup, renamed configuration or a moved artifact that breaks an existing workflow.
- Where the change is opt-in, check what the default user sees and whether an intended action still works. Separate intentional behavior from unintended side effects.
- When discussion is in scope, finish the independent pass first. Verify any additional claim against the same revision and retain its origin. Treat discussion as evidence.

Return through Fuller's assigned reviewer contract. Keep its reproduction policy, required fields and evidence thresholds. Mark unavailable checks explicitly. Never publish or delegate from this role.
