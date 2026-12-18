+++
title = "Collaboration"
category = "Engineering"
weight = 12
+++

## Why a locked room could trigger demo data

I documented a counting bug for Myles Bohrer-Purnell in [`frontend/INTEGRATION.md`, lines 21–25](../../evidence/index.html#frontend-integration-md-248dc74-l21-25). A room changing from Taken to Locked was already unavailable. Our [October SQLite code](../../evidence/index.html#count-old-update) subtracted one anyway. With a single room, I can explain the error by comparing the stored count with the number of rows whose status is Open.

| Status | Open rows | Before | After |
| --- | ---: | ---: | ---: |
| Start Open | 1 | 1 | 1 |
| Mark it Taken | 0 | 0 | 0 |
| Change Taken to Locked | 0 | −1 | 0 |
| Reopen it | 1 | 0 | 1 |

**Why I needed to talk to the database owner.** The negative count also explained a surprising symptom in my part of the project. The [old client](../../evidence/index.html#count-old-validator) rejected the entire building response before requesting any rooms. Its [error handler](../../evidence/index.html#count-old-fallback) then substituted demo data. A student could see a perfectly plausible list of rooms that had nothing to do with the current inventory.

## Two fixes, one rule

**My frontend change.** In [`248dc74`](../../evidence/index.html#commit-248dc74b4573), I kept the building names necessary for the request and stopped treating the stored totals as a condition for loading rooms. Codex helped implement the change, document the failing transition and write the regression test. The client already knew how to count rows. My fix let it reach those rows, [check for duplicate IDs and combine the three HSSC wings](../../evidence/index.html#count-new-client) before displaying the totals.

[`frontend/tests/api.test.js`, lines 145–158](../../evidence/index.html#frontend-tests-api-test-js-248dc74-l145-158) · I used deliberately inconsistent input to make it obvious which source the UI believed.

```js
path === '/api/buildings'
  ? [{ name: 'NHSSC', room_count: 999, open_count: -2 }]
  : [northCommon]
```

With this fixture the old client made one request and returned 15 demo rooms. The revised client also fetched `/api/buildings/NHSSC/rooms` and reported **one HSSC room, one open**. The values `999` and `−2` are test inputs. The negative count in the table came from running the database code.

**Myles’s database change.** Other clients could still read the bad total. In [`e12dc8f`](../../evidence/index.html#count-new-update), Myles corrected the write path so that the counter changes only when a room crosses the boundary between Open and unavailable.

```python
if new_status != current_status and (current_status == 'Open' or new_status == 'Open'):
```

Our commits were on parallel branches that came together in [`73a5d48`](../../evidence/index.html#count-merge). For this write-up, Codex [replayed all nine ordered pairs of statuses](../../evidence/files/integration-replay.txt) in temporary databases. Both directions between Taken and Locked failed before the repair. All nine passed after the merge. That check starts from a correct count, so I would still test database initialization separately.

## Three other handoffs

**Handling a lost reservation · [PR #22](../../evidence/index.html#pr-22) and [my PR #23](../../evidence/index.html#pr-23)**

A room could still look Open after someone else had booked it. Mitch defined the API errors. I specified separate student and admin controls and wanted the student to see why their request failed. Codex implemented my frontend change and checked booking, cancellation and expiry against Mitch’s branch. Keeping the selected room visible made it possible to explain the conflict where the student had just acted.

**Repairing the build · [my CI handoff](../../evidence/index.html#frontend-integration-md-248dc74-l31-44) and [`6338215`](../../evidence/index.html#commit-633821542bad)**

Mitch’s runner and my shell selected different npm packages. I documented the working directory and lockfile path so he could reproduce the local commands in Actions. He changed both the shell directory and cache lookup. The [check on my signup PR](../../evidence/index.html#run-44438493630) passed on both Node versions.

**Reversing a layout change · [PR #31](../../evidence/index.html#pr-31) and [PR #32](../../evidence/index.html#pr-32)**

I requested an iPhone safe-area change, which Codex implemented across three stylesheets. Mitch reverted it and explained how to restore it. The [tree comparison](../../evidence/files/rollback-comparison.txt) confirms an exact rollback, but the diff alone cannot settle which layout worked better on a phone. Next time I would include matched screenshots on the same device and orientation.

## Reviewing the signup contract after merge

I revisited Mitch’s [PR #24](../../evidence/index.html#pr-24) alongside [my PR #25](../../evidence/index.html#pr-25) with Codex. My review question was whether stricter signup rules could lock out an existing student. The [server](../../evidence/index.html#review-server) returns the first unmet rule. The [client](../../evidence/index.html#review-client) lists unmet rules in the same order, but [only enforces them during signup](../../evidence/index.html#signup-gate). The browser check in #25 confirmed an older password containing spaces could still log in. I would preserve that exact case alongside a signup rejection for the same password.

## Project evidence

- [My written bug report](../../evidence/index.html#frontend-integration-md-248dc74-l21-25) · [old validation](../../evidence/index.html#count-old-validator) · [revised validation](../../evidence/index.html#count-new-validator) · [grouped totals](../../evidence/index.html#frontend-src-lib-api-js-248dc74-l101-109)
- [Myles’s commit](../../evidence/index.html#commit-e12dc8f409ce) · [database condition](../../evidence/index.html#count-new-update) · [replay script](../../evidence/files/integration-replay.py.txt) · [results](../../evidence/files/integration-replay.txt)
- [Failed root workflow](../../evidence/index.html#run-40799147565) · [review assignments](../../evidence/index.html#sprint2planning-p2) · [team contributions and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)
