+++
title = "User interface design"
category = "Design"
weight = 6
+++

## Finding a common room in one tap

I moved room types out of the filter sheet and put them above the results to cut down on taps. I also wanted students who recognized HSSC on the campus map to be able to tap the building itself. Codex helped implement both interactions in React and ran the browser comparisons below. Mitch Paiva later added the Noyce target and accessibility mode with Claude Code.

{{< screen-pair
  first="filter-sheet"
  firstAlt="Earlier design. Common Room is selected inside a sheet with building and floor menus. Show spaces is at the bottom."
  firstCaption="Earlier · Common Room is selected, but the sheet still covers the results."
  second="filter-inline"
  secondAlt="Revised design. Four room types sit above the list. Common Room is selected and N1120 is the one open result."
  secondCaption="Revised · The selection, one matching room and its availability share the screen."
>}}

**Same task, same [nine-room fixture](../../evidence/files/filter-rooms.json)** · Chrome 159, Playwright, 390 × 844 CSS pixels. Each run started at the initial screen with no active filters. The counts measure the interaction path in these two builds.

| Frontend version | Path to a common room | Taps |
| --- | --- | ---: |
| [First version · `2beeb46`](../../evidence/index.html#filter-sheet) | Filter rooms → Common Room → Show spaces | 3 |
| [Inline filters · `de3e60b`](../../evidence/index.html#filter-chips) | Common Room | 1 |

**Alternative and trade-off** · The sheet stored a draft. A student could change several settings and dismiss the sheet without applying any of them. For a single room type, the cost was an extra step to discover the choices and another to see the result. The inline buttons use more vertical space, but keep the selection visible while the room count changes. **All types** reverses that choice without clearing the floor.

```jsx
aria-pressed={filters.type === type}
onClick={() => setFilters({ ...filters, type })}
```

[`frontend/src/App.jsx`, lines 661–672](../../evidence/index.html#filter-chips) · [The same state filters the rows, lines 343–356](../../evidence/index.html#filter-predicate). The selected button gives immediate feedback about the action. The count and the cards show its effect.

## From the map to the right list

> Make the HSSC building itself a keyboard-accessible target that opens the room list filtered to HSSC. — [My PR #26, prepared with Codex](../../evidence/index.html#pr-26)

{{< screen-pair
  first="map-focused"
  firstAlt="The Map view shows the campus. Diagonal stripes mark keyboard focus on the outline of HSSC."
  firstCaption="Map · A native button follows the HSSC footprint. Its accessible name is View HSSC rooms."
  second="hssc-list"
  secondAlt="Rooms view with HSSC selected and keyboard focus on Rooms 7. Four of the seven rooms are open."
  secondCaption="After Enter · Focus moves to Rooms 7. The HSSC selection and four open rooms are visible."
>}}

**Mapping and feedback** · The [HSSC button](../../evidence/index.html#map-target) passes the building name to [`showBuildingRooms`](../../evidence/index.html#map-transition). It clears a previous search and starts with all floors and room types. Otherwise an old filter could make a building look empty. The results heading receives focus once, so a subsequent availability refresh leaves the student’s place alone.

**Mobile navigation** · The bottom bar follows [Apple’s guidance on tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars) for navigation between top-level views. [Rooms, Saved and Map](../../evidence/index.html#frontend-src-components-liquidglassnav-jsx-de3e60b-l4-8) are stable destinations with short labels and icons. Refresh stays beside the results because it acts on the current view. The [slide gesture](../../evidence/index.html#tab-preview) previews a destination and commits on release inside the bar. A [tap or keyboard activation](../../evidence/index.html#tab-buttons) reaches the same destination [without dragging](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html).

I kept ordinary taps because sliding has a discovery cost. Someone who never tries the gesture can still see all three destinations. Someone who starts sliding toward the wrong tab can move back or release outside the bar. That is why I treated the moving highlight as a preview and delayed navigation until release.

**Keyboard check** · The map-to-list transition worked. The reverse path from a room dialog exposed a separate issue. In three runs, Escape closed the dialog and left focus on the document body. The next Tab reached search in two runs and left focus on the document body in the third. A regression test for the fix should expect focus back on the room that opened the dialog. [Recorded focus sequence](../../evidence/files/room-navigation.json)

## Project evidence

- [Earlier `FilterSheet` · `frontend/src/App.jsx`, lines 33–119](../../evidence/index.html#filter-sheet) · [My inventory update · `248dc74`](../../evidence/index.html#commit-248dc74b4573) · [Inline controls, lines 657–673](../../evidence/index.html#filter-chips)
- [My map PR #26 and original viewport checks](../../evidence/index.html#pr-26) · [`CampusMap.jsx`, lines 4–26](../../evidence/index.html#map-target) · [`App.jsx`, lines 361–381](../../evidence/index.html#map-transition) and [680–694](../../evidence/index.html#results-heading)
- [`LiquidGlassNav.jsx`, lines 79–95](../../evidence/index.html#tab-preview) and [113–144](../../evidence/index.html#tab-buttons) · [Team contributions and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)
