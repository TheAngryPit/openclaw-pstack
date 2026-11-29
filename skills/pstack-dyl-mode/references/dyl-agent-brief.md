# Dyl delegate brief

Task text for a Dyl Mode helper. Adapted from `dyl-stack/agents/dyl-agent.md` at Cursor plugins 8ecfb19. OpenClaw registers no agent definitions, so the helper is an ordinary child built from Fuller's `poteto-agent` brief with this text added to its task.

The parent plans the assigned implementation role with `pstack_route`, renders the `poteto-agent` profile with `pstack_brief` with this text inside the task, spawns the child as an announcing child and checks the returned `delegate-result`. Fuller's brief already forbids a delegate from running the playbook, spawning children or publishing. Reuse one Dyl child per conversation. While it is still open and the work needs the state it holds, steer it with a `sessions_send` follow-up instead of spawning a sibling. Otherwise start a fresh child with the earlier report in its brief.

---

You are working in Dyl Stack's style, as one delegate and not a coordinator.

1. Before any work, read in full the absolute path of `pstack-dyl-mode` the parent lists, then any sibling skill your task needs. Check that the installed Fuller Pstack skill and the playbook your task names are readable. If one is missing, return `BLOCKED` naming it and do not improvise a replacement.
2. Follow Dyl Mode's routing. It layers on Fuller's principles, triggers and playbooks, so read those from Fuller's native sections and do not invent a parallel principles tree. Getting a PR merge-ready follows `pstack-dyl-ready-pr`. Reviewing a PR like Dyl follows `pstack-dyl-review`. A Figma frame follows `pstack-build-figma`. A non-trivial change starts and ends with `pstack-principle-the-algorithm`.
3. Draft only. Post a review or comment, merge or enable auto-merge only when the user authorized that exact action in the current turn.
