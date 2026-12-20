# Harness audit checklist

A benchmark score is only as good as the harness that produces it. This checklist came out of an audit across the whole task set. It is what an author runs before submitting, and what a reviewer checks before a task is benchmarked. Each item names a failure we actually saw in some form: a timer that cut runs short, a verifier the agent could satisfy without solving the task, or answer material left where the agent could read it.

## 1. Time budget and timer

- [ ] The agent's time budget is the programme's standard one. A shorter task-level cap makes the task look harder than it is, or produces no score at all.
- [ ] The verifier's own time budget covers the worst case it will see, with margin, and that worst case is measured and written down.
- [ ] The sandbox timer sentence in the instruction is the standard wording. It does not add pressure or talk about grading.
- [ ] Running out of time leaves a gradable state. The instruction says to keep the workspace building, and the verifier grades whatever is there.

## 2. Separate verifier

- [ ] The verifier runs in its own image or phase. Tests, hidden cases and the reference solution are not in the agent's image.
- [ ] The verifier builds the deliverable fresh from the files the agent is allowed to change, and nothing else.
- [ ] The candidate runs as an unprivileged user, with no added capabilities. Leftover processes are killed before scoring.
- [ ] The reward is written once, by the verifier, after all cases have run.

## 3. Leaks of answer material

- [ ] No copy of the reference solution, its modules or its outputs is readable from the agent's image. Check build stages, shared folders and caches.
- [ ] Anything shared with the agent on purpose (a self-check tool, public data, a probe that returns outputs only) is declared in the task metadata, with a reason that can be checked from the build files.
- [ ] The verifier does not follow symlinks or hard links from the candidate's output into truth files. Open outputs without following links, require regular files, and check the owner.
- [ ] Rules like "do not shell out to the original program" are enforced at run time. A text scan alone can be bypassed.

## 4. Network preflight

- [ ] Every phase (build, agent, verifier) is configured with no network.
- [ ] Before grading, the verifier asserts that egress is blocked, using a probe that needs a real reply. A bare TCP connect is not evidence, and a probe that only writes to a log does not enforce anything.
- [ ] If the network is reachable, that is a verifier fault: exit with no reward. It is not a score of 0.
- [ ] Everything the verifier needs is installed at build time and pinned.

## 5. Scoring sanity

- [ ] Gates: the reference solution reaches its threshold, and an untouched submission scores 0.
- [ ] Trivial submissions (empty, constant, crash immediately) score 0.
- [ ] The reward does not depend on machine load. If timing matters, measure in a way that does not drift, or pin CPUs.
- [ ] Faults (a verifier crash, an infrastructure error) are reported as faults, not scored as the agent's failure.
- [ ] Per-case results are logged with a reason (missing, differs at line N, timed out), and the logs survive the container.

## 6. Instruction and docs

- [ ] The instruction does not disclose scoring internals, the hidden case count or structure, or how anti-cheat checks work.
- [ ] The README reads as project documentation, not as a test description.
- [ ] Everything the docs say about how the deliverable is run (arguments, environment, limits) matches what the verifier does.
- [ ] Task metadata is complete and short, with no author personal details.
