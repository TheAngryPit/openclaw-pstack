# Advisor briefing

Adapted from `advisor/skills/advisor/references/briefing-template.md` at Cursor plugins 8ecfb19. Use only the parts that matter for this question. Redact credentials, personal identifiers and unrelated data before sharing evidence. Keep omissions visible.

```markdown
## Checkpoint

<major decision | stuck | pre-completion | on request> and one line on why now

## User's request

<the authorized task and acceptance criteria>

<relevant constraints and corrections in order>

## What has happened so far

<chronological and compact: what you investigated, decided, changed, tried and ruled out, with the reason for each>

## Earlier consults

<each earlier advisor verdict and recommendation in this task, and what you did about it, or "none">

## Evidence

<verbatim tool output for this checkpoint: errors, stack traces, test output, command output and the relevant diff hunks. Trim unrelated noise and mark each trim with [...]>

## Current state

<`git status --short` and `git diff --stat` for the assigned files only, plus unfinished work>

## Questions for the advisor

1. <specific question>

<For a decision, the options with their tradeoffs and your leaning with reasons. For stuck, what you expected against what you saw and the hypotheses you ruled out. For pre-completion, what you verified and how, and what you did not verify.>

## What I need back

<for example "a verdict and the single best next step", "confirm or refute hypothesis 2", or "anything I missed before I call this done">
```
