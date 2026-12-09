+++
title = "Collaboration"
category = "Engineering"
weight = 12
+++

## Team changes across the frontend boundary

| Instance | How I worked with my teammates |
| --- | --- |
| Room-count bug · [`248dc74`](../../evidence/index.html#commit-248dc74b4573) and [`e12dc8f`](../../evidence/index.html#commit-e12dc8f409ce) | I kept my fix in the client. I used Codex to document the stale database counters and add a regression test. Myles updated the database’s add/remove helpers. [Bug report, `frontend/INTEGRATION.md`, lines 21–25](../../evidence/index.html#frontend-integration-md-248dc74-l21-25) |
| Reservation PR · [#22](../../evidence/index.html#pr-22) and [#23](../../evidence/index.html#pr-23) | Mitch supplied the backend contract. I specified the student and admin flows, asked Codex to integrate with Mitch’s branch, and approved opening the frontend PR. Codex implemented the hook and tested reservation, cancellation and expiry against Flask. |
| CI handoff · [failed root run](../../evidence/index.html#run-40799147565) and [`6338215`](../../evidence/index.html#commit-633821542bad) | I left the CI configuration to Mitch. In [my handoff, lines 31–44](../../evidence/index.html#frontend-integration-md-248dc74-l31-44), I used Codex to document where the install command was running and which frontend lockfile to use. Mitch moved the workflow to that directory. |
| iPhone layout and rollback · [#31](../../evidence/index.html#pr-31) and [#32](../../evidence/index.html#pr-32) | I requested the safe-area change, which Codex implemented across three stylesheets. Mitch reverted the merged change and showed me how to restore it by reverting his PR. |

**Room-count regression** · `frontend/tests/api.test.js` at `248dc74`, lines 145–158. The fixture supplies `room_count: 999` and `open_count: -2` alongside one open room. [Original test](../../evidence/index.html#frontend-tests-api-test-js-248dc74-l145-158)

```js
const result = await loadCampus();

assert.deepEqual(result.buildings, [{ name: 'HSSC', room_count: 1, open_count: 1 }]);
assert.deepEqual(result.rooms, [northCommon]);
```

## iPhone safe-area change and rollback

> Apply iPhone safe-area insets to page content, navigation, notifications, room dialogs, and campus map cropping. — [My PR #31](../../evidence/index.html#pr-31)

> To restore it later, revert this PR instead. — [Mitch Paiva’s note to me in PR #32](../../evidence/index.html#pr-32)

## Project evidence

- Room-count bug · [my report](../../evidence/index.html#frontend-integration-md-248dc74-l21-25) · [frontend count calculation](../../evidence/index.html#frontend-src-lib-api-js-248dc74-l101-109) · [regression test with stale counts](../../evidence/index.html#frontend-tests-api-test-js-248dc74-l145-158) · [Myles’s add/remove room counter change](../../evidence/index.html#commit-e12dc8f409ce)
- Reservation API handoff · [Mitch’s backend PR #22](../../evidence/index.html#pr-22) · [my frontend PR #23 and verification notes](../../evidence/index.html#pr-23)
- CI working directory · [my handoff](../../evidence/index.html#frontend-integration-md-248dc74-l31-44) · [original root workflow failure](../../evidence/index.html#run-40799147565) · [Mitch’s frontend workflow change](../../evidence/index.html#commit-633821542bad)
- [Team review rotation · `dox/Sprint2Planning.pdf`, p. 2](../../evidence/index.html#sprint2planning-p2)
