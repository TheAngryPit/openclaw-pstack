---
name: pstack-continual-learning
description: "Use when the user wants durable preferences and workspace facts mined from recent sessions into AGENTS.md or the agent's memory files, incrementally and without noisy rewrites."
user-invocable: true
disable-model-invocation: true
---

# Continual learning

Cursor's continual-learning plugin kept `AGENTS.md` current with a `stop` hook and a memory updater subagent. **Automatic triggering is not ported.** The hook counted completed turns and fired after at least 10 turns and 120 minutes with the transcript advanced. This add-on ships no runtime code, so nothing runs this skill for you. Select it at the points the hook used, such as the end of a long working session or a handoff. It applies the same advancement test and exits when no session changed since the index. A schedule, if you want one, is one you install in a scheduler you own. This skill creates none.

Mine through OpenClaw's session tools and do not sweep transcript files on disk. Scope the sources to the current workspace with `sessions_list` filtered by `workspaceDir`, and read them with `sessions_history` and `sessions_search`. Fuller's rule holds that you do not sweep unrelated private chats. The parent stays orchestration only. Resolve `judgment and prose` with `pstack_route`, spawn one updater child from the [memory updater brief](references/memory-updater-brief.md) and collect it under Fuller's bounded-wait handoff. Then read the destination diff yourself before you report, as Fuller's delegation steps require.

- **Destination.** The default is the repository's `AGENTS.md` with two sections, `## Learned User Preferences` and `## Learned Workspace Facts`. In an OpenClaw agent workspace the user may name `USER.md` for preferences and `MEMORY.md` for facts. Never write the daily `memory/` notes. Selecting this skill is the request to edit the destination. It grants no commit or push.
- **Index.** Keep the incremental index at `.audit/continual-learning-index.json`, local and uncommitted like Fuller's trails. It records each processed session key, its session id and the last message id read. An absent index means a bounded first pass over the recent sessions.
- **Signal bar.** Use the bar from Fuller's `automate-me`. A preference or correction needs two independent sessions or instances, and a lone signal is dropped. For preferences that need a skill, use `automate-me`. For lessons from one task, use `reflect`.
- **Guardrails.** Plain bullets only, at most 12 per section, no evidence tags, no secrets, one-off instructions or transient details.

Return the updater's exact `No high-signal memory updates.` when nothing qualifies. Otherwise return the files changed, the bullets added, edited and removed, and the sessions processed.
