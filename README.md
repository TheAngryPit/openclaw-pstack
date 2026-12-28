# Pstack Extras for OpenClaw

Pstack Extras adds 18 skills to [Fuller Stack’s Pstack](https://github.com/fuller-stack-dev/openclaw-pstack). Use them when you have a Figma frame to implement, a failing check to fix on your own branch, or a PR to explain to someone who wants to see what changed.

## What the agent can choose

Ask for a Figma implementation, CLI check, learning plan, import review, PR walkthrough, product verification, visual brief or work recap in ordinary language. The agent can select those eight skills when they are eligible. You can still choose any of the eighteen by name.

No Prose, Reframe, advisor, continual learning, Dyl mode, CI repair, merge conflict repair, plugin submission, The Algorithm and Thermos remain manual. Selecting a skill grants no permission to push, publish or change accounts.

## Install

Install [Fuller’s base](https://clawhub.ai/fuller-stack-dev/plugins/openclaw-pstack) first if you don’t already have it. Then install [Pstack Extras](https://clawhub.ai/theangrypit/plugins/openclaw-pstack-extras).

```sh
openclaw plugins install clawhub:@fuller-stack-dev/openclaw-pstack@1.3.0
openclaw plugins install clawhub:@theangrypit/openclaw-pstack-extras@0.6.0
```

Review any capability prompt before accepting it. Follow the installer’s reload instructions. Start a new session after the update. You can also check discovery with `openclaw skills info pstack-pr-walkthrough`.

For example, ask “Show me what changed in PR 42. Group mechanical edits together and keep the walkthrough local.”

Extras ships instructions and reference files. It registers no runtime tools, agents, hooks, scheduled jobs or model providers. Each workflow uses the tools and permissions of your session.

## Where to start

| You want to… | Select | What you get |
| --- | --- | --- |
| Audit agent instructions | `pstack-no-prose` | Tested replacements and, when authorized, blinded comparisons using Fuller’s Eval |
| Learn the vocabulary for a problem | `pstack-reframe` | Ranked terms, checked sources and a rewritten brief |
| Build a selected Figma node | `pstack-build-figma` | A mapping to existing components and captures ready for Fuller’s visual comparison |
| Work in Dylan Gattey’s style | `pstack-dyl-mode` | Dyl’s engineering checks, bounded review passes and a short draft for each PR |
| Simplify a design before automating it | `pstack-principle-the-algorithm` | A five-step pass before implementation and again before delivery |
| Test a running product | `pstack-verify-product` | Compile results, smoke tests and evidence from the UI |
| Exercise a CLI or TUI | `pstack-control-cli` | A terminal interaction with observed prompts, timings and exit status |
| Keep imports at module scope | `pstack-no-inline-imports` | A check for inline imports and changes to load timing |
| Explain a PR | `pstack-pr-walkthrough` | A verdict or reviewer brief tied to one commit, with local HTML on request |
| Fix a failing check you own | `pstack-fix-ci` | A reproduction, a scoped repair and a check of the new head |
| Resolve conflicts on your branch | `pstack-fix-merge-conflicts` | A tested local integration with no push |
| Add Thermos to a review | `pstack-thermos` | Extra questions for Fuller’s existing reviewers about developer workflows and structural alternatives |
| Prepare an OpenClaw plugin | `pstack-plugin-submission` | A package audit, isolated install checklist and ClawHub preview |
| Get a second opinion | `pstack-advisor` | One independent recommendation or requested checkpoints during the conversation |
| Review recurring preferences | `pstack-continual-learning` | A proposed update based on permitted session history, with optional incremental tracking |
| Plan practice and review progress | `pstack-learning-path` | Milestones, exercises and an updated plan after practice |
| Summarize delivered work | `pstack-work-recap` | A Git recap by author, repository and date range |
| Present technical evidence | `pstack-visual-brief` | An inline visualization or a requested session dashboard where supported |

## Reports and reviews

“Check whether we can triage incoming reports and reproduce them without turning anything on.” Use Fuller’s **Benny** readiness check in `pstack/native/automation/benny.md`. It distinguishes manual investigation from recurring intake. For optional events, locate `skills/pstack/scripts/automation.mjs` from the installed Fuller plugin root or `scripts/automation.mjs` from the directory containing its native `pstack/SKILL.md`. Run `benny-check` before `benny-plan` with the authorized configuration and observed capabilities for each phase. A valid triage configuration can still lack reproduction tools. Both plans must remain disabled and have delivery set to `none`. Preparing a plan grants no access and starts no watcher.

For a short PR draft from existing comments or a two-angle review plan, ask in ordinary language. The PR walkthrough guide supplies the evidence format without generating HTML. A deep Dyl review checks for a current Bugbot result and uses Thermos with Fuller’s existing reviewers. A missing result leaves the review incomplete.

## Already using Extras?

For an existing PR, use Fuller’s `babysit` to get it ready and `interrogate` to review it. These replace the old Dyl Ready PR and Dyl Review entries. Dyl Mode still gives you the concise draft format and review limits. Fuller also owns the read-only PR watch, exhaustive TypeScript switches and `shipping`.

A pending check stays with the existing watcher. When it fails, the assigned branch owner can select `pstack-fix-ci`. A merge still needs its own authorization.

## Sources

The [Fuller 1.3.0 workflows](https://github.com/fuller-stack-dev/openclaw-pstack/tree/2800e5107c5f90a8e7cf9736ca66d2bc93b350c7/skills/pstack/native) define routing, ownership and proof. This independent add-on adapts [Cursor plugins](https://github.com/cursor/plugins/tree/c6a1d764ee9eb0308ee099e17c04e566c76128b9) through [TheAngrySkills](https://github.com/TheAngryPit/TheAngrySkills/tree/e277faaaecfa3e52a4af336d53d14874cdabad65/skills/mirrors-cursor).

| Original | What we adapted |
| --- | --- |
| Lauren Tan’s [Pstack](https://github.com/cursor/plugins/tree/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack/skills) ([MIT](LICENSE.pstack)) | No Prose and Reframe until Fuller provides native routes |
| Dylan Gattey’s [Dyl Stack](https://github.com/cursor/plugins/tree/c6a1d764ee9eb0308ee099e17c04e566c76128b9/dyl-stack) | Figma, Dyl Mode, delegate brief, PR draft format and The Algorithm |
| [Cursor Team Kit](https://github.com/cursor/plugins/tree/c6a1d764ee9eb0308ee099e17c04e566c76128b9/cursor-team-kit) | Product and CLI tests, work recap, CI fixes, conflict resolution and the import rule |
| `thermos`, `advisor` and `continual-learning` | Review questions, consultation checkpoints and incremental memory review |
| `create-plugin`, `teaching`, `pr-review-canvas` and `docs-canvas` | Plugin preparation, learning, local walkthroughs and native visual briefs |

The [Dyl Stack license](LICENSE) and [Cursor MIT license](LICENSE.cursor-team-kit) cover the corresponding sources. The original [Thermos](LICENSE.thermos), [Advisor](LICENSE.advisor) and [Continual Learning](LICENSE.continual-learning) notices are included.
