# Advisor briefing

Adapted from `advisor/skills/advisor/references/briefing-template.md` at Cursor plugins 8ecfb19. Fill every section. Quote evidence verbatim and summarize only narrative. Redact tokens, keys and `.env` values. Each consult is a fresh child, so fill every section fully and carry earlier verdicts forward.

```markdown
## Checkpoint

<major decision | stuck | pre-completion | on request> and one line on why now

## User's request

<the original request, verbatim>

<later constraints or corrections from the user, verbatim, in order>

## What has happened so far

<chronological and compact: what you investigated, decided, changed, tried and ruled out, with the reason for each>

## Earlier consults

<each earlier advisor verdict and recommendation in this task, and what you did about it, or "none">

## Evidence

<verbatim tool output for this checkpoint: errors, stack traces, test output, command output and the relevant diff hunks. Trim unrelated noise and mark each trim with [...]>

## Current state

<`git status --short` and `git diff --stat` output, files touched, anything half-done>

## Questions for the advisor

1. <specific question>

<For a decision, the options with their tradeoffs and your leaning with reasons. For stuck, what you expected against what you saw and the hypotheses you ruled out. For pre-completion, what you verified and how, and what you did not verify.>

## What I need back

<for example "a verdict and the single best next step", "confirm or refute hypothesis 2", or "anything I missed before I call this done">

## Session to read

<this session's key, or "not available">
```
