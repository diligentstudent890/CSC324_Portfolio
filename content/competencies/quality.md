+++
title = "Quality"
category = "Engineering"
weight = 8
+++

## How much can a student trust “Open”?

Room Reserve is strongest at deciding who gets a room. It is weaker at keeping every student’s screen up to date. The database can correctly refuse a second booking while the app still shows a green **Open** badge. For a student about to walk across campus, both decisions matter. That makes a small, supervised pilot the most defensible next step. Wider use would need better recovery from partial failures and stronger tests across the three layers.

**My contribution** · I specified how students reserve rooms, which controls only admins can use, and how the app should handle a reservation conflict. I also documented [why the client groups the three HSSC wings and counts individual rooms](../../evidence/index.html#frontend-integration-md-248dc74-l21-25). Codex helped implement the React client and tests, then prepared this technical review and the browser checks below. [Mitch Paiva and Myles Bohrer-Purnell](../../evidence/index.html#readme-md-de3e60b-l161-179) owned the backend and database respectively. Mitch also maintained CI and used Claude Code for the backend, verification and accessibility work.

## What holds up under pressure

**A reservation has one winner.** A student can leave a room card open while someone else books it. Even if the first availability check is out of date, the [database update](../../evidence/index.html#quality-claim) checks the room again as it writes. [A unique constraint](../../evidence/index.html#quality-one-room) also prevents an account from holding two rooms.

```python
.where(
    (room.c.room_id == room_id)
    & (room.c.status == "Open")
    & room.c.user_reserved.is_(None)
)
.values(user_reserved=account_id, reserved_until=ends_at)
```

[`backend/src/reservations.py`, lines 88–93](../../evidence/index.html#quality-claim) · In the [stale-read regression test](../../evidence/index.html#quality-stale-read), Alice has room 1 when Bobby’s lookup still says Open. Bobby receives a 409 and Alice keeps the room. The test deliberately substitutes an old read. Running two independent database sessions at the same time remains a separate check.

**The room list can explain its totals.** My [inventory change](../../evidence/index.html#commit-248dc74b4573) kept wing names in the API and grouped them for navigation. [The regression fixture](../../evidence/index.html#quality-counts) supplies a summary of 999 rooms and −2 open alongside one open room. The [client](../../evidence/index.html#frontend-src-lib-api-js-de3e60b-l69-95) checks for duplicate IDs and counts the rows, so the HSSC total agrees with the one room a student can actually select.

**Old requests cannot silently replace a newer refresh.** [`useCampus`](../../evidence/index.html#quality-refresh) cancels its previous request and checks which refresh finished before publishing data. [`useReservation`](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105) also stops a pending read before a booking change and refreshes both views at expiry. Keeping these decisions in hooks gives the list and room dialog a common source of state.

## One failed building can affect the whole campus

In a [controlled Playwright run](../../evidence/files/quality-refresh.json), the three HSSC wings returned successfully and Noyce returned HTTP 503. On first load the app offered a retry and showed no cards. After one successful load, the same failure had a different effect. The client kept the last complete list and showed its sync time.

{{< screen-pair
  first="quality-offline"
  firstAlt="The failed refresh shows a warning, an Offline label, and the last known status of N1120 as Open with one open common room."
  firstCaption="Failed refresh · HSSC returned Taken for N1120. The screen retained the previous Open badge and warned that the data was old."
  second="quality-recovered"
  secondAlt="After retrying, N1120 reads Taken. The common room count changes to zero open and the connection indicator reads Connected."
  secondCaption="Successful retry · The filter stayed selected. N1120 and the open count changed together."
>}}

The [parallel requests](../../evidence/index.html#frontend-src-lib-api-js-de3e60b-l69-95) prevent a missing wing from looking like an empty floor. They also make Noyce a dependency of every HSSC refresh. A better boundary is one complete result per displayed building. Keep the three HSSC wings together, timestamp each building separately and leave stale buildings out of the live total.

## What the automated checks establish

[All four CI jobs passed on `de3e60b`](../../evidence/files/quality-ci.txt). Each result answers a different question.

| Check | Evidence and limits |
| --- | --- |
| Repeatable builds | [Node 22 and 24](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43) each passed the same 52 tests and built the app from the lockfile. The [local coverage run](../../evidence/files/frontend-tests.txt) reached 96.93% of lines in ten loaded library files. It omitted the React screens and all three hooks. |
| Backend behavior | 193 tests passed with MySQL 8.4. [Coverage settings](../../evidence/index.html#quality-coverage) require 100% for `backend/src`, with explicit exclusions. The measured 703 statements and 144 branches exclude the separate database package. |
| Agreement with a specification | The [Lean workflow](../../evidence/index.html#quality-proof) regenerates the sign-up decision table. [Python tests](../../evidence/index.html#quality-model-check) make 330 comparisons across 198 rows, including the exact instant of expiry. This checks one decision rule. Database timing and delivery of email still need integration checks. |
| Local checks | [Mitch’s backend script](../../evidence/index.html#quality-local-checks) runs the tests, coverage, Ruff, type checks and dependency checks with one command. It reports skipped proofs if Lean is missing. The CI proof job closes that gap. Strict type checking currently covers two modules. |
| Review and maintenance | [A failing build after PR #29](../../evidence/index.html#run-46995771806) caught a stale import. The repair also addressed a test that assumed Noyce was empty. [PR #30](../../evidence/index.html#pr-30) restored the build. A dedicated empty fixture would keep the test independent of future campus changes. |

## What to fix first

If I were making the case for my work, I would start with the room-count regression. I can explain why the screen was wrong, point to a test that recreates the disagreement and show which layer now owns the decision. I would apply that same standard first to booking consistency. A delayed list can be refreshed. A partially saved booking can leave two students acting on conflicting information.

1. **Make a booking one database transaction.** The [route](../../evidence/index.html#quality-booking-route) saves the claim before a [separate commit](../../evidence/index.html#quality-room-counter) changes the status and building count. A failure in between could leave a held room marked Open. Move all three writes into one transaction and interrupt it in a test. After rollback, the holder, status and count should all match their starting values.
2. **Keep healthy buildings current.** Repeat the Noyce failure with the [same nine rooms](../../evidence/files/filter-rooms.json). N1120 should update to Taken immediately while Noyce alone shows its last successful sync. Then fail one HSSC wing and verify that the other two never appear as a complete building.
3. **Test the paths students use.** The [mutation run](../advanced-testing-strategies/index.html) caught four of six changes until two extra tests covered the remaining cases. Bring those tests into CI. Add a browser check for the [three observed focus losses](../../evidence/files/room-navigation.json) so closing a room dialog returns focus to the card that opened it.
4. **Give Saved rooms one owner in the client.** In the 847-line `App.jsx`, [loading and cancellation](../../evidence/index.html#quality-saved-read) sit far from [saving and removal](../../evidence/index.html#quality-saved-write). Extract them into `useSavedRooms`. Test switching accounts while a save is pending and verify that a late response never changes the new account’s list.

## Project evidence

- [My frontend PR #23](../../evidence/index.html#pr-23) · [Mitch’s backend PR #22](../../evidence/index.html#pr-22) · [Team roles and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)
- [`frontend/src/lib/useCampus.js`, lines 18–53](../../evidence/index.html#quality-refresh) · [`frontend/tests/api.test.js`, lines 184–207](../../evidence/index.html#quality-counts) · [Recorded browser states and responses](../../evidence/files/quality-refresh.json)
- [`backend/src/app.py`, lines 344–357](../../evidence/index.html#quality-booking-route) · [`backend/src/reservations.py`, lines 80–97](../../evidence/index.html#quality-claim) · [`db/src/abstractQueries.py`, lines 133–160](../../evidence/index.html#quality-room-counter)
- [CI run and job IDs, commands and results](../../evidence/files/quality-ci.txt) · [Verification tests, lines 27–58](../../evidence/index.html#quality-model-check) · [Project revision](../../evidence/index.html#commit-de3e60bd3818)
