+++
title = "Code cleanliness"
category = "Development"
weight = 1
+++

## What stops a build before Vite runs?

I introduced [Prettier](../../evidence/index.html#prettier-config) with the original React frontend and added the campus refresh effect in [my inventory update](../../evidence/index.html#commit-248dc74b4573). In [my handoff](../../evidence/index.html#frontend-integration-md-248dc74-l31-44), I documented why the build needs to run from `frontend/`. Codex assisted with the frontend code and ran the checks below in temporary copies. Mitch Paiva maintained the backend and CI with help from Claude Code.

**Local build check** · Working copy based on `248dc74`, with the unmerged [ESLint configuration](../../evidence/index.html#local-eslint) and [npm scripts](../../evidence/index.html#local-scripts). The [merged frontend workflow](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43) runs tests and a Vite build. Its [package scripts](../../evidence/index.html#frontend-package-json-de3e60b-l6-11) omit the local lint hook.

```json
{
  "scripts": {
    "build": "vite build",
    "lint": "eslint . --max-warnings=0",
    "prebuild": "npm run lint"
  }
}
```

[`frontend/src/lib/useCampus.js`, lines 55–73](../../evidence/index.html#local-campus-effect) · The effect calls `refresh` when it mounts, then registers a timer and three event listeners. If the callback changes, React needs the dependency to clean up the old listeners and register the new ones. The lint check can detect the missing dependency even when the current callback is stable.

| `npm run build` in the local copy | ESLint | Vite |
| --- | --- | --- |
| Original `[refresh]` | Clean | Built |
| Change line 73 to `[]` | 1 warning, exit 1 | Did not start |
| Restore `[refresh]` | Clean | Built |

The rule `react-hooks/exhaustive-deps` reports a warning. The zero-warning threshold makes that finding fail `prebuild`. [Console output and file hashes](../../evidence/files/eslint-prebuild.txt) · Codex, 15 December 2026, ESLint 9.39.5, Vite 6.4.4.

## What the other checks catch

**Formatting** · In [my reservation PR #23](../../evidence/index.html#pr-23), the path constant on line 4 of [`reservations.js`](../../evidence/index.html#reservation-client) gives a small, repeatable check. Changing only the spacing, quotes and semicolon produced this diff when `npm run format` ran.

```diff
-const RESERVATION_PATH="/api/reservation"
+const RESERVATION_PATH = '/api/reservation';
```

Prettier changed exactly 1 of 29 files. The second check passed and every file matched its original hash. The script covers `src`, `vite.config.js` and `index.html`. The test directory falls outside that scope. [Before and after](../../evidence/files/prettier-repair.txt) · [Four revisions checked](../../evidence/files/prettier-check.txt)

**Team CI** · Mitch added [Ruff to the backend workflow](../../evidence/index.html#backend-lint-step). The [rules](../../evidence/index.html#backend-lint-rules) cover unused names, import order, likely bugs and missing documentation. The test exemption for docstrings keeps the rule focused on the application interface.

| Same Ruff 0.17.6 rules applied retrospectively | Missing docstrings |
| --- | ---: |
| `d988ad2` · before the documentation change | 52 |
| `a0b6eaa` · after the change | 0 |
| `de3e60b` · final project snapshot | 0 |

One finding mattered to the reservation flow. The name `record_daily_reset(at)` leaves the time zone unspecified. [The added docstring](../../evidence/index.html#reset-docstring) makes UTC explicit. Ruff verifies the presence of a docstring. Checking that the implementation actually stores the right time still takes a behavioral test.

## Where the checks still fall short

The most useful distinction for me was what I could safely let a tool fix. Prettier could restore the path constant without changing its value. A warning about `refresh` required me to inspect when React attaches and removes the listeners. I would want a reviewer to see that decision even if the code already looked consistent.

A clean format check and a successful build can coexist with stale event handlers. The next step for the shared frontend workflow is to run the local hook checks on pull requests, then add a test that mounts, unmounts and remounts the campus hook. A single window focus event should trigger exactly one refresh after the second mount. That would catch a listener left behind by the first mount.

## Project evidence

- [My frontend formatter · `frontend/.prettierrc.json`, lines 1–5](../../evidence/index.html#prettier-config) · [`frontend/package.json`, lines 6–11](../../evidence/index.html#frontend-package-json-de3e60b-l6-11)
- Local build · [`frontend/eslint.config.js`, lines 1–27](../../evidence/index.html#local-eslint) · [`frontend/package.json`, lines 6–14](../../evidence/index.html#local-scripts) · [`useCampus.js`, lines 55–73](../../evidence/index.html#local-campus-effect)
- Team checks · [`backend/ruff.toml`, lines 7–30](../../evidence/index.html#backend-lint-rules) · [`.github/workflows/backend.yml`, lines 72–75](../../evidence/index.html#backend-lint-step) · [Ruff comparison log](../../evidence/files/ruff-results.txt)
- [Project roles and AI assistance · `README.md`, lines 161–179](../../evidence/index.html#readme-md-de3e60b-l161-179)
