+++
title = "Quality"
category = "Engineering"
weight = 8
+++

If a new engineer joined our team tomorrow, I’d ask them to change the red button in the booking form. When I pick 15 minutes for N1120, it should say **Reserve for 15 minutes**. As a student, I’d like one last chance to catch a wrong selection before I tap it.

The change took one line of React in a test copy. I’d trust a new teammate to make it on day one. I’d still owe them a better guide to our code and a way to check their work.

## Where a new teammate would get stuck

Our [project README](../../evidence/index.html#readme-md-de3e60b-l14-20) maps the three folders to React, Flask and MySQL. I especially like one detail in the [setup guide](../../evidence/index.html#quality-startup-guide). With email turned off, the sign-up code appears in the backend terminal. A new teammate can make a test account without waiting for someone to help.

But the [frontend README](../../evidence/index.html#quality-frontend-guide) still says there are no duration choices. The [main README](../../evidence/index.html#quality-usage-guide) says 15 minutes to four hours. I helped build that feature and left the next person with two different answers.

Searching for “Reserve this room” gets me to [`RoomReservationControls.jsx`, lines 74–103](../../evidence/index.html#booking-duration-form). The form already has the selected `minutes`. Reusing that value for the label leaves [the reservation hook](../../evidence/index.html#frontend-src-lib-usereservation-js-de3e60b-l61-105) and [the API request](../../evidence/index.html#reservation-client) alone. I could review the label myself. If the ticket were to allow ten-minute reservations, I’d bring in Mitch to check the server rules too.

{{< screen-pair
  first="request-15"
  firstAlt="N1120 with 15 min selected and a button reading Reserve this room."
  firstCaption="Our submitted version. The selected time appears among seven choices."
  second="quality-duration"
  secondAlt="The same room with 15 min selected. The button reads Reserve for 15 minutes."
  secondCaption="My proposed change in a local copy. The button repeats the time I picked."
>}}

From a clean copy of the frontend, `npm ci`, `npm test` and `npm run build` all worked. But **all 52 tests passed even when the button was wrong.** In a [deliberately broken copy](../../evidence/files/quality-button-control.png), [Playwright recorded](../../evidence/files/quality-handoff.txt) a 15-minute selection and a 15-minute request while the button still said 30. The [Node tests](../../evidence/files/frontend-tests.txt) check the request code. They never render that button.

Before handing this off, I’d replace that outdated paragraph with a short guide tracing one booking from [my form in PR #23](../../evidence/index.html#pr-23) to [Mitch’s API in #22](../../evidence/index.html#pr-22), including who to ask for a review. I’d also run the label check in [GitHub Actions](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43) so the next person could catch this mistake before review.

## Would I rely on it to find a room? {#one-failed-building-can-affect-the-whole-campus}

I like how easy it is to change plans in Room Reserve. If my group decides to meet elsewhere, I can [cancel from the list](../../evidence/files/booking-browser-results.json) without looking up N1120 again. If someone else books the room while I’m picking a time, the [database catches the conflict](../../evidence/index.html#quality-claim). The [room panel tells me why](../../evidence/files/booking-conflict.png) and removes the button so I don’t keep trying.

I’m less sure I’d walk across campus based on the room list. In a [simulated outage](../../evidence/files/quality-refresh.json), all three HSSC wings responded and N1120 came back **Taken**. Noyce failed to load. That one failure left N1120 marked **Open** in green. The app warned me that the list was old and kept my filter when I retried. Between classes, I’d probably see the green badge first.

{{< screen-pair
  first="quality-offline"
  firstAlt="Offline warning above the filtered HSSC list. Room N1120 still says Open and the total says 1 open."
  firstCaption="Noyce failed to load. The HSSC card still shows the previous result."
  second="quality-recovered"
  secondAlt="With the same Common Room filter, N1120 says Taken and the total is 0 open."
  secondCaption="After retrying, I can see that there are no open common rooms."
>}}

I’d fix this before adding another building. [`loadCampus`](../../evidence/index.html#frontend-src-lib-api-js-de3e60b-l69-95) waits for every building, and [`useCampus`](../../evidence/index.html#quality-refresh) keeps the last complete list if any request fails. I’d refresh each building independently, keeping HSSC’s three wings together. Then I’d take Noyce offline again. N1120 should say *Taken* as soon as HSSC responds, and only Noyce should show a warning next to its rooms.

## Project evidence

I designed the student booking flow and [how we count rooms across HSSC](../../evidence/index.html#frontend-integration-md-248dc74-l21-25). [Mitch Paiva handled the backend and CI, and Myles Bohrer-Purnell worked on the database](../../evidence/index.html#readme-md-de3e60b-l161-179). Codex helped implement the frontend, review the code and run the browser experiments. The button changes were tested in temporary copies of [`de3e60b`](../../evidence/index.html#commit-de3e60bd3818).

- [Button experiment and test output](../../evidence/files/quality-handoff.txt) · [Playwright script](../../evidence/files/quality-button.js.txt) · [Browser settings](../../evidence/files/booking-chrome.json) · [Frontend coverage](../../evidence/files/frontend-tests.txt)
- [Room data](../../evidence/files/filter-rooms.json) · [Refresh results](../../evidence/files/quality-refresh.json) · [Team build results](../../evidence/files/quality-ci.txt)

{{< details summary="More examples I’d walk through with a new engineer" >}}

**Where to make a change.** My [room count fix](../../evidence/index.html#commit-248dc74b4573) has a [test that explains why we count individual rooms](../../evidence/index.html#quality-counts). Saved rooms take more tracing. [Loading bookmarks](../../evidence/index.html#quality-saved-read) and [changing them](../../evidence/index.html#quality-saved-write) live far apart in `App.jsx`. I’d move both into one hook and test switching accounts while a save is pending.

**Which guarantees to preserve.** The [one-room rule](../../evidence/index.html#quality-one-room) and [test for an outdated availability check](../../evidence/index.html#quality-stale-read) protect existing bookings. The [reservation route](../../evidence/index.html#quality-booking-route) and [room count update](../../evidence/index.html#quality-room-counter) still write separately. I’d put both in one transaction and test that an interrupted booking rolls back completely.

**How to check a pull request.** The [backend script](../../evidence/index.html#quality-local-checks) and [coverage settings](../../evidence/index.html#quality-coverage) show what runs locally. The [Lean check](../../evidence/index.html#quality-proof) and [Python comparisons](../../evidence/index.html#quality-model-check) cover sign-up code expiry. For a real example of reading a failure, I’d pair the [broken test setup](../../evidence/index.html#run-46995771806) with [the fix in PR #30](../../evidence/index.html#pr-30).

{{< /details >}}
