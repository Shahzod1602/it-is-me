# State files

Templates for `.itisme/`. Keep the headings and field names as they are: later runs look for them. Keep every file short enough to read in full at the start of a run — these files are your working memory, and anything you cannot afford to re-read is lost. `PLATFORM.md` and `LESSONS.md` describe the present: replace what is out of date instead of appending to it. History belongs in the journal. On a small project the state should stay small too — a map longer than the code it describes is not a map.

IDs never get reused: tasks `T-001…`, needs `N-001…`.

Besides the six files, `.itisme/tools/` holds check scripts and evidence logs that a backlog entry points to or that later cycles will run again; name logs after the commit they describe. `.itisme/worktree/` is your working copy when the owner's checkout cannot be used.

## PLATFORM.md

```markdown
# Platform map — <project>
Updated: <date> · cycle <n>

## Product
What it is, who uses it, what they come to do.
Core journeys (start → stored result):
1. …

## Stack
Languages, frameworks, database, hosting, key libraries, versions that matter.

## Architecture
| Module | Path | Responsibility | Depends on |
|---|---|---|---|

How a request / a job / a page travels through the modules, in a few lines.

## Data
Main entities, where the schema and migrations live, what must never be lost.

## External services
| Service | Used for | Config | Test mode available? |

## Commands
Exact, copy-pasteable, from the repository root unless noted.
| Purpose | Command | Takes | Notes |
|---|---|---|---|
| install | | | |
| build | | | |
| lint / types | | | |
| tests | | | |
| run locally | | | port, readiness signal |

## Baseline
As of <date>, commit <sha>:
- build: pass/fail
- tests: <passed>/<total>, skipped <n>
- known failures (pre-existing, not ours): …

## Workspace
- base branch: <name>
- work branch: itisme/work
- working in: <this checkout | .itisme/worktree>
- remote: <url or none>
- owner's uncommitted files (keep out of tasks until committed): <list or none>

## Environments and deploy
How it reaches production, who triggers it, where logs and health live.

## Conventions
The project's own rules that an agent must follow (naming, structure, commit style, language of UI text).

## Risks
Things that are fragile, unowned or one mistake away from an incident.

## Inspection coverage
| Lens | Last cycle | Date | Result (clean / findings T-… / partial: what was not looked at) |
|---|---|---|---|
| health | | | |
| correctness | | | |
| security | | | |
| data | | | |
| performance | | | |
| ux | | | |
| tests | | | |
| velocity | | | |
| operations | | | |
| growth | | | |
```

## BACKLOG.md

Open tasks in full, in priority order. Finished and dropped tasks shrink to one line; move lines older than about ten cycles out — the journal keeps the history.

```markdown
# Backlog

## Owner priorities
- <date> — "<the owner's directive, in their words>" → T-014, T-015
(Only directives about what to work on. A limit on one run — "one cycle", "only the API" — goes in that run's journal entry, not here.)

## Open

### T-012 · P1 · bug · todo
**What:** One sentence a stranger would understand.
**Evidence:** `npm test -- cart` → `expected 90, got 80` · src/cart/pricing.ts:41
**Done when:** `npm test -- cart` passes and the discount case is covered by a test.
**Notes:** what was tried, what an agent should know.

## Done
- T-009 · P0 · build fixed · a1b2c3d · cycle 2

## Dropped
- T-004 · not reproducible after T-009 · cycle 2
```

Status: `todo` · `doing` · `blocked (N-003)` · `suspected` (needs investigation before it is a real task) · `done` · `merged into T-012` · `dropped`.

Kind: `bug` · `security` · `data` · `perf` · `ux` · `tests` · `velocity` · `ops` · `feature` · `investigate`.

## JOURNAL.md

Append-only, newest last. `head` and `base` are what let the next run see what changed without you. The first entry is `## Cycle 0 — <date> — onboarding`, with the same fields. `lens` is `backlog` for a cycle that skipped inspection.

```markdown
## Cycle 7 — 2026-12-14 15:10
head: def5678 (itisme/work) · base: main @ 9a8b7c6
lens: security
did:
- T-012 done (def5678) — verified: `npm test` 142/142, order flow walked in browser; reviewed: yes, one fix (e4f5a6b)
- T-013 reverted — second attempt still failed `auth.spec`; notes in backlog
found: T-020 (P1), T-021 (P2)
needs: N-004 opened; N-002 answered
learned: one line, or "nothing new"
next: T-014, T-020
run: <only when the run ends here — why, and that nothing is in flight or left running>
```

## NEEDS.md

Written in the owner's language — this is the one state file meant for them. Keep the field labels (`Need`, `Why`, `How`, `Options`, `Recommendation`, `Asked`, `Answer`) in English so later runs find them; everything after the label is in the owner's language. Open needs first. Write each so the owner can act without asking you anything.

```markdown
# Needs from the owner

## Open

### N-003 · secret · blocks T-014
**Need:** A Stripe test secret key in `.env` as `STRIPE_SECRET_KEY`.
**Why:** The checkout tests are skipped without it, so the payment flow is unverified.
**How:** dashboard.stripe.com → Developers → API keys → copy the *test* key into `.env`. Do not paste it into the chat.
**Asked:** 2026-12-14
**Answer:**

### N-005 · decision · blocks T-022
**Need:** Choose how orders are archived.
**Options:** A) soft-delete column — small change, keeps history. B) archive table — cleaner queries, needs a migration.
**Recommendation:** A, because …
**Asked:** 2026-12-14
**Answer:**

## Answered
- N-002 · grant · push allowed · 2026-12-13
```

Kinds: `secret` · `access` · `decision` · `grant` · `money` · `info` · `skill` (a third-party skill or tool you evaluated and recommend) · `proposal` (a change to how you work — to the it-is-me skill itself or to the policy; blocks nothing; keep one open proposal entry and add to it).

## LESSONS.md

```markdown
# Lessons — <project>

- 2026-12-14 · cycle 3 · The integration tests share one database; two agents running them at once produced false failures. → Run test-running agents one at a time here.
```

One line each: date, where it happened, what happened, what to do differently.

## POLICY.md

Create it once with these defaults. After that the file belongs to the owner: you read Grants and Limits, you never edit them. You may only append a dated line under Notes when the owner tells you something in conversation that belongs here — quoting their words.

```markdown
# Owner policy

## Grants — edited by the owner only
push_work_branch: no          # push itisme/work to the remote
open_pull_requests: no
merge_to_base: no             # merge verified work into the base branch
deploy: no                    # if yes, give the exact command or pipeline
migrate_non_local_db: no
paid_services: no
contact_real_people: no

## Limits
tasks_per_cycle: 3
parallel_agents: 3
cycles_per_run: 0             # 0 = no limit; the session's own limits still apply

## Focus
What matters most to the owner right now:

## Off-limits
Paths, modules or topics not to touch:

## Notes
```
