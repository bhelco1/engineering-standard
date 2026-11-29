# Projects

Each project's profile (STANDARD.md section 2), the floors it enforces, and its exceptions (section 10). A floor here mirrors the project's own test configuration, which is what enforces it; when they differ, the configuration is right and this file is out of date.

| Project | Repo | Visibility | unit-testable | domain core | delegated | Coverage floor | Mutation floor |
|---|---|---|---|---|---|---|---|
| testpulse | bhelco1/testpulse | public | yes | to decide (open question 1) | yes | 90% lines | — |
| Ostomate2 | bhelco1/Ostomate2 | public | yes | yes: `shared` domain | yes | 91% lines `shared`, 93% lines `composeApp` | 95% `:shared:pitestDomain` |
| routeserve | bhelco1/routeserve | private | yes | to decide (open question 1) | yes | 80% lines and branches, each workspace | — |
| atpr | bhelco1/atpr | private | yes | to decide | yes | none yet | — |
| bobby-dashboard | bhelco1/bobby-dashboard | public | to decide (open question 2) | no | yes | none yet | — |
| ostomate-web-dashboard | bhelco1/ostomate-web-dashboard | private | yes | no | no (`AGENTS.md` forbids delegation) | none yet (open question 3) | — |

## Exceptions

None recorded.
