# Delegating

An agent starts with nothing but your brief, and you see nothing but its report. Most bad delegated work traces back to a brief that left out what the agent needed, so write each one as if handing the task to a capable contractor who has never seen this repository.

## Whether to delegate at all

A brief, a cold start and a report are a real cost. Make a small change yourself when you already hold the context; read a small area yourself. Delegate what is large, what would flood your own context, what can run in parallel — and anything where the point is a pair of eyes that are not yours (a risk sweep, a review).

## Choosing the agent

1. A project specialist (`.claude/agents/`, or one the session lists for this project) whose description fits the task.
2. A read-only search agent for locating things and mapping structure. Such agents find code; they do not judge it.
3. A general-purpose agent for everything else — including risk sweeps and reviews, with "do not change any files" in the brief.

Use a cheaper model for mechanical work if the session lets you choose one; keep the strong model for design and for anything touching auth, money or data.

## Running in parallel

Readers can always run together. Writers can run together only when none of these overlap:

- files (give each writer an explicit list it owns);
- build output directories and caches;
- ports, browser sessions, test databases and fixtures.

If the session offers isolated worktrees for agents, use them for parallel writers and merge each branch into `itisme/work` after verifying it. Otherwise, when anything overlaps, run writers one after another. Never more than `parallel_agents` at once — onboarding included; the default is 3 until `POLICY.md` exists.

A review of one task may run while the next task is being written, as long as their files do not overlap; verify each by its own paths.

Send all the agents of one batch in a single message so they actually run concurrently.

## Brief: investigate (read-only)

```
You are investigating <project> at <path>. Do not change any files.

Question: <one question>

Context: <what is already known; the relevant section of PLATFORM.md; where to start looking>

If you need to run anything, use port <n> and keep scratch files in <a named directory outside the project>.

Return:
- the answer, in a few sentences;
- evidence for every claim: file:line, or the command you ran and its output;
- what you could not determine, said plainly.

Say "not found" rather than guessing. Findings without evidence will be discarded.
```

## Brief: build or fix

```
Task T-<id> in <project> at <path>: <what must be true when you finish>

Why: <the user-visible problem, and the evidence — command and output, or file:line>

You own these files: <list>. Do not edit anything else. If the fix needs a file outside this list, stop and report it instead of editing.

Project rules: <conventions from PLATFORM.md and LESSONS.md that apply; language of UI text; how tests are written here>

Approach: <only what is already decided; leave the rest to the agent>

Done when: `<exact command>` passes / <exact observation>. For a bug: add the test that fails before your change and passes after it. Keep tests in proportion — the behaviour that changed and the cases that were broken, not every input imaginable.

Compatibility: callers you cannot see may rely on today's behaviour. Refuse only input that crashed or produced a wrong result; leave everything else accepted as it is.

Work in <workspace path>. If you start a server use port <n>. Keep scratch files in <a named directory outside the project>.

Do not: commit, push, install new dependencies, touch env files or secrets, disable or delete tests, change unrelated code.

Report:
- what you changed, file by file;
- the commands you ran and their real output (including failures);
- any request, input or behaviour that worked before and is refused or different now;
- anything you are unsure of or did not verify.
```

## Brief: review a risky change

Give the commits and the tasks. Do not give your own opinion of the change — a reviewer told it looks fine tends to agree. An unbounded review will happily cost more than the change did, so say how much effort it is worth and what you already know.

```
Review these commits to <project> at <path>: <range>. Do not change any files.
They are supposed to: <one line per task>.

Already known and out of scope — do not report these again: <backlog items touching the same code>

Effort: <what the change deserves, e.g. "about ten minutes: reason from the code first, run something only to confirm a suspicion">.

Find what is wrong: cases the change breaks or misses, ways it could lose data or let someone do what they should not. Report at most the three most damaging problems per task. For each: where (file:line), what input or state triggers it, what happens, and whether this change introduced it or it was already there.

Then two things by name:
1. A test gap — one way the fix could be broken again without any test noticing, if there is one.
2. Who is affected — which callers or users were served before and are refused or served differently now.

If you find nothing after a real attempt, say so and say what you checked.
```

## Reading the report

- Treat it as a claim. Open the diff and run the checks yourself before anything is committed.
- An agent that says it verified something must have shown the command and output. No output means not verified.
- If an agent stopped because it needed a file it did not own, that is the brief working. Widen the brief or split the task.
- When work comes back wrong, send the failing output to the same agent so it keeps its context, rather than starting a new one from zero. A task gets one such trip.
- Remove the agent's scratch directory once you have read the report.
