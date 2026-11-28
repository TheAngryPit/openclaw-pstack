# Pstack Extras for OpenClaw

Pstack Extras adds 18 skills to [Fuller Stack's Pstack for OpenClaw](https://github.com/fuller-stack-dev/openclaw-pstack). Use them to work from Figma, check a product change, review a pull request, fix a failing PR as its branch owner, consult a stronger model, or prepare an OpenClaw plugin.

## Install

Install Fuller's base package first, then install Pstack Extras from ClawHub.

```sh
openclaw plugins install clawhub:@theangrypit/openclaw-pstack-extras@latest
```

In OpenClaw, select an extra by name. Use `/pstack` for Fuller's original workflows. Each extra uses the tools and permissions available in your session.

## Dyl Stack

| Skill | Purpose |
| --- | --- |
| `pstack-build-figma` | Implement a selected Figma node with visual proof |
| `pstack-dyl-mode` | Apply Dyl Stack to a task using Fuller's playbooks |
| `pstack-dyl-ready-pr` | Verify whether an existing PR is merge-ready |
| `pstack-dyl-review` | Draft actionable PR feedback |
| `pstack-principle-the-algorithm` | Apply the five-step engineering principle |

## Cursor Team Kit

| Extra | What it adds to Fuller Pstack |
| --- | --- |
| `pstack-pr-walkthrough` | Create an interactive HTML walkthrough for a specific PR commit |
| `pstack-verify-product` | Run compile checks, browser smoke tests, and UI checks |
| `pstack-control-cli` | Test prompts and measure CLI performance in a terminal |
| `pstack-work-recap` | Summarize Git work by author and date range |
| `pstack-fix-ci` | Fix failing PR checks as the branch owner, with a CI watcher child brief |
| `pstack-fix-merge-conflicts` | Resolve and validate merge conflicts as the branch owner, without pushing |
| `pstack-no-inline-imports` | Keep imports at the top of TypeScript and JavaScript modules, and point to Fuller's exhaustive-switch rule |

Use [the published base](https://github.com/fuller-stack-dev/openclaw-pstack/tree/2800e5107c5f90a8e7cf9736ca66d2bc93b350c7/skills/pstack/native) for operations already supplied by Fuller:

| Cursor Team Kit capability | Fuller coverage |
| --- | --- |
| Open, update or prepare a PR for review | `opening-a-pr` |
| Review and ship | `opening-a-pr`, `interrogate` and `shipping` |
| Read and triage PR review threads, diagnose CI and wait for checks | `babysit` and the read-only PR watch |
| Fix failing CI | `babysit` only diagnoses and hands the fix to the branch owner. `pstack-fix-ci` is the owner's fixing loop. |
| Conflicts | `babysit` identifies the conflict and hands it to the existing branch owner. `autopilot-full` and `autopilot-stack` guide authorized branch owners through integration, and `pstack-fix-merge-conflicts` is that owner's resolution step. |
| Maintainability review and diff cleanup | `interrogate` code-quality lens and `opening-a-pr` cleanup with `no-comments`. `pstack-thermos` adds the thermo-nuclear standards the lens lacks. |
| Exhaustive switches over unions and enums | `typescript-best-practices` |
| Convert chat evidence into reusable guidance | `automate-me` for personal working conventions, `reflect` for task-specific lessons and `authoring-a-skill` for approved skill changes |
| Set acceptance criteria and decide the verification verdict | `swarm`, `shipping` and `visual-parity` |

## Plugin publishing, learning, and visual briefs

| Skill | What it adds |
| --- | --- |
| `pstack-thermos` | Run independent behavior and maintainability reviews with `interrogate`, using child briefs and the thermo-nuclear maintainability standards |
| `pstack-plugin-submission` | Prepare, validate, and preview an OpenClaw package for ClawHub |
| `pstack-learning-path` | Plan learning milestones and adjust them after practice |
| `pstack-visual-brief` | Present evidence in chat with `visualize` or on a session dashboard |

## Memory and second opinions

| Skill | What it adds |
| --- | --- |
| `pstack-continual-learning` | Mine recent sessions for durable preferences and workspace facts and update `AGENTS.md` incrementally |
| `pstack-advisor` | Consult a stronger or different model at a decision, a stuck point and before a task is called done |

Automatic triggering is not ported. Cursor ran both through hooks, a `stop` hook for continual learning and edit, subagent and `stop` hooks for the advisor. This add-on ships skills only and runs no code, so nothing starts either skill. You select the skill at the points the hook fired, and each skill states the check the hook made. A schedule is one you install in a scheduler you own.

## Child briefs

OpenClaw registers no agent definitions, so Cursor subagents become briefs that a parent skill adds to a child's task. Each brief lives in the `references/` folder of the skill that hands it out.

| Brief | Handed out by | Cursor source |
| --- | --- | --- |
| Behavior and maintainability reviewers | `pstack-thermos` | `thermo-nuclear-review-subagent`, `thermo-nuclear-code-quality-review-subagent` and the Team Kit `thermo-nuclear-code-quality-review` agent |
| CI watcher | `pstack-fix-ci` | `ci-watcher` |
| Dyl delegate | `pstack-dyl-mode` | `dyl-agent` |
| Memory updater | `pstack-continual-learning` | `agents-memory-updater` |
| Advisor | `pstack-advisor` | `advisor-subagent` |

## Provenance

Adapted from [Dylan Gattey's Dyl Stack](https://github.com/cursor/plugins/tree/8ecfb19f844b67a4bc7af7f66c366d57bc7b6d2b/dyl-stack) and [Cursor Team Kit](https://github.com/cursor/plugins/tree/8ecfb19f844b67a4bc7af7f66c366d57bc7b6d2b/cursor-team-kit) via the [TheAngrySkills mirror](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor). Additional adaptations use the Thermos, Continual Learning, Advisor, Create Plugin, Teaching and Docs Canvas sources at the same [pinned Cursor plugins revision](https://github.com/cursor/plugins/tree/8ecfb19f844b67a4bc7af7f66c366d57bc7b6d2b). The included sources are MIT-licensed.

| Skill | Cursor source at 8ecfb19 | TheAngrySkills mirror at e277faa |
| --- | --- | --- |
| `pstack-no-inline-imports` | `cursor-team-kit/rules/no-inline-imports.mdc`, `typescript-exhaustive-switch.mdc` | none, because the source is a rule |
| `pstack-thermos` | `thermos/skills/*`, `thermos/agents/*`, `cursor-team-kit/skills/thermo-nuclear-code-quality-review`, `cursor-team-kit/agents/thermo-nuclear-code-quality-review.md` | [`cursor-thermos`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-thermos), [`cursor-thermo-nuclear-review`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-thermo-nuclear-review), [`cursor-thermos-thermo-nuclear-code-quality-review`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-thermos-thermo-nuclear-code-quality-review) |
| `pstack-fix-ci` | `cursor-team-kit/skills/fix-ci`, `loop-on-ci`, `cursor-team-kit/agents/ci-watcher.md` | [`cursor-fix-ci`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-fix-ci), [`cursor-loop-on-ci`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-loop-on-ci) |
| `pstack-fix-merge-conflicts` | `cursor-team-kit/skills/fix-merge-conflicts` | [`cursor-fix-merge-conflicts`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-fix-merge-conflicts) |
| `pstack-dyl-mode` delegate brief | `dyl-stack/agents/dyl-agent.md` | [`cursor-dyl-mode`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-dyl-mode) |
| `pstack-continual-learning` | `continual-learning/skills`, `agents/agents-memory-updater.md`, `hooks/continual-learning-stop.ts` | [`cursor-continual-learning`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-continual-learning) |
| `pstack-advisor` | `advisor/skills/advisor`, `agents/advisor-subagent.md`, `hooks/*` | [`cursor-advisor`](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor/cursor-advisor) |

Licenses. See [Dyl Stack license](LICENSE), [Cursor Team Kit license](LICENSE.cursor-team-kit), and the licenses of the Thermos ([LICENSE.thermos](LICENSE.thermos)), Continual Learning ([LICENSE.continual-learning](LICENSE.continual-learning)) and Advisor ([LICENSE.advisor](LICENSE.advisor)) plugins. Each source is MIT-licensed.
