+++
title = "Testing infrastructure"
category = "Verification"
weight = 4
+++

## Local and pull request checks

**Local command** · `frontend/package.json`, line 9 · Node’s built-in test runner. [npm scripts](../../evidence/index.html#frontend-package-json-de3e60b-l6-11)

```sh
cd frontend
npm test
```

**Build validation** · GitHub Actions runs on pushes and pull requests, with `frontend/` as the working directory. Each Node 22 and 24 job runs `npm ci`, `npm test` and `npm run build`. [`.github/workflows/frontend.yml`, lines 6–16](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l6-16) and [lines 18–43](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43)

I used Codex to document the working directory and lockfile that CI needed in [my frontend handoff, lines 31–44](../../evidence/index.html#frontend-integration-md-248dc74-l31-44). Mitch implemented the [workflow change in `6338215`](../../evidence/index.html#commit-633821542bad). My signup changes passed the [frontend check on PR #25](../../evidence/index.html#run-44438493630).

## The Noyce test fixture

> the "building with no rooms" test used Noyce, which now has 17 rooms, so it uses JRC instead. — [Mitch Paiva, PR #30](../../evidence/index.html#pr-30)

| Backend validation on `main` | Recorded change |
| --- | --- |
| [Failed run after #29](../../evidence/index.html#run-46995771806) | Myles renamed the room list and added Noyce rooms. The tests still imported the old name and used Noyce as their empty-building fixture. [Data change in #29](../../evidence/index.html#pr-29) |
| [Passing run after #30](../../evidence/index.html#run-47005398389) | Mitch updated the test import and switched the empty-building case to JRC. His PR reports 163 passing backend tests. [Fix in #30](../../evidence/index.html#pr-30) |

## Where automation saved us time

I can run the entire frontend suite with one command because Node discovers the test files from the package script. The same command runs in both CI jobs after a clean install. That matters when a change works on my laptop because of a package I already have, or when one of the supported Node versions handles a test differently.

The Noyce incident showed me the value of a failing check even after a merge. The first error named the missing `hssc_rooms` module, so the team could start with the test setup before investigating a room lookup in the app. In the same repair, Mitch moved the empty-building case to JRC. The next run supplied a repeatable check of the repair without asking everyone to reseed a database and search the interface by hand.

## Project evidence

- [package.json · npm test and production build](../../evidence/index.html#frontend-package-json-de3e60b-l6-11)
- [Frontend workflow · push, pull_request and working directory](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l6-16) · [Node matrix, clean install, tests and build](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43)
- [My signup PR #25](../../evidence/index.html#pr-25) · [frontend PR check](../../evidence/index.html#run-44438493630)
- [PR #29 · room data rename and Noyce seed](../../evidence/index.html#pr-29) · [failing backend run on main](../../evidence/index.html#run-46995771806)
- [PR #30 · Mitch’s test fixture changes](../../evidence/index.html#pr-30) · [passing backend run on main](../../evidence/index.html#run-47005398389)
- [Team disclosure of Claude Code assistance with tests and CI · `README.md`, lines 170–179](../../evidence/index.html#readme-md-de3e60b-l161-179)
