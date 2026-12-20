# Rework brief (one per task, per round)

A rework brief turns one benchmark run into specific changes an author can make. It is written from the run's score, how the run ended, the trajectory, and the task's score history. It is not a general "make it harder".

---

**Task:** <task id> · **Type:** <port / science / speed / size / optimisation / game>
**Run:** <date>, <model and agent>, task version <commit>
**Result:** reward <x.xx> · ended <finished / cut short / no score> · <n> tool calls · <h> agent hours
**Score history:** <date> <x.xx> -> <date> <x.xx> -> ...
**Triage bucket:** <Too easy / Pass (borderline) / No score / ...>
**Decision:** <one last rework round / rerun only / scoring redesign / drop>, chance it works about <n>%

## What the run shows

<Two to four sentences, with evidence from the trajectory. For example:>
- The agent passed all visible and hidden cases in <h> hours without needing <the hard part>. The hidden set does not exercise <X>.
- The agent recalled <known library> structure almost line for line. Hardening the cases will not change that.
- The agent wrote <a large table of recorded outputs>. Check whether this passes the verifier without doing the work.

## Changes requested

Keep them specific and checkable. At most three or four.

1. <Hidden cases: add cases that need <X>, generated from the reference and kept separate from the visible examples.>
2. <Scoring: score continuous error against the reference instead of pass/fail per case, so progress shows and the ceiling drops.>
3. <Integrity: close <specific hole>: <file and line or component>.>
4. <Docs: the instruction and README must match what the verifier now does.>

## Do not change

- <Anything that already works and must stay calibrated: the reference threshold, the time budget, the visible examples.>

## Before resubmitting

- [ ] The gates pass: the reference reaches its threshold and an untouched submission scores 0.
- [ ] The harness audit checklist passes (see `harness-audit-checklist.md`).
- [ ] Changelog entry: what changed, old and new values, and why.
- [ ] Commit pushed to the task branch, with the commit id in the tracker.

## If this round does not move the score

<State the stop condition up front. For example: "If the next run is still above 0.70, the task is dropped or goes to scoring redesign. There is no further round.">
