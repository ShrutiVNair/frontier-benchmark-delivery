# Running a frontier coding-benchmark pipeline: triage, rework and harness audits

> Case study. Source code is proprietary to my employer and is not included.

I ran the FrontierSWE task pipeline end to end at Deccan AI. That covered benchmark runs, an accept / rework / reject call on every run against a target difficulty band, a written rework brief for each author, and an audit of the grading harness. This repository describes how that worked. The `docs/` folder has the generalised tools: the triage rubric, the rework-brief template, the harness audit checklist and the benchmark report layout.

## Context

FrontierSWE is a benchmark of long-horizon coding tasks for evaluating frontier coding agents. Examples are rebuilding a program from its documentation, porting a subsystem to another language, or making working code faster or smaller. Each task keeps an agent busy for hours. A verifier the agent cannot see scores the result on hidden inputs, with partial credit from 0 to 1.

Tasks were written by a team of authors working in parallel. My job was to get tasks from "written" to "accepted", and to keep out tasks that look fine but measure the wrong thing.

## Problem

- **Long tasks are expensive to get wrong.** One benchmark run takes hours of agent time. A task that is too easy, impossible, or gameable wastes the author's days and the run's cost.
- **A score is not a verdict.** A run can score in band because the agent exploited the harness. It can also score 0 because the harness cut it short. Every run has to be read, not just its number.
- **Authors need specific, actionable feedback.** "Make it harder" does not help an author. "The hidden cases never exercise X, and the agent finished in 40 minutes" does.

## What I did and my role

**Role:** I was the delivery lead for the authors, and I did the analysis with AI assistance (Claude Code for run summaries, report drafts and task-file checks; the decisions were mine).

- **Set up the pipeline before the first task:**
  - a proposal intake, so ideas were checked for fit before anyone built them;
  - a task-execution plan, author onboarding, and one tracker for the whole team.
- **Ran benchmarking:**
  - benchmark runs of the top model on each task;
  - a consolidated report that sorted every task into one triage bucket with a next step ([docs/triage-rubric.md](docs/triage-rubric.md), [docs/benchmark-report-template.md](docs/benchmark-report-template.md)).
- **Made the accept / rework / reject call:**
  - on every run, against the target reward band and the stricter acceptance gates;
  - with an explicit estimate of whether one more rework round was likely to work.
- **Wrote a rework brief for each author,** built from the run's trajectory and score history ([docs/rework-brief-template.md](docs/rework-brief-template.md)).
- **Led a harness audit across the task set:**
  - covering time budget, sandbox timer, separate verifier, leaks of answer material, and a network preflight;
  - the result became a checklist authors run before submitting ([docs/harness-audit-checklist.md](docs/harness-audit-checklist.md)).
- **Kept the accepted tasks together:** one branch held every accepted task with its run folders, so the delivered set and its evidence stayed in sync.
- **Onboarded new benchmark lines:**
  - read the programme white papers;
  - mapped proposals to the task format;
  - wrote the annotator guidelines and trained the first authors ([docs/new-programme-onboarding.md](docs/new-programme-onboarding.md)).

## Architecture

```mermaid
flowchart TD
    P[Proposal intake<br/>fit check, recall screen] --> A[Author builds task<br/>Harbor format]
    A --> C[Author self-check<br/>harness audit checklist]
    C --> G[Gates<br/>reference scores full credit,<br/>no-op scores 0]
    G --> B[Benchmark run<br/>top model, full time budget]
    B --> R[Read the run<br/>score, how it ended,<br/>tool calls, trajectory]
    R --> T{Triage}
    T -->|in band| F[Multi-rollout run<br/>stricter gates]
    T -->|too easy| W[Rework brief<br/>or drop]
    T -->|cut short / no score| X[Rerun or unblock<br/>no task change]
    W --> A
    X --> B
    F -->|passes gates| ACC[Accepted branch<br/>task + run folders]
    F -->|fails gates| W
```

## Stack

Harbor task format and runner, Docker, Claude Code (as the benchmarked agent, and as my analysis assistant), Git branches for run folders and the accepted set, a shared tracker sheet, HTML and CSV benchmark reports.

## Results

- **Pipeline scale:** 63 tasks in the pipeline, 29 accepted (rework study, 18 Dec 2026).
- **Benchmark report:** a consolidated report on 17 Dec 2026 covering 47 tasks, each with a triage bucket and a next step.
- **Benchmarking:** 38 tasks benchmarked, with results reported to the ML and delivery leads.
- **Accepted set:** the 29 accepted tasks sit inside the 0.05–0.70 target band, and their mean reward is under the 0.50 bar. See the companion study, `benchmark-yield-analysis`.
- **Harness audit:** found reward-hacking holes and harness and timer issues across the task set. Each was fixed and re-run, and the before-and-after results were reported per task.

## What I learned

- **Read the run, not the score.** Two runs with the same score can need opposite actions. A run cut short by a usage limit gives only a floor on the score: rerun it and leave the task alone. A run that finished in band after writing a large table of recorded outputs might be hardcoding answers: check it before trusting the score.
- **Estimate whether rework will work before asking for it.** A short "chance it works" estimate, based on the score history and the task type, stopped us sending tasks into a fourth round that would not move. The rule of thumb: rework again only if the score has moved down at least once and the scoring is continuous with room to drop. Otherwise redesign the scoring or drop the task.
- **Ports of famous libraries are a trap.** The model can recall them. Hardening worked for science, size and speed tasks and for lesser-known ports. It did not work for ports of well-known libraries with public test suites.
- **Some failures are infrastructure, not tasks.** These belong in an "unblock" bucket with an owner, not in the author's queue. Examples: a GPU-only task on CPU-only benchmark boxes, a task-level time cap shorter than everyone else's, a config syntax change in a new runner version.
- **Turn lessons into rules early.** Three examples: one early model run to check difficulty before an author invests weeks; task types that leave the model room to score; review rules agreed up front so a task does not bounce between author and reviewer.

## Repo layout

```
docs/
  triage-rubric.md            target band, acceptance gates, triage buckets, rework decision rule
  benchmark-report-template.md the report layout: funnel, findings, recommendations, per-bucket tables
  rework-brief-template.md    the per-author rework brief
  harness-audit-checklist.md  pre-submission harness checks
  new-programme-onboarding.md how a new benchmark line was stood up
```

---

By [Shruti Vinod Nair](https://github.com/ShrutiVNair) · Portfolio: [shrutivnair.vercel.app](https://shrutivnair.vercel.app) · [LinkedIn](https://www.linkedin.com/in/shrutivnair/)
