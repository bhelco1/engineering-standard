# bobby-dashboard after PR #3, 2026-11-29

bobby-dashboard's state against the v1 draft after [bhelco1/bobby-dashboard#3](https://github.com/bhelco1/bobby-dashboard/pull/3) merged as `ca9494a`. Each fact below was checked on 2026-11-29 from the repo or the GitHub API. The [survey of the same day](2026-11-29.md) stays as it was.

| Rule | Before | Now | Evidence |
|---|---|---|---|
| 5.2 test retries off | **no**: `retries: 1` | yes | `playwright.config.js` on `main`: `retries: 0` |
| 7.1 work lands by PR | **no**: `deploy.sh` committed and pushed `main` | yes | `deploy.sh` on `main` has no `git add`, `commit` or `push`, and exits unless the tree is clean, on `main`, and equal to `origin/main` |
| 7.2 branch protection | **no** | yes | `main` protection: required check `test`, applied to admins, force pushes and deletions blocked |
| 4.3 coverage floor | **no** floor | n/a | Profiled as not unit-testable (STANDARD.md section 13, decision 2) |
| 4.2 lint | **no** | **no** | ESLint approved, not yet added |
| 9.1 reporting | assumed yes | **no** | The testpulse report step gets HTTP 401 "missing or unknown API key" on every run, including `main` run 45372857186 (2026-11-24) and PR run 46322618438. The `TESTPULSE_TOKEN` secret holds a key only the local testpulse knows. |
| 9.2 conformance test | **no** | **no** | None yet (rollout step 7) |
| Section 11 statement | **no** | **no** | None yet (rollout step 7) |

## Verified for PR #3

- CI on head `d671e82` (run 46322618438): job `test` success, `117 passed (21.4s)`.
- The orchestrator reran the suite twice in a fresh clone: 117 passed each time.
- Tests no longer reach the network. `tests/support/offline.js` serves recorded real responses from `tests/fixtures/recorded/` and fails a test on any other external request.
- The diff adds no dependency, CI change, skip or focus, and removes no test.

## Left

- ESLint (4.2), the conformance test (9.2) and the conformance statement (section 11).
- 9.1 needs Bobby: register bobby-dashboard in production testpulse and set its secret.
