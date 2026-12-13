# Inspection lenses

One lens per cycle. Each is a way of looking at the same platform that surfaces a different kind of problem. Record the lens, the date and the outcome in the Inspection coverage table of `PLATFORM.md`; next time, take the lens inspected longest ago.

Order for a platform you have just met: health → correctness → security → data → tests → the rest by what the product most depends on. Come back to health whenever the base branch has moved a lot.

On a large platform delegate the looking: one read-only agent per area, each returning findings with evidence. On a small one look yourself. Use an installed specialist skill when one covers the lens (a security scanner, a QA skill, a UI review skill) rather than improvising its method.

Onboarding's baseline is the first pass of the health lens, and its risk sweep a partial pass of security — record them that way.

Every finding needs a command and output, a reproduction, or a `file:line` with reasoning. A lens that finds nothing is a result too — record "clean" with what was checked, so the next run does not redo it.

## Health
Does it build, start and pass its own checks today?
- Clean install and build from scratch; type-check and lint.
- The full test suite: failures, skips, flaky tests (run twice when in doubt).
- Start the app; watch the logs for errors and warnings during startup and one core journey.
- Dependency audit for known vulnerabilities and for packages that no longer install.

## Correctness
Does it do what a user needs, end to end?
- Walk every core journey in `PLATFORM.md` as a user would, in the browser or over HTTP, through to the stored result.
- Then the unhappy paths: invalid input, empty states, double submit, back button, expired session, a second user at the same time.
- Compare what the UI promises with what the backend does. Mismatches are bugs even when no test fails.

## Security
Could someone do what they should not?
- Authentication and session handling; server-side authorisation on every route, especially "get by id" (can user A read user B's record?).
- Secrets in code, in history, in logs; fallback defaults for secrets; debug modes on by default.
- Input reaching queries, shells, file paths, HTML or templates without validation.
- Rate limits and abuse on login, signup, password reset, anything that costs money per call.
- If the product uses AI: what context a prompt can reach, and whether one user's data can leak into another's answer.

## Data
Could data be lost, corrupted or duplicated?
- Migrations: reversible, ordered, safe on a populated table.
- Constraints the code assumes but the schema does not enforce (uniqueness, foreign keys, non-null).
- Writes that must be atomic but are not; retries that double-apply.
- Backups: do they exist, and has a restore ever been tried? (Usually a question for `NEEDS.md`.)

## Performance
Where does a user wait?
- Measure before judging: time the core journeys and the slowest endpoints.
- N+1 queries, missing indexes, unbounded lists, work done per request that could be done once.
- Front end: bundle size, blocking requests, images, repeated fetching.

## UX
Is it clear and comfortable to use?
- Every state of the main screens: loading, empty, error, success, long content, small screen.
- Keyboard use, focus, contrast, labels.
- Wording: consistent, in the product's language, saying what the user can do next when something fails.
- Claims in the UI must match what the product actually does.

## Tests
Would a regression be caught?
- Which core journeys and which expensive-to-break rules (auth, money, permissions) have no test at all.
- Tests that cannot fail, tests that are skipped, tests that depend on order or on real services.
- Whether checks run automatically (CI, pre-commit) or only when someone remembers.

## Velocity
What makes work on this project slow?
- Time for install, build, test; anything that could be cached or split.
- Steps that live only in someone's head: setup, release, seeding data.
- Dead code, duplicated logic, modules too tangled to change safely — but only where they have actually slowed a task. Cite the task.

## Operations
Would anyone know if it broke at 3 a.m., and could they recover?
- Logging that says what happened and to whom; error tracking; health endpoints.
- Deploy: repeatable, reversible, documented.
- Config and secrets management across environments.
- Most findings here end in a `NEEDS.md` entry — monitoring and hosting are the owner's accounts.

## Growth
What would make the product more valuable to the people using it?
- Start from the product, not from technology: what do users come to do, and where do they give up?
- Gaps against what the README, landing page or owner say the product is for.
- Small, clearly good improvements: do them. Anything that changes what the product is, its price or its public promises: a proposal in `NEEDS.md` with the problem, options, recommendation and cost.
- If the owner has usage data or user feedback you cannot see, ask for it once.
