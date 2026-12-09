+++
title = "Medium-scale abstraction"
category = "Development"
weight = 1
+++

## Reservation lifecycle

I specified how students reserve rooms, which controls only admins can use, and how the app should handle a reservation conflict. Codex implemented the frontend hook and tested the flow against Mitch Paiva’s Flask branch. [My frontend PR #23](../../evidence/index.html#pr-23) · [Backend PR #22](../../evidence/index.html#pr-22) · [Team AI disclosure](../../evidence/index.html#readme-md-de3e60b-l161-179)

> Refresh availability and the current reservation at expiry. Reconcile conflicts and server-side resets through the existing inventory refresh flow. — [My notes on PR #23](../../evidence/index.html#pr-23)

**Shared request handler** · [`frontend/src/lib/useReservation.js`, lines 74–94](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105)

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

**Public operations** · [`frontend/src/lib/useReservation.js`, lines 103–104](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105)

```js
reserve: (roomId, minutes) => mutate((options) => reserveRoom(roomId, minutes, options)),
end: () => mutate(endReservation),
```

The [room sheet in `frontend/src/App.jsx`, lines 813–826](../../evidence/index.html#frontend-src-app-jsx-de3e60b-l813-826) takes `onReserve`, `onEnd` and a pending flag. The [expiry timer in the hook, lines 61–72](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105) refreshes both the reservation and room inventory.

## Project evidence

- [My PR #23 · timed room reservations](../../evidence/index.html#pr-23)
- [useReservation.js · account changes and cancellation of pending reads](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l21-54)
- [useReservation.js · expiry timer, shared mutation handler and public interface](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105)
- [App.jsx · hook setup](../../evidence/index.html#frontend-src-app-jsx-de3e60b-l245-260) and [room sheet controls](../../evidence/index.html#frontend-src-app-jsx-de3e60b-l813-826)
- [Project AI statement and contributor credits](../../evidence/index.html#readme-md-de3e60b-l161-179)
