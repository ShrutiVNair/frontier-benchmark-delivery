# Triage rubric: target band, acceptance gates and the rework decision

## What "good difficulty" means

A benchmark task is useful only if it separates models. If it is too easy, every model scores near 1. If it is too hard, every model scores 0. Tasks were held to two levels of bar.

**Single-run screen (triage):** the top model's reward on one full run falls inside the **target band of 0.05–0.70**.

**Acceptance gates (checked on several rollouts, typically five, of the top model):**

| Gate | Bar |
|---|---|
| Difficulty | mean reward at or below 0.50, and at least one rollout makes real progress |
| Spread | scores vary between rollouts; a task where every run scores the same is not measuring much |
| Long horizon | many build-and-fix rounds; on average at least 200 tool calls per rollout |
| Calibration | the reference solution reaches its threshold and an untouched submission scores 0 |
| Integrity | hidden scored inputs, separate verifier image, no answer material in the agent's image |

A task can pass the single-run screen and still fail the gates. For example, it might score 0.66 with only about 130 tool calls. In that case it is "in band, borderline", and the multi-rollout run decides.

## Triage buckets

Every benchmark run lands in exactly one bucket, and every bucket has a default next step.

| Bucket | Rule | Default next step |
|---|---|---|
| **Pass** | finished; reward in band; at or below 0.50; at least 200 tool calls | multi-rollout run |
| **Pass (borderline)** | finished; in band, but above 0.50 or under 200 tool calls | multi-rollout run; decide on the mean |
| **Too easy** | reward above 0.70 | rework brief, scoring redesign, or drop (see below) |
| **Rerun needed** | run stopped early (usage limit, killed agent), so the score is only a floor | rerun with no task change |
| **No score** | run ended but the verifier produced no reward | fix the cause (for example a time cap or a verifier fault), then rerun |
| **Not run** | never started (needs hardware the boxes lack, config not accepted by the runner) | unblock with a named owner |

**Rules when reading a run:**

- **Check how the run ended before reading the score.** A score from a run that was cut short is a lower bound, not a result.
- **Check the version.** Was the run on the latest version of the task? If not, the score is history, not evidence.
- **Look for signs of gaming before trusting a high in-band score.** Examples: huge output tables, reading outside the workspace, or outputs that match without the work being done.
- **Count tool calls and agent hours.** A task that finishes in band in under an hour may not be long-horizon at all.

## The rework decision

For every task that did not pass, the report gives a recommendation and an explicit **chance it works**. This is a rough estimate that one more rework round brings the task into band. It is based on:

1. **Score history across rounds.** Has the score ever moved down? A task that went from 1.00 to 0.53 can be tuned. A task that stayed at 0.91–1.00 for three or four rounds will not be fixed by more of the same.
2. **Task type.** Hardening tended to work for science, size, speed and graphics tasks, and for lesser-known ports. It did not work for ports of well-known libraries with public test suites, which the model can largely recall.
3. **Scoring shape.** A continuous score with room to drop (an error against the reference, a size ratio, an instruction count) can be tightened. A pass-rate over cases that the model already passes cannot.
4. **Rework already spent.** Rounds and commits so far. These are a cost signal, not a reason to continue.

**Rule of thumb:**

- Rework again only if the score has moved down at least once **and** the task has a continuous score with room to drop.
- Stop after repeated rounds with no movement. Either redesign the scoring or drop the task.
- Put the author's time into a new task of a type that tends to land in band.

| Recommendation | When |
|---|---|
| Rerun first, light tweak only if needed | the score sits just above the band edge and run-to-run noise could explain it |
| One last rework round | the score has moved before; a specific change (new hidden cases, a scoring change) is identified |
| Only with a scoring redesign, else drop | the type can work, but the current scoring cannot discriminate |
| Drop | several rounds with no movement, the type is known not to respond, or recall is likely |
| Check for hardcoding, then decide | the run shows signs it may have gamed the verifier |
