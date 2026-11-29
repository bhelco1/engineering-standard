# engineering-standard

The single source of the engineering rules every reporting project follows (tests, CI gates, merging, agent-run work), with each project's profile and dated conformance surveys. Current phase: v1 draft, awaiting Bobby's acceptance (`STATUS.json`).

## Read first

- `STANDARD.md`: the rules and how versions change.
- `projects.md`: profiles, floors, exceptions.
- `conformance/`: dated surveys; the latest is the rollout list.
- The [testpulse reporting standard](../testpulse/docs/reporting-standard.md), which `STANDARD.md` adopts.

## Rules

- A change to a MUST or SHOULD is a new version with a changelog row (STANDARD.md section 1), because projects conform to a named version.
- Every rule names why it exists and what enforces it, so a rule nobody can check is not added.
- Facts in a survey come from the repo or the GitHub API on the day, never from memory or another doc, because docs drift. A survey is never edited after the fact; the next one is a new file.
- Changes to another project to bring it into conformance are made in that project's repo under its own rules.
