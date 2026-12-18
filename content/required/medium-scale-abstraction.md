+++
title = "Medium-scale abstraction"
category = "Development"
weight = 1
+++

## Reserve in the details panel, cancel from the list

I wanted a student to be able to book N1120, close its details and end the booking from the room list. If the panel owned the booking, closing it would destroy the state the list needed. I specified that flow and the conflict behavior in [my frontend PR #23](../../evidence/index.html#pr-23). Codex implemented the React hook and exercised it against [Mitch Paiva’s Flask branch](../../evidence/index.html#pr-22).

## What the two controls share

The abstraction I use is **one active reservation for the signed-in student**. [`App.jsx` calls `useReservation` once](../../evidence/index.html#frontend-src-app-jsx-de3e60b-l245-260) and passes its state and actions to the [list banner](../../evidence/index.html#reservation-banner) and the [room panel](../../evidence/index.html#frontend-src-app-jsx-de3e60b-l813-826). Calling the same custom hook independently in each component would reuse the code but create two independent copies of its state.

[`frontend/src/lib/useReservation.js`, lines 103–104](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105)

```js
reserve: (roomId, minutes) => mutate((options) => reserveRoom(roomId, minutes, options)),
end: () => mutate(endReservation),
```

The inner function remembers the room and duration. Passing a function lets `mutate` decide **whether and when** to start the request. Calling `reserveRoom` immediately would send the POST before the shared guard could reject a second tap. Cancellation needs no room argument because the server already knows which reservation belongs to this account.

[Same hook, lines 74–94](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105)

```js
async function mutate(request) {
  const session = sessionRef.current;
  if (!session || session.pending) return;
  session.pending = true;
  session.read?.abort();
  setPending(true);
  const { signal } = session.controller;
  try {
    const result = await request({ signal });
    if (signal.aborted) return;
    setSnapshot({ reservation: result.reservation });
    setLoadError('');
    if (result.room) applyRoom(result.room);
    else refreshRooms();
  } finally {
    if (!signal.aborted) {
      session.pending = false;
      setPending(false);
    }
  }
}
```

| What could go wrong | Where the hook handles it |
| --- | --- |
| Two taps arrive before React redraws the button | `session.pending` changes immediately. `setPending(true)` lets React disable both controls on the next render. |
| A read started before the POST returns an empty booking afterward | `session.read?.abort()` cancels the read. The [read handler](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l21-54) checks its signal before replacing the snapshot. |
| A student signs out while a write is pending | Cleanup aborts the session. The old reply cannot overwrite the next account’s booking. The `finally` block releases the busy flag for a still-active session. |

## Where the abstraction ends

The hook owns the timer that [rereads the booking and room inventory at expiry](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105). I kept the room-specific error in [`App.jsx`, lines 468–483](../../evidence/index.html#booking-conflict), where I know which panel should show it. A second student on another device can still win the room. The [database decides that race](../../evidence/index.html#quality-claim), and a `409` tells my UI to refresh both views.

In a [Playwright check](../../competencies/advanced-testing-strategies/index.html), Codex held the response open to verify that the duration and submit controls were disabled. A separate check reserved from the panel and cancelled from the list. The banner disappeared and N1120 returned to Open.

## Project evidence

- [Frontend responsibility and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179) · [PR #23 and original integration checks](../../evidence/index.html#pr-23)
- [`useReservation.js`, lines 21–54](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l21-54) and [61–105](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105) · [GET, POST and DELETE client](../../evidence/index.html#reservation-client)
- [Browser test code](../../evidence/index.html#pw-reservation-assertions) · [Recorded requests and outcomes](../../evidence/files/booking-browser-results.json)
