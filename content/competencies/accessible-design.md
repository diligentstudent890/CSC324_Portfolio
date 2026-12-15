+++
title = "Accessible design"
category = "Design"
weight = 7
+++

## Following a keyboard user from the map to a room

I wanted a student to be able to choose HSSC by selecting the building itself. That left me with two questions. How would someone who could not see the map know what the shape did? Where would the keyboard go when the map disappeared?

For [my HSSC map change in PR #26](../../evidence/index.html#pr-26), I specified direct building selection and the transition to a filtered room list. Codex helped implement the React button and focus behavior and ran the checks below. Mitch later added Noyce and the [accessibility mode labels](../../evidence/index.html#accessible-map-labels) with Claude Code. [Team roles](../../evidence/index.html#readme-md-de3e60b-l161-179)

## Making the destination clear

The [HSSC target](../../evidence/index.html#map-target) is a native button named **View HSSC rooms**. Its name describes what happens when it is activated. A student can reach it with the keyboard and press Enter, and the browser exposes the button’s role to assistive technology. That addresses [keyboard operation](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html).

The building’s irregular outline created a less obvious problem. Clipping the button to the building can cut off an ordinary outer focus ring. [The focus style](../../evidence/index.html#accessible-map-focus) draws stripes inside the shape so the change stays visible. When the list replaces the map, a [one-time focus request](../../evidence/index.html#map-transition) moves to the results heading. Giving the [heading](../../evidence/index.html#results-heading) `tabIndex={-1}` makes that possible without adding another stop to every trip through the list. [Visible focus guidance](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)

{{< screen-pair
  first="map-labels-focus"
  firstAlt="Campus map with text labels for HSSC and Noyce. Crosshatching distinguishes the focused HSSC button."
  firstCaption="HSSC has keyboard focus. The building name and pattern provide two ways to locate it."
  second="hssc-high-contrast"
  secondAlt="A focus outline surrounds Rooms 7. Room cards distinguish Open, Taken and Locked with text, icons and patterns."
  secondCaption="After selection, the heading has focus. Text and symbols distinguish room states even when colors look alike."
>}}

A student looking for a free room should not have to remember which color means Taken. The list spells out each status, and accessibility mode adds symbols and patterns. That makes the same distinction available through more than one cue. [Use of color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) · [Room cards and buttons](../../evidence/index.html#accessible-room-card)

## What passed and what still needs work

I used two checks because a scan of a single screen cannot tell me where focus goes when that screen closes. Codex ran Playwright in Chrome 159 with a 390 × 844 viewport and [nine test rooms](../../evidence/files/filter-rooms.json). The keyboard path reached HSSC, then **Rooms 7**, Refresh and N1120. Opening the room moved focus to Close dialog. In all three runs, Escape left focus on the document body. I would return it to N1120 and add an assertion on the focused element immediately after Escape.

The [axe-core 4.14.1 report](../../evidence/files/accessibility-results.json) compares the same HSSC list in both modes. Each count is a number of affected elements.

| Automated finding | Default | Accessibility mode |
| --- | ---: | ---: |
| Confirmed contrast failures | 3 | 0 |
| Contrast checks requiring manual review | 52 | 4 |
| Visible label and accessible name differ | 8 | 8 |

The [default Refresh text](../../evidence/files/room-label-findings.json) measured 3.38 to 1. I would darken the default label to reach the [4.5 to 1 minimum for ordinary text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). The name issue needs a different fix. Seven room buttons omit the visible room type from their accessible names, and the tab says **Rooms** while its name is **Room list**. I would include the visible wording in each name and rerun both modes. [Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)

A clean automated result would still leave a practical question. Can someone using a screen reader find an open room, inspect it, close it and continue from the same place? That is the task I would use for a follow-up study.

## Project evidence

- [`frontend/src/components/CampusMap.jsx`, lines 4–26](../../evidence/index.html#map-target) and [27–42](../../evidence/index.html#accessible-map-labels) · [`frontend/src/styles.css`, lines 1146–1150](../../evidence/index.html#accessible-map-focus)
- [`frontend/src/App.jsx`, lines 361–381](../../evidence/index.html#map-transition) and [680–694](../../evidence/index.html#results-heading) · [`RoomList.jsx`, lines 17–45](../../evidence/index.html#accessible-room-card)
- [`LiquidGlassNav.jsx`, lines 4–8](../../evidence/index.html#frontend-src-components-liquidglassnav-jsx-de3e60b-l4-8) and [113–144](../../evidence/index.html#tab-buttons)
- [Keyboard sequence and scans in both modes](../../evidence/files/accessibility-results.json) · [Element-level findings](../../evidence/files/room-label-findings.json)
