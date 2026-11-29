# Engineering standard, v1

Accepted by Bobby on 2026-11-29 and in force from that date. Owner: this repository.

This is the rulebook every one of Bobby Helco's software projects follows for tests, CI gates, merging and agent-run work. It is written for whoever works in a project: Bobby, a Claude Code session, or another agent. It says what a project must do, why, what enforces it, and how conformance is checked.

**MUST** marks a requirement: a project that does not meet it does not conform to v1. **SHOULD** marks a practice to follow unless there is a stated reason not to. Everything else is explanation.

## 1. Purpose, scope and versioning

On 2026-11-29 a survey of the six reporting projects ([`conformance/2026-11-29.md`](conformance/2026-11-29.md)) found that each one was meant to follow the same standard and each enforced a different one: coverage floors from none to 93%, a mutation gate in one project, test retries switched on in one, branch protection on one, a test step allowed to fail in one, and one project with no CI at all. Every rule had been written into a single repo's `CLAUDE.md` or CI and nowhere else, so each repo kept whatever it had when it was set up. This file is the one place the rules live, and section 9 is how they stay true.

**Scope.** Every repository registered as a testpulse project (a `projects/<slug>.yaml` in [bhelco1/testpulse](https://github.com/bhelco1/testpulse)). A project joins when it is registered.

**Single source.** A project never copies these rules. It links here and states the version it conforms to (section 11). Facts about one project (its profile, its floors, its exceptions) live in [`projects.md`](projects.md); the floors themselves are enforced by the project's own test configuration.

**The reporting standard.** How a project reports its results is the [testpulse reporting standard](https://github.com/bhelco1/testpulse/blob/main/docs/reporting-standard.md). It stays in testpulse, and this standard adopts it whole (rule 9.1).

**Versions.**

- A change that adds, removes or tightens a MUST or SHOULD creates the next version (v2, v3, …). It is made in a PR to this repository that updates this file and adds a changelog row.
- A change that only clarifies wording, fixes a link or updates an example keeps the version number.
- A project conforms to the version its conformance statement names. Moving to a new version is a change in that project's repo: meet the new rules, then update the version in its statement.

## 2. Where a rule applies

Each rule's **Applies to** names one of these. A project a rule does not apply to conforms without it; that is not an exception. A project's profile is recorded in [`projects.md`](projects.md).

| Profile | Meaning |
|---|---|
| all | Every project in scope. |
| unit-testable | The project has code a unit test runner can execute and measure for coverage. |
| domain core | The project declares a domain core: logic with no UI and no I/O that the product's correctness rests on, such as Ostomate2's `shared` domain. |
| public | The repository is public on GitHub. |
| private | The repository is private on GitHub's free plan, which cannot protect branches. |

## 3. Tests ship with the code

| # | Rule | Applies to | Why | Enforced by |
|---|---|---|---|---|
| 3.1 | Every change to code MUST ship with automated tests that prove it. A change to docs or configuration alone is exempt. | all | Untested code is how regressions arrive. | Review (section 8) |
| 3.2 | New behaviour SHOULD be written test-first: the test comes from the acceptance criterion and is seen failing for the right reason before the code is written. | all | A test that never failed may not test anything. | Review |
| 3.3 | A test MUST NOT be weakened, skipped or deleted to get a change through. Removing a test needs a replacement that pins the new behaviour, named in the PR. | all | A weakened test hides the failure it was written to catch. | Review: removed `it(`, `test(`, `expect(` and assertion lines each have a replacement |
| 3.4 | A claim that tests pass MUST cite execution counts from the run (the result file or the runner's summary), not an exit status alone. | all | Ostomate2's E2E suite was recorded "All Green" without ever having passed, and a skipped Gradle test task still prints BUILD SUCCESSFUL. | Review |

## 4. Gates in CI

| # | Rule | Applies to | Why | Enforced by |
|---|---|---|---|---|
| 4.1 | CI MUST run every test suite on every pull request and on every push to the default branch, and SHOULD also run on a weekly schedule. An E2E suite on emulators or simulators MAY instead run on every push to the default branch and weekly, recorded as an exception (section 10); a suite that runs only by hand never conforms. | all | A gate that runs only after merge gates nothing (Ostomate2, 2026-07-13). A weekly run catches rot from outside the repo. | Workflow triggers; conformance test (9.2) |
| 4.2 | CI MUST run the project's linter and, where the language has one, its type checker, and fail on any error. | all | They catch whole classes of defect before a test has to. | CI |
| 4.3 | The unit test runner MUST fail CI when line coverage falls below the project's floor. The floor is at least 80% of lines and, when set or raised, no more than 3 points below the measured value. It may be raised at any time and is never lowered. | unit-testable | A floor that can drop measures nothing, and one far below the real figure lets coverage fall unnoticed. Ostomate2 sets its floors just under what it measured and never lowers them (`shared/build.gradle.kts`, `composeApp/build.gradle.kts`). |
| 4.3a | The unit test runner SHOULD also fail CI when branch coverage falls below a branch floor, set and raised by the same rules as the line floor. | unit-testable | Line coverage counts an `if` as covered when only one side ran. routeserve gates 80% of branches in each workspace. | The runner's threshold, as for 4.3 | The runner's threshold (Vitest `thresholds`, Jest `coverageThreshold`, JaCoCo `violationRules`, coverage.py `fail_under`) |
| 4.4 | CI MUST fail when the domain core's mutation score falls below its floor. The floor, when set or raised, is no more than 3 points or two mutants' worth below the measured score, whichever is larger, and is never lowered. | domain core | Coverage shows that code ran, not that a test would notice it breaking. Ostomate2's `:shared:pitestDomain` fails below 95% against 98% measured. | The mutation tool's threshold (PIT `mutationThreshold`, Stryker `thresholds.break`) |
| 4.5 | Every tool that runs, drives or gates tests MUST be pinned to a version: language runtimes, test runners, linters, E2E drivers, emulator and simulator images, and Xcode. An install script that fetches "latest" (`curl … \| bash`, an unversioned `brew install`) MUST name a version. GitHub Actions MAY use a major tag; runner images (`*-latest`) SHOULD be pinned. | all | A Maestro release broke Ostomate2's suite with no commit in the repo. | Review; conformance test where the file can be read |
| 4.6 | Secrets MUST NOT be committed. CI SHOULD run a check that fails when a tracked file looks like a secret. | all | A committed secret is public the moment it is pushed. | testpulse's `npm run check:secrets` is the model |

## 5. No masked failures

| # | Rule | Applies to | Why | Enforced by |
|---|---|---|---|---|
| 5.1 | A step that runs tests or a gate MUST NOT use `continue-on-error`, and its command MUST NOT end in `\|\| true` or anything else that discards the exit status. A step that must run after a failure (a report, a dashboard, an artifact upload) uses `if: always()` on that step instead. | all | A masked step turns red into green. | Conformance test (9.2) |
| 5.2 | Test retries MUST be off: Playwright `retries: 0`, no `jest.retryTimes`, no Gradle test-retry plugin, no `pytest-rerunfailures`, no Maestro flow retries. | all | A retry turns a defect into a pass. Every Ostomate2 E2E "flake" so far was a real defect. | Conformance test (9.2) |
| 5.3 | Setup that is not a test (booting a simulator, starting a driver, waiting for a service) MAY be retried, if every attempt is logged and no reported result comes from a retried test. | all | Infrastructure is flaky in ways tests should not absorb. Ostomate2's simulator warm-up step is the model. | Review |
| 5.4 | A focused test (`.only`, `fit`, `fdescribe`) MUST NOT be committed. A skipped test MUST carry a comment naming its reason and the issue that removes the skip. | all | A focus runs one test and reports the suite green; an unexplained skip is a deleted test. | Conformance test (9.2) |

## 6. Flaky tests

Flaky tests are root-caused, never quarantined and never retried into passing (rule 5.2). Flakiness is measured on Testament from results across attempts on one commit; there is no separate tracker. When a test fails intermittently:

1. Read the evidence before rerunning anything. A rerun that goes green explains nothing.
2. Reproduce locally when the CI evidence alone is ambiguous, with the same tool versions.
3. Fix the cause, in the test, the product or a tool pin, and name the failing run in the commit.
4. If the cause is outside the project's control and cannot be fixed yet, open an issue and mark only the failing step optional, with a comment naming the issue: never the whole test, never the job.
5. Rerun with "Re-run all jobs", not "Re-run failed jobs" (reporting standard section 4).

This procedure is Ostomate2's (`planning/04-test-plan.md`, decided 2026-10-08).

## 7. Branches, pull requests and merging

| # | Rule | Applies to | Why | Enforced by |
|---|---|---|---|---|
| 7.1 | Work MUST land through a pull request from a branch. Nobody commits directly to the default branch or force-pushes it. | all | The PR is where CI and review happen. | Branch protection (public); audit (private) |
| 7.2 | The default branch MUST be protected: required status checks naming every job that runs tests, applied to admins, with force pushes and deletions blocked. | public | Without it a red PR can merge. | GitHub branch protection |
| 7.3 | Branch protection is not available, so the audit (section 9) MUST check instead that every PR merged to the default branch had every test job green on its head commit. | private | The same guarantee, checked after the fact. | Audit |
| 7.4 | A PR MUST merge only when every test job is green on its head commit and Bobby has given the go-ahead, for that PR or for a named series ("merge them all when green"). | all | The go-ahead is the human gate. It does not mean Bobby has read every line; checking the work is the orchestrator's job (section 8). | Agent instructions; review |
| 7.5 | Commit messages SHOULD use conventional prefixes (`feat:`, `fix:`, `test:`, `docs:`, `chore:`) and say why the change was made. | all | The history is read by hiring managers and by later sessions. | Review |

## 8. Agent-run work

| # | Rule | Applies to | Why | Enforced by |
|---|---|---|---|---|
| 8.1 | The agent doing the work MUST run the project's checks itself before reporting the work done, and report the real output. It never reports a result it did not observe. | all | An agent's report is a claim until a run proves it. | Agent instructions |
| 8.2 | When work is delegated, the orchestrator MUST write each worker's prompt from the plan or spec, treat the worker's report as claims to disprove, and rerun the gates itself before asking for a merge. Its review covers: files outside scope; masking added (`.skip`, `.only`, `\|\| true`, `continue-on-error`, lint or type suppressions); tests removed without replacement; dependencies, CI or test config changed without approval; claims about CI, production or other repos checked directly; and CI on the PR's head commit showing the tests actually ran (counts and durations). | all | Workers guess, drift and over-report. Bobby's portfolio repos must hold only verified work. | The `agent-pr-loop` skill, section 3 |
| 8.3 | The agent MUST stop and ask Bobby before: a schema or data-model change, an API contract change, anything touching security or authentication, a new dependency, anything with a recurring cost, anything outward-facing or hard to reverse (production data, publishing, DNS, store releases), a case the spec or design does not cover, and a test that looks wrong. Everything else it decides. | all | These are Bobby's decisions, or costly to undo. | Agent instructions |
| 8.4 | A worker agent MUST be given only what its task needs. It never receives credentials, tokens or secrets, and it works with synthetic data wherever the project holds real personal data. | all | Delegation must not widen who sees private data. ostomate-web-dashboard holds real Ostomate backups and already tests with synthetic data only. | Agent instructions; the orchestrator's prompt |
| 8.5 | Work MUST be delegated wherever it can be. The session that holds the plan orchestrates, and worker agents write the product code, tests, migrations and CI changes. The orchestrator does work itself only when one of these applies: (a) coordination files (plans, status, checklists, docs about the work, its own prompts); (b) a fix of a line or two found in review; (c) a step that cannot be delegated, such as one needing Bobby at the keyboard or an interactive login, or no agent tool being available. Every PR says whether a worker built it and, if not, which of (a) to (c) applies. A project MUST NOT forbid delegation; what a worker may see is limited by 8.4. | all | The orchestrator's review is only independent when someone else wrote the code, and one way of working means every project gets that check. | Agent instructions; PR descriptions; review of each project's `CLAUDE.md` or `AGENTS.md` |

## 9. Reporting and conformance checks

| # | Rule | Applies to | Why | Enforced by |
|---|---|---|---|---|
| 9.1 | The project MUST conform to the testpulse reporting standard, v1. | all | Testament shows results only as well as projects report them. | That standard's own checks |
| 9.2 | The project MUST carry a conformance test in its own suite that reads its CI workflows and test configuration and fails when a rule visible there breaks: 4.1 (triggers), 4.3 (a coverage threshold exists and is at least the recorded floor), 5.1, 5.2 and 5.4. | all | A rule that lives only in instructions drifts; this survey is the proof. testpulse's `tests/ci/reporting.test.ts` is the model. | CI |

## 10. Exceptions

A project that cannot meet a rule that applies to it records an exception in [`projects.md`](projects.md) with four things: the rule, the reason, what the project does instead, and the issue or date that ends the exception. An exception missing any of the four is a nonconformance. The audit lists every exception, so they stay visible.

## 11. Conformance statement

Each project puts this in its agent instructions (`CLAUDE.md`, or `AGENTS.md` for a project worked by another agent):

```markdown
## Engineering standard

This project conforms to the
[engineering standard, v1](https://github.com/bhelco1/engineering-standard/blob/main/STANDARD.md)
(in a local checkout: `../engineering-standard/STANDARD.md`).
Its profile, floors and exceptions are in that repo's `projects.md`.
A change to CI, test configuration or merge settings is checked against the standard.
```

## 12. Planned, not in force

| Item | Effect on projects |
|---|---|
| A cross-repo audit: a scheduled job that checks every project through the GitHub API (branch protection, required checks, merged PRs' check results for private repos, triggers, retries, floors) and reports the result. Reporting it to Testament as a conformance view needs a testpulse spec decision first. | None; the audit runs outside the projects. |
| Moving the `agent-pr-loop` review checklist into this repository, so rule 8.2 and its procedure are versioned together. Today the skill lives only on Bobby's Mac. | None. |
| A shared conformance-test helper the projects call, instead of each writing its own (9.2). The gates themselves stay native to each stack. | Projects replace their own test with the helper. |

## 13. Decisions on the draft's open questions

Bobby answered the draft's six open questions on 2026-11-29.

1. **Domain cores (4.4).** testpulse declares `lib/stats`, `lib/parsers` and `lib/ingest`, and routeserve declares `packages/shared`. Stryker is approved as the mutation tool for both.
2. **bobby-dashboard (4.2, 4.3).** It is not unit-testable: its JavaScript is inline in the HTML with no build step, and Playwright is its whole suite. ESLint is approved as a dev dependency, with an HTML plugin for the inline scripts; nothing is added to the pages. ESLint is also approved for atpr.
3. **ostomate-web-dashboard (4.3).** `coverage.py` is approved as a dev and CI dependency only; the app stays standard-library only.
4. **Branch coverage.** A branch floor is a SHOULD in v1 (rule 4.3a), to be reconsidered as a MUST once every project has measured its branches.
5. **E2E on every PR (4.1).** E2E on emulators and simulators may run on every push to the default branch and weekly instead, as a recorded exception. Manual-only does not conform.
6. **The margin (4.3, 4.4).** Coverage floors keep 3 points. A mutation floor may sit 3 points or two mutants' worth below the measured score, whichever is larger.

## Changelog

| Version | Date | Change |
|---|---|---|
| v1 (draft) | 2026-11-29 | First draft, from the 2026-11-29 survey. Not in force until accepted. |
| v1 (draft) | 2026-11-29 | Work is delegated wherever it can be, with three named exceptions, and no project may forbid delegation (8.5); a worker sees only what its task needs (8.4). Removes the "delegated" profile, which exempted a project that forbids delegation. Bobby's decision. |
| v1 (draft) | 2026-11-29 | Answers the six open questions (section 13): E2E on emulators and simulators may run on push to the default branch as an exception (4.1); a branch floor is a SHOULD (4.3a); a mutation floor's margin is 3 points or two mutants, whichever is larger (4.4). Bobby's decisions. |
| v1 | 2026-11-29 | Accepted by Bobby; in force. No rule changed from the last draft. |
