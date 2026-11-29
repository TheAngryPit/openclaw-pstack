---
name: pstack-advisor
description: "Use when the user asks for advisor mode or a second opinion from a stronger or different model at a decision, a stuck point or before a task is called done. Never enable it unasked."
user-invocable: true
disable-model-invocation: true
---

# Advisor

Cursor's advisor plugin let the main model consult a stronger one at checkpoints, with hooks that tracked edits, logged each consult and nudged before the final reply. **Automatic triggering is not ported.** The nudge fired when a turn ended with edits and no consult. This add-on ships no runtime code, so nothing nudges you. Run that check yourself before the final reply of a task that changed logic or touched more than a couple of files. If `git status --short` or `git diff HEAD --stat` differs from the last logged consult and you are not ending on a question to the user, do the pre-completion consult, or say in one line that the change was trivial or that you are waiting on the user.

Selecting this skill turns advisor mode on for this conversation only. It writes no state file, and a new or reset session starts with it off. A request to "get a second opinion" is a one-off consult and does not turn the mode on. Consult at these checkpoints and nowhere else, at most about four times a task:

- **Before a major decision.** You have a concrete plan and options in hand for an architecture choice, a hard-to-reverse or wide change, security-sensitive code or a request whose ambiguity changes the work. One consult covers the plan.
- **When stuck.** The same failure after two real fix attempts, behavior you cannot explain, or a workaround you are about to add, such as a retry loop, a `sleep`, a broad catch, a skipped test or a disabled check.
- **Before declaring done, and on request.** Once before the final summary, with what you verified and how. The user can also ask what the advisor thinks at any time.

To consult, fill the [briefing template](references/briefing-template.md) with verbatim evidence and no secrets. Plan one child from the [advisor brief](references/advisor-brief.md) with `pstack_route` role `hardest tasks`, or with the exact available model ID the user named as the explicit selection. Do not invent a model slug. If routing resolves to your own model, say the consult is a same-model second opinion and not a stronger model. Spawn it as a collector with `collect: true`, because you need the verdict this turn, and collect it with `agents_wait` and `awaitResults: true`. A collector is one-shot, so each consult is a fresh child and the briefing carries the earlier verdicts. Read-only is prompt-enforced, so check `git status` for stray changes afterward.

Act on the verdict. `proceed` means go. `proceed with changes` means make them unless they conflict with the user's instructions or facts you verified, and say which you skipped. `stop` means rethink or take the disagreement to the user. You stay accountable, and the advisor is a second opinion. Answer one request for more information, then stop. Report each consult in one or two lines with the verdict, its summary and what you did, and append the full text verbatim to `.audit/advisor-log.md` with the head and diff stat. Keep the log uncommitted. When you show the advisor's text, quote it verbatim with attribution, as Fuller's delivery rule requires.
