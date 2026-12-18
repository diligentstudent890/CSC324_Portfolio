+++
title = "Testing infrastructure"
category = "Verification"
weight = 4
+++

## My local tests passed. GitHub couldn’t find the lockfile.

When I pushed [my inventory change, `248dc74`](../../evidence/index.html#commit-248dc74b4573), GitHub Actions reported a failure while setting up the npm cache, before the runner could check my room-count assertions. In a [local replay of that revision](../../evidence/files/ci-diagnosis.txt) from `frontend/`, all 11 tests passed. The [original workflow](../../evidence/index.html#ci-old-node) ran from the repository root, where there was no npm lockfile and [the test script deliberately exited with code 1](../../evidence/index.html#ci-root-package).

**October 29, UTC** · [Run 40799147565, Node 22 job](../../evidence/files/ci-diagnosis.txt)

```text
Dependencies lock file is not found in /home/runner/work/room-reserve/room-reserve.
```

I used Codex to [document the directory, lockfile and commands](../../evidence/index.html#frontend-integration-md-248dc74-l31-44). Mitch Paiva maintained the workflow and made [two complementary changes in `6338215`](../../evidence/index.html#commit-633821542bad). The distinction mattered because fixing only the shell’s working directory would still leave the caching action looking in the wrong place.

In [the corrected workflow, lines 14–47](../../evidence/index.html#ci-front-fix), I can trace each setting to a different step.

- **Shell commands.** `defaults.run.working-directory` points to `frontend`. The install, test and build commands now select the React package.
- **Caching.** `actions/setup-node` uses `cache-dependency-path` to find `frontend/package-lock.json` and calculate its npm cache key.

## One command locally and on every PR

After installing dependencies with `npm ci` in `frontend/`, I run **`npm test`**. The [package script](../../evidence/index.html#frontend-package-json-de3e60b-l6-11) expands to `node --test tests/*.test.js`, so a new matching file joins the suite automatically. On [pushes and pull requests](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l6-16), each Node 22 and 24 job performs a clean install, runs that same command, builds with Vite and audits production dependencies.

On [my signup PR #25](../../evidence/index.html#pr-25), [both jobs passed the same 39 tests and built the app](../../evidence/files/ci-diagnosis.txt). I could now distinguish a broken install, a failing assertion and a compilation failure by the step that stopped.

## A second failure exposed two assumptions in our tests

After [PR #29](../../evidence/index.html#pr-29) merged, [backend run 46995771806](../../evidence/index.html#run-46995771806) reported one setup error in 43 tests. The traceback ran from `setUpModule` at line 158 to `build_test_database` at line 114. The team had renamed `hssc_rooms.py` to `rooms_list.py`. Python could no longer import the data needed to populate the test database.

[`backend/tests/test_app.py` before](../../evidence/index.html#ci-old-seed) and [after the repair](../../evidence/index.html#ci-new-seed), lines 114–117

```diff
-    from hssc_rooms import HSSC_ROOMS
+    from rooms_list import ROOMS_LIST

     with seed.connect(TEST_DATABASE) as repo:
-        seed.seed(repo, HSSC_ROOMS)
+        seed.seed(repo, ROOMS_LIST)
```

The traceback saved us from debugging the Flask room route before its tests could even run. Mitch also caught a separate assumption in the [empty-building test](../../evidence/index.html#ci-old-empty). Noyce now had [17 rooms](../../evidence/index.html#ci-noyce-seed). [PR #30](../../evidence/index.html#pr-30) switched that case to JRC, preserving the [difference between a known building with zero rooms and an unknown name that returns 404](../../evidence/index.html#ci-new-empty). The [next run passed 163 tests](../../evidence/index.html#run-47005398389). I would give that test its own empty building so another campus expansion won’t invalidate it.

## Project evidence

- [Four Actions log excerpts with timestamps](../../evidence/files/ci-diagnosis.txt) · [original frontend failure](../../evidence/index.html#run-40799147565) · [passing PR check](../../evidence/index.html#run-44438493630)
- [Node matrix and build steps](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43) · [my CI handoff](../../evidence/index.html#frontend-integration-md-248dc74-l31-44)
- [Team roles and AI assistance with the frontend, tests and CI](../../evidence/index.html#readme-md-de3e60b-l161-179)
