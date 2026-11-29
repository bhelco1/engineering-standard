# engineering-standard

The single source of the engineering rules every reporting project follows (tests, CI gates, merging, agent-run work), with each project's profile and dated conformance surveys. Current phase: v1 accepted 2026-11-29; rolling it out project by project (`STATUS.json`).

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

## Running the rollout

This repo's session is the orchestrator for the rollout (rule 8.5). Where things stand and what waits on Bobby is in `STATUS.json`; the order is the latest survey's rollout list.

- One PR per project, in that project's repo, built by a worker, never by this session. Prefer the `cross-repo-handoff` skill: it runs the worker as a session in the target repo, so that repo's own `CLAUDE.md` loads. Then review the PR against the standard with the `agent-pr-loop` checklist and rerun its checks yourself.
- A worker you dispatch with the Agent tool works in a fresh clone in the scratchpad, never in a worktree inside another repo, because test runners pick up the duplicate files.
- Merge only with Bobby's go-ahead (rule 7.4). After a project's PR merges, record its new state in a dated note under `conformance/`, not by editing an earlier survey.
- Changes to bobby-dashboard keep its Projects and Testing results pages and their data; testpulse is in addition to them, never a replacement.

## Gotchas

- Sessions started in another repo carry that repo's rules and memory, not this one's. Run standard and rollout work from a session started here.
- bobby-dashboard's `deploy.sh` runs `git add -A`, commits and pushes `main`, so it sweeps up any uncommitted file and will fail once branch protection is on. Turn protection on only after the decision on `deploy.sh` in `STATUS.json` is made and carried out.
