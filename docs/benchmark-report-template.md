# Benchmark report layout

One report per benchmark round goes to the ML and delivery leads. It answers three questions, in this order: where does every task stand, what did we learn, and what happens next?

## 1. Header

- Benchmark name and date.
- Number of tasks, the model and agent harness, and rollouts per task.
- Which runs are included, with dates, including older probes that are still current.
- Runner version, and the target band with its source.

## 2. Bucket counts

One line with the count per bucket: Pass, Pass (borderline), Too easy, Rerun needed, No score, Not run. The definitions are in `triage-rubric.md`.

## 3. Funnel

| Stage | Tasks |
|---|---|
| In the pipeline | n |
| Benchmarked on the latest version | n |
| Run finished with a usable score | n |
| In the target band | n |
| Strong pass (meets the stricter gates on one run) | n |

Then give an **estimated final acceptance** under the full gates as a range, not a point. One run is not five.

## 4. Key findings (five or six bullets)

- How many tasks are in band, and how many also meet the stricter gates.
- Whether all runs used the latest task version, with exceptions named.
- How many runs were cut short, and that their scores are floors.
- What the too-easy tasks have in common (usually task type).
- Anything that looks like gaming, flagged for checking before the score is trusted.
- How much rework has gone in so far (commits and rounds), and where it went.

## 5. Recommendations

Group them by action, with the task count in each group:

- multi-rollout runs;
- reruns before deciding;
- one last rework round;
- drop unless the scoring is redesigned;
- unblock (hardware, time caps, runner config);
- capacity asks (usage headroom on the benchmark machines).

## 6. Rework decision table

For every task that did not pass, give:

- type;
- benchmark rounds and commits;
- score history with dates;
- recommendation;
- chance it works;
- a one-line reason.

## 7. "Is hardening worth it?" panel

Show the score history of the tasks where hardening worked, next to the ones where it did not. This makes the rule of thumb visible to the leads, so it does not read as a judgment call.

## 8. Per-bucket tables

One table per bucket, with these columns:

| Column | Notes |
|---|---|
| Task | |
| Reward | |
| How the run ended | |
| Tool calls | |
| Agent hours | |
| Commits | |
| Previous reward | of the older version |
| Next step | |
| Why | |

## 9. Sources

List the branch and result files the numbers came from, the tracker tab, and how commits were counted (for example, excluding benchmark imports).
