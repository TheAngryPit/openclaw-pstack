# Pstack Extras for OpenClaw

Pstack Extras adds 13 skills to [Fuller Stack's Pstack for OpenClaw](https://github.com/fuller-stack-dev/openclaw-pstack). Use them to work from Figma, check a product change, review a pull request, or prepare an OpenClaw plugin.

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

Use [the published base](https://github.com/fuller-stack-dev/openclaw-pstack/tree/2800e5107c5f90a8e7cf9736ca66d2bc93b350c7/skills/pstack/native) for operations already supplied by Fuller:

| Cursor Team Kit capability | Fuller coverage |
| --- | --- |
| Open, update or prepare a PR for review | `opening-a-pr` |
| Review and ship | `opening-a-pr`, `interrogate` and `shipping` |
| Read and triage PR review threads, diagnose CI and wait for checks | `babysit` and the read-only PR watch |
| Conflicts | `babysit` identifies the conflict and hands it to the existing branch owner. `autopilot-full` and `autopilot-stack` guide authorized branch owners through integration. |
| Maintainability review and diff cleanup | `interrogate` code-quality lens and `opening-a-pr` cleanup with `no-comments` |
| Convert chat evidence into reusable guidance | `automate-me` for personal working conventions, `reflect` for task-specific lessons and `authoring-a-skill` for approved skill changes |
| Set acceptance criteria and decide the verification verdict | `swarm`, `shipping` and `visual-parity` |

## Plugin publishing, learning, and visual briefs

| Skill | What it adds |
| --- | --- |
| `pstack-thermos` | Run independent behavior and maintainability reviews with `interrogate` |
| `pstack-plugin-submission` | Prepare, validate, and preview an OpenClaw package for ClawHub |
| `pstack-learning-path` | Plan learning milestones and adjust them after practice |
| `pstack-visual-brief` | Present evidence in chat with `visualize` or on a session dashboard |

## Provenance

Adapted from [Dylan Gattey's Dyl Stack](https://github.com/cursor/plugins/tree/8ecfb19f844b67a4bc7af7f66c366d57bc7b6d2b/dyl-stack) and [Cursor Team Kit](https://github.com/cursor/plugins/tree/8ecfb19f844b67a4bc7af7f66c366d57bc7b6d2b/cursor-team-kit) via the [TheAngrySkills mirror](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor). Additional adaptations use the Thermos, Create Plugin, Teaching and Docs Canvas sources at the same [pinned Cursor plugins revision](https://github.com/cursor/plugins/tree/8ecfb19f844b67a4bc7af7f66c366d57bc7b6d2b). The included sources are MIT-licensed. See [Dyl Stack license](LICENSE) and [Cursor source license](LICENSE.cursor-team-kit).
