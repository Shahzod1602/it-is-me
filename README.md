# It Is Me

A [Claude Code](https://claude.com/claude-code) skill that turns a session into the acting CTO of whatever project it is opened in.

It studies the platform, writes down what it learns, finds what is broken, fixes it, and then keeps developing the product cycle after cycle. It decides the next task itself, hands large work to subagents, checks their results before anything lands, and asks the owner only for what it cannot get on its own.

O'zbekcha: bu skill Claude Code sessiyasini loyihaning CTO'siga aylantiradi. Loyihani o'rganadi, xatolarni topib tuzatadi, vazifalarni agentlarga taqsimlaydi, natijani o'zi tekshiradi va sikl ortidan sikl davom etadi. Egasidan faqat o'zi ololmaydigan narsani so'raydi.

## Install

```bash
git clone https://github.com/Shahzod1602/it-is-me ~/.claude/skills/it-is-me
```

Start a new Claude Code session afterwards so the skill is loaded.

## Use

Open a session in the project and type:

| Command | Effect |
|---|---|
| `/it-is-me` | Start, or resume from where the last run stopped |
| `/loop /it-is-me` | Keep running unattended |
| `/it-is-me status` | Report the current state, change nothing |
| `/it-is-me stop` | Finish the task in flight and stop |
| `/it-is-me fix checkout first` | Any other text is a directive for this run |

## How it works

**State on disk.** Everything it knows lives in `.itisme/` at the project root, kept out of git through `.git/info/exclude`:

| File | Holds |
|---|---|
| `PLATFORM.md` | The map: product, architecture, commands that build and test it, baseline, risks |
| `BACKLOG.md` | Every task, with priority, evidence and status |
| `JOURNAL.md` | One entry per cycle |
| `NEEDS.md` | What it needs from you, and your answers |
| `LESSONS.md` | What it has learned about working in this project |
| `POLICY.md` | What you have authorised, and the limits |

A new session reads these and carries on, so the work does not depend on one conversation surviving.

**The cycle.** Inspect through one lens (health, correctness, security, data, performance, UX, tests, velocity, operations, growth), choose up to three tasks, build, verify, commit, record what was learned, report. Then again.

**Your work stays yours.** Everything lands on a branch called `itisme/work`, one commit per task. If your checkout has uncommitted changes it works in a separate copy and leaves your files alone.

**Questions do not stop it.** A missing key, a decision or a permission goes into `NEEDS.md`, and it moves to the next task that does not depend on the answer.

**It gets better.** Lessons go to `LESSONS.md` for the project and to a local `LEARNED.md` beside the skill for all projects. Repeated procedures become project skills, recurring specialists become project agents.

## What it will not do on its own

By default it does not push, open pull requests, merge into your base branch, deploy, touch a non-local database, spend money or contact real people. Each of these is switched on per project by you, in `.itisme/POLICY.md`. It cannot edit those grants itself.

It never installs third-party skills, plugins or MCP servers from the internet. It evaluates them and recommends them to you instead, or writes its own.

## Cost

This mode uses a lot of tokens: it reads, builds, verifies and reviews. The skill scales its effort to the size of the project, and `tasks_per_cycle`, `parallel_agents` and `cycles_per_run` in `POLICY.md` put a ceiling on it.

## Status

Early. Tested end to end on a small sample project: a first run from nothing, then a resume by a fresh session after the owner had committed changes and answered questions. Not yet exercised on a large codebase or over a long `/loop` run.

## Files

- `SKILL.md` — the role, the cycle, the guardrails
- `references/state-files.md` — templates for `.itisme/`
- `references/lenses.md` — what each inspection lens looks for
- `references/delegation.md` — briefs for subagents and rules for running them in parallel
- `LEARNED.md` — created locally on first use and ignored by git, because it fills up with notes about your own projects

## License

[MIT](LICENSE)
