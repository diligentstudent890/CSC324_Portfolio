+++
title = "Domain-specific architecture"
category = "Development"
weight = 2
+++

## One building on campus, three names in the API

If I tell a friend to meet me in HSSC, I expect them to look for one building. Our database lists `NHSSC`, `AHSSC` and `SHSSC` separately. That distinction matters once we pick a room. A student looking for a common room needs to see choices across all three wings, then know which wing to walk to.

I made two decisions in [my inventory update](../../evidence/index.html#commit-248dc74b4573). I wanted a single HSSC filter and all three floors available even while the inventory was incomplete. I kept the existing API that Mitch and Myles were working on. Codex implemented the React helpers and tests from those requirements. [My integration notes](../../evidence/index.html#frontend-integration-md-248dc74-l21-25) · [Team responsibilities](../../evidence/index.html#readme-md-de3e60b-l161-179)

## Where the translation belongs

I put the translation between the API and the controls. [`loadCampus`](../../evidence/index.html#frontend-src-lib-api-js-de3e60b-l69-95) fetches each wing by its original name and checks the returned rooms. It builds a separate summary for navigation, adding up the rows and counting the open rooms. The card still has the original building name and room ID. Overwriting `room.building` with “HSSC” would have thrown away the detail a student needs at the end of the search.

The map and the room list can now ask the same question. [This comparison](../../evidence/index.html#campus-identity) accepts a raw wing name or the name a student sees on screen.

```js
export function matchesBuilding(name, filter) {
  const selected = displayBuildingName(filter).toLowerCase();
  return selected === 'all' || displayBuildingName(name).toLowerCase() === selected;
}
```

## An empty floor still exists

I ran into a second modeling problem with the floor picker. If the picker gets all its options from the room rows, deleting the last room on a floor also deletes the floor from the interface. The building itself has not changed. [`getBuildingFloors`](../../evidence/index.html#campus-floors) combines the known HSSC floors with the floors in the inventory, removes duplicates and sorts the result. That keeps the floor available without inventing a single room.

| Input | What a student should see |
| --- | --- |
| Four rooms in three wings, two open | One HSSC choice with four rooms, two open. A Noyce room in the same test stays separate. |
| Two matching common rooms in different wings | Both pass the HSSC filter. Their cards keep `NHSSC` and `AHSSC`. |
| No HSSC room records | Floors 1, 2 and 3 remain selectable. The list can explain that the rooms have not been entered. |
| A floor has rooms, but none match the selected type | The list offers to clear the filters. The inventory exists, so changing a filter can help. |

The [Node tests](../../evidence/files/inventory-and-timing.txt) check the grouping, retained names and empty inventory. I traced the last two messages through the [floor check](../../evidence/index.html#campus-empty-condition) and [rendered empty states](../../evidence/index.html#campus-empty-copy). For another building, I would verify its floor plan before adding it to the known list. Our current [room validator](../../evidence/index.html#campus-room-shape) also assumes floors 1 through 3. I would move that rule into the building data before supporting a basement or fourth floor.

## Project evidence

- [`frontend/src/lib/buildings.js`, lines 5–24](../../evidence/index.html#campus-identity) and [26–40](../../evidence/index.html#campus-floors) · [`frontend/src/lib/api.js`, lines 69–95](../../evidence/index.html#frontend-src-lib-api-js-de3e60b-l69-95)
- [`frontend/tests/api.test.js`, lines 96–146](../../evidence/index.html#campus-group-test) and [148–182](../../evidence/index.html#campus-floor-test)
- [`frontend/src/App.jsx`, lines 335–356](../../evidence/index.html#campus-empty-condition) and [741–769](../../evidence/index.html#campus-empty-copy) · [Map selection in my PR #26](../../evidence/index.html#pr-26)
- [December 15 check · first three cases](../../evidence/files/inventory-and-timing.txt) · [Project revision](../../evidence/index.html#commit-de3e60bd3818)
