+++
title = "Advanced testing strategies"
category = "Verification"
weight = 4
+++

## Would a 15-minute booking really last 15 minutes?

One of our [Node tests](../../evidence/index.html#reservation-tests) requested 60 minutes and checked for 60 in the outgoing JSON. A client that always sent an hour could pass that test. I wanted to follow a choice from the student’s tap through the HTTP request to the confirmation on screen.

I specified the duration choices and conflict behavior for [frontend PR #23](../../evidence/index.html#pr-23). Codex implemented the client and wrote and ran this separate **Playwright browser suite** for the portfolio. It exercises the production React build at [`de3e60b`](../../evidence/index.html#commit-de3e60bd3818) in Chrome 159 with a 390 × 844 viewport. The [test script](../../evidence/files/booking-browser.js.txt) supplies account and room responses locally, so the tests can change a room’s status at precisely the moment a student presses Reserve.

{{< screen-pair
  first="request-15"
  firstAlt="N1120 is Open. The duration control shows 15 minutes selected before the student submits."
  firstCaption="The request test starts with 15 minutes selected in the actual React form."
  second="booking-conflict"
  secondAlt="N1120 now shows Taken and explains that someone else reserved the room. The reservation form is gone."
  secondCaption="In a separate conflict test, the same panel removes the form and explains who got the room."
>}}

## Two ways the same request can fail

In each case I start with N1120 open. Playwright [intercepts the POST](../../evidence/index.html#pw-reservation-route) and records its JSON. The test compares the submitted values with the selection, then checks that the returned timestamp reaches the rendered `time` element. Checking the timestamp alone would miss the hard-coded hour because the fake server calculates its reply from whatever the client sends.

[`booking-browser.js`, lines 101–103](../../evidence/index.html#pw-reservation-assertions)

```js
const wire = result.sent[0];
check(wire.room_id === 1 && wire.minutes === expected,
  'expected room 1 for ' + expected + ' min, got ' + JSON.stringify(wire));
```

The two `409` cases return the same status but demand different interfaces. When someone else wins N1120, the room must say Taken. When the student already holds A2240, the panel must offer a way to open **that** booking. In both cases the test checks the server message, [both refresh requests](../../evidence/index.html#booking-conflict) and the disappearance of the invalid submit action.

## What the suite caught

| Cases | Observable behavior | Pass |
| --- | --- | ---: |
| Times and 30 min default | Button selection, outgoing room and minutes, returned time and Taken status agree. | 8/8 |
| Wait and cancel | A held response disables editing. Cancelling from the list sends DELETE, removes the banner and reopens the room. | 2/2 |
| Two 409s | Each response leads to the right recovery path. | 2/2 |
| 401 and 503 | A 401 sends the student to login. A 503 lets them retry successfully. | 2/2 |
| Invalid replies | A wrong booking ID, a wrong room ID or a missing UTC marker each produces an error with no confirmation time. | 3/3 |

**17/17 passed on the original build.** To check the strength of the assertions, Codex changed [`reservations.js`, line 31](../../evidence/index.html#reservation-client) to send `minutes: 60` in a temporary build. Of the seven explicit choices, **six failed**. Only the 60-minute case passed. The [recorded payloads](../../evidence/files/booking-browser-results.json) explain every failure.

My [earlier mutation experiment](../../evidence/files/reservation-mutations.json) caught four of six selected faults with 52 Node tests and all six after adding two probes. I would keep those fast checks for request validation and use Playwright for changes that cross components, such as extending a booking from one view and ending it from another. A real race between two accounts still needs independent sessions against Flask and MySQL.

## Project evidence

- [Runnable Playwright script](../../evidence/files/booking-browser.js.txt) · [setup and reproduction steps](../../evidence/files/booking-browser-run.txt) · [original and altered runs](../../evidence/files/booking-browser-results.json)
- [Chrome configuration](../../evidence/files/booking-chrome.json) · [seven-case control script](../../evidence/files/booking-hour-control.js.txt)
- [Route handling](../../evidence/index.html#pw-reservation-route) · [browser assertions](../../evidence/index.html#pw-reservation-assertions) · [duration controls](../../evidence/index.html#booking-duration-form) · [API validation](../../evidence/index.html#reservation-client)
- [Original Node test helpers](../../evidence/index.html#reservation-helpers) · [reservation tests](../../evidence/index.html#reservation-tests) · [coverage](../../evidence/files/reservation-coverage.txt) · [mutation script](../../evidence/files/reservation-check.py.txt)
- [Mitch’s Flask PR #22](../../evidence/index.html#pr-22) · [team roles and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)
