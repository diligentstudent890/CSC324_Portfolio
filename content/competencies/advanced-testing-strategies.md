+++
title = "Advanced testing strategies"
category = "Verification"
weight = 4
+++

## Would the tests catch a hard-coded hour?

In [my PR #23](../../evidence/index.html#pr-23), I specified that students could choose 15–240 minutes and that the app should refresh availability after a booking conflict. Codex implemented the frontend client and its Node tests against [Mitch Paiva’s Flask API](../../evidence/index.html#pr-22). The mutation experiment below was a separate Codex run on 15 December 2026.

**Control run** · [52 of 52 frontend tests passed](../../evidence/files/frontend-tests.txt). The [six reservation tests](../../evidence/files/reservation-coverage.txt) executed every line and function in `reservations.js`, with 88.89% branch coverage. Replacing the requested duration with a constant still let all 52 tests pass.

```diff
- body: { room_id: roomId, minutes },
+ body: { room_id: roomId, minutes: 60 },
```

[Client, line 31](../../evidence/index.html#reservation-client) · The [original POST test, lines 550–563](../../evidence/index.html#reservation-tests), requests 60 minutes and expects 60 minutes. Both implementations produce exactly that payload. Sending 15 minutes makes the difference observable.

## Six changes, one at a time

The [test helpers](../../evidence/index.html#reservation-helpers) substitute a controlled `fetch` response and restore the original with `t.after`. That gives the tests two places to look for a mistake, the request leaving the client and the data the client accepts on return. For each row, the script changed one expression in a clean copy and reran the suite. **Caught** means at least one test failed on that change.

| Deliberate change in `reservations.js` | Original 52 | With two extra tests |
| --- | --- | --- |
| Line 31 · add one minute | Caught | Caught |
| Line 31 · always send 60 | Missed | Caught |
| Line 36 · ignore the returned room’s ID | Caught | Caught |
| Line 36 · ignore the reservation’s room ID | Missed | Caught |
| Line 14 · allow a timestamp without a UTC marker | Caught | Caught |
| Line 45 · accept a reservation after cancellation | Caught | Caught |
| **Changes detected** | **4 / 6** | **6 / 6** |

**The second miss** · The response contains two room IDs. [Lines 622–623](../../evidence/index.html#reservation-tests) change only `room.room_id`. The other half of the guard can disappear without breaking that test.

```js
if (validatedReservation.room_id !== roomId || updatedRoom.room_id !== roomId) {
  throw new Error(INVALID_RESERVATION);
}
```

[`frontend/src/lib/reservations.js`, lines 36–38](../../evidence/index.html#reservation-client) · The extra case requests room 1, keeps the returned room at 1 and sets only `reservation.room_id` to 2. Accepting that response would let the room card and the active booking disagree.

## Two additional checks

```js
test('reserveRoom sends a 15-minute request unchanged', async (t) => {
  replaceFetch(t, async (_path, options) => {
    assert.deepEqual(JSON.parse(options.body), { room_id: 1, minutes: 15 });
    return jsonResponse({ reservation, room: reservedRoom }, 201);
  });
  await reserveRoom(1, 15);
});

test('reserveRoom rejects a mismatched reservation even if the room matches', async (t) => {
  replaceFetch(t, async () =>
    jsonResponse({ reservation: { ...reservation, room_id: 2 }, room: reservedRoom }, 201),
  );
  await assert.rejects(reserveRoom(1, 60), /invalid reservation/);
});
```

**Control with both additions** · 54 of 54 passed on unchanged code. These two tests ran in temporary copies only. The six changes were handpicked for this client, so the result applies to those six cases.

**Where I would reuse this check** · My first example tested the most ordinary booking, an hour. It also made the input indistinguishable from a plausible default. For a future extension feature, I would keep the same room and vary the minutes, then keep the same duration and vary the room ID. Each failure would tell me which part of the request the client had lost. A simulated `409` can verify that the client preserves the server’s status and message. Determining which of two simultaneous bookings succeeds requires two sessions against the backend.

## Project evidence

- [My PR #23 · original 34-test run and browser checks against Flask](../../evidence/index.html#pr-23) · [Team roles and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)
- [`frontend/src/lib/reservations.js`, lines 1–47](../../evidence/index.html#reservation-client) · [`frontend/tests/api.test.js`, lines 67–86](../../evidence/index.html#reservation-helpers) and [531–631](../../evidence/index.html#reservation-tests)
- [Mutation results for every run](../../evidence/files/reservation-mutations.json) · [Coverage output](../../evidence/files/reservation-coverage.txt) · [Python script and additional tests](../../evidence/files/reservation-check.py.txt)

**Reproduction** · Python 3, Node 24.22.3, [revision `de3e60b`](../../evidence/index.html#commit-de3e60bd3818). Run from the repository root with the downloaded script and a fresh output directory.

```sh
python3 reservation-check.py.txt . ./reservation-results
```
