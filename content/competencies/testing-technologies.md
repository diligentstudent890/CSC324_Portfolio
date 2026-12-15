+++
title = "Testing technologies"
category = "Verification"
weight = 5
+++

## Testing a request that never finishes

A student can leave the room list while a refresh is still running. The server can also stop answering. Both events interrupt a request, but they mean different things to the student. Closing a view should be quiet. A timeout should explain why the data could not load.

I wanted those cases to be testable without relying on a flaky connection. In [my inventory work](../../evidence/index.html#commit-248dc74b4573), I used Codex to implement cancellation and the Node tests around it. Mitch later added a [virtual clock test](../../evidence/index.html#clock-signup) when registration began waiting for email. I used that test as a comparison for the timeout logic shared with the room list. [Team credits](../../evidence/index.html#readme-md-de3e60b-l161-179)

## Controlling the order of events

The [test double for `fetch`](../../evidence/index.html#clock-cancellation) gives me a request that stays pending until its signal fires. I can cancel at a precise point and check what happened on both sides of the call. An already canceled request must make zero network calls. For an active request, the underlying fetch must stop and the caller must receive the very same error object it supplied.

```js
const request = loadCampus({ signal: controller.signal });
controller.abort(reason);

await assert.rejects(request, (error) => error === reason);
assert.equal(fetchSignal.aborted, true);
```

That last assertion matters. A wrapper could reject its own promise and leave the original request running. Testing only the rejection would let that mistake pass. The [fixture cleanup](../../evidence/index.html#reservation-helpers) restores the original `fetch` after each test so the next case starts clean.

## What the clock showed

Node’s `t.mock.timers` advances a simulated clock while the test controls the responses. In Mitch’s test, the normal login request times out at the first four-second checkpoint while registration is still pending. The test then advances another sixteen seconds. That establishes the order, but it leaves a gap. A registration deadline of ten seconds would satisfy those same two observations.

I wanted to know exactly where the behavior changed. Codex ran [three additional checks](../../evidence/files/deadlines.test.mjs.txt) against a temporary copy of `de3e60b`. The first two advance to one millisecond before the deadline, check the signal, then advance one more millisecond.

| Operation | Earlier observation | Later observation |
| --- | --- | --- |
| Load inventory | 3,999 ms · pending | 4,000 ms · timed out |
| Register | 19,999 ms · pending | 20,000 ms · timed out |
| Request that already succeeded | Result returned | 4,001 ms · signal still active |

All [three original timing and cancellation tests](../../evidence/files/inventory-and-timing.txt) and [three temporary checks](../../evidence/files/deadline-checks.txt) passed. These are simulated deadlines. They tell me when the client stops waiting. Measuring mail delivery would require a separate end-to-end test.

## Where I would use it next

The [reservation expiry timer](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105) is my next candidate. I would control both `Date.now()` and `setTimeout`, replace a booking before its original expiry, then advance through both deadlines. The old timer should stay silent. At the new deadline, the app should refresh the booking and inventory once each. I would keep a browser check for what the student actually sees when those requests finish.

## Project evidence

- [`frontend/tests/api.test.js`, lines 67–86](../../evidence/index.html#reservation-helpers), [249–278](../../evidence/index.html#clock-cancellation) and [365–395](../../evidence/index.html#clock-signup)
- [`frontend/src/lib/apiRequest.js`, lines 21–47](../../evidence/index.html#clock-controller) · [`frontend/src/lib/auth.js`, lines 14–28](../../evidence/index.html#clock-register)
- [Node 25.9.0 test output](../../evidence/files/deadline-checks.txt) · [Temporary test source](../../evidence/files/deadlines.test.mjs.txt) · [The separate mutation experiment](../advanced-testing-strategies/index.html)
