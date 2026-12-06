# Projects

Each project's profile (STANDARD.md section 2), the floors it enforces, and its exceptions (section 10). A floor here mirrors the project's own test configuration, which is what enforces it; when they differ, the configuration is right and this file is out of date.

| Project | Repo | Visibility | unit-testable | domain core | Coverage floor | Mutation floor |
|---|---|---|---|---|---|---|
| testpulse | bhelco1/testpulse | public | yes | yes: `lib/stats`, `lib/parsers`, `lib/ingest` | 90% lines | to set (Stryker approved) |
| Ostomate2 | bhelco1/Ostomate2 | public | yes | yes: `shared` domain | 91% lines `shared`, 93% lines `composeApp` | 95% `:shared:pitestDomain` |
| routeserve | bhelco1/routeserve | private | yes | yes: `packages/shared` | 80% lines and branches, each workspace | — |
| atpr | bhelco1/atpr | private | yes | to decide | none yet | — |
| bobby-dashboard | bhelco1/bobby-dashboard | public | no: inline JavaScript, no build step | no | — | — |
| ostomate-web-dashboard | bhelco1/ostomate-web-dashboard | private | yes | no | none yet (`coverage.py` approved, CI only) | — |
| Fuelway | bhelco1/fuelway | public | yes | no (none declared; Bobby's call to revisit) | 97% lines, 84% branches (`src/core`, `mobile/bridge-core.js`) | — |

## Exceptions

None recorded.
