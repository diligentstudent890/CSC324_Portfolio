+++
title = "Ideation"
category = "Design"
weight = 6
+++

## How I generated alternatives

I started my mind map with Sophie's question about finding a room for her friends. I drew branches for places, data sources, what a student would see, actions they could take and ways the system could fail. Following different branches produced three proposals: an HSSC room finder with QR check-in, a gym and dining-hall forecast, and an opt-in friends map. Mapping failure cases alongside features exposed a weakness in check-in: one forgotten checkout could hide an empty room for hours.

My teammates used two other techniques. In the World's Worst Idea exercise, putting an occupancy mark on a whiteboard inside a room exposed the cost of interrupting its occupants. In SCAMPER, reversing the reporting action suggested marking a room free when leaving, and shrinking the scope suggested a one-building pilot. I used those alternatives to judge what an HSSC finder would need to earn a place in a student's routine.

{{< figure class="sample-figure" src="../../evidence/files/mind-map-alternatives.webp" alt="My mind map identifies stale check-ins and lists an HSSC room finder, a busy-time forecast and a friends map." caption="Failure cases and alternatives from my mind map. Room Reserve, dox/needfinding.pdf, p. 9." >}}

## What the room finder must do

- **Identify a usable room.** Show the room, floor, type and whether it is open, occupied or locked. A student organizing a group needs a specific destination before asking friends to walk there.
- **Make the search short.** Let a student narrow the list by floor, room type and open status. These choices mirror the decisions students were already making as they crossed HSSC from wing to wing.
- **Show how recent the information is.** A last-updated time helps a student decide whether to trust the trip. For a student-reported version, a quick correction at the door and a way to expire old reports are also design requirements. QR check-in and automatic expiry were proposals in the mind map. The implemented list shows filters, room status and refresh information.

## Why I chose the room finder

I compared the ideas by asking what Sophie could do immediately after opening each one. A forecast could suggest a quieter hour, and a friends map could tell her who was nearby. Neither gave her group a particular room to try. The room finder could answer that question with one building’s inventory, so I could test the most important part of the idea before asking anyone to share their location.

## Project evidence

- [My mind map and candidate designs · `dox/needfinding.pdf`, p. 9](../../evidence/index.html#needfinding-p9)
- [Myles’s World’s Worst Idea and Mitch’s SCAMPER exercise · `dox/needfinding.pdf`, pp. 3 and 6](../../evidence/index.html#needfinding-ideation-methods)
