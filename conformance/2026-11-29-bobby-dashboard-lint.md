# bobby-dashboard after PR #4, 2026-11-29

bobby-dashboard's state against v1 after [bhelco1/bobby-dashboard#4](https://github.com/bhelco1/bobby-dashboard/pull/4) merged as `7595c21`. The run times are in UTC, which was already 2026-11-30. It follows [the note after PR #3](2026-11-29-bobby-dashboard.md) and changes only the rows below. Each fact was checked from the repo, the GitHub API or Testament on the day.

| Rule | After PR #3 | Now | Evidence |
|---|---|---|---|
| 4.2 lint | **no** | yes | `npm run lint` (ESLint 10.16.0, eslint-plugin-html 8.2.1, pinned exactly) runs as the `Lint` step in the `test` job, with no `continue-on-error`. CI run 46327426905 on `f284dcc`: lint clean, `117 passed (21.3s)`. Adding an undefined variable to `shared.js` failed lint with 2 errors (orchestrator, local). |
| 9.1 reporting | **no**: HTTP 401 | yes | Bobby registered the project in production testpulse and set `TESTPULSE_TOKEN`. `main` run 46326127838 on `ca9494a` reported with no warning, and Testament's bobby-dashboard page shows `ca9494a` with 117 passed, 0 failed, 0 skipped. |

## Found in review

The worker removed an unused `page.evaluate` from "dropdown options are loaded dynamically from projects.json". That exposed a race: the test read `#project-select` before `initProjects()` filled it in. CI run 46327150783 failed on it. Locally the old test failed 3 of 40 repeats. The orchestrator made the same assertion wait for the options, and the fixed test passed 40 of 40 (rule 6, rule 8.5 b).

## Left

- The conformance test (9.2) and the conformance statement (section 11), in rollout step 7.
- The test's name says the options aren't hardcoded in the HTML, but it only checks them at runtime.
