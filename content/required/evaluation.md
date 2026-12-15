+++
title = "Evaluation"
category = "Design"
weight = 8
+++

## Prototype study records

I evaluated whether someone returning to the prototype could find a room they had saved. I gave participants the goal and asked them to point to their first choice without naming a control. Myles used a walkthrough for a different question. He wanted to see which steps people would accept to reserve a room. The pointing task made navigation the focus, while the walkthrough gave participants a chance to object to a specific step.

We worked with physical and digital prototypes over one week. We developed the physical prototype together. Mitch Paiva drew most of the digital prototype. [Group study report, pp. 1–2](../../evidence/index.html#csc-324-heatmap-research-questions-p1-2)

| Researcher and task | Result or design decision in the study report |
| --- | --- |
| I designed a task asking participants to point to where they expected to find a saved room. | After comparing similar apps, I recommended placing Saved in the “middle of the bottom bar.” [My study notes, p. 2](../../evidence/index.html#csc-324-heatmap-research-questions-p2) |
| Myles Bohrer-Purnell · walk through reserving a room with the digital prototype | Participants accepted scanning, confirming and optionally entering an end time. A required login drew resistance. The report proposed an automatic reset or a reservation time limit. [Walkthrough and follow-up proposals, pp. 1–2](../../evidence/index.html#csc-324-heatmap-research-questions-p1-2) |

**Implemented navigation** · I specified how the bottom bar should respond to taps and drags. Codex implemented the frontend control. `frontend/src/components/LiquidGlassNav.jsx`, lines 4–8. [Room Reserve source](../../evidence/index.html#frontend-src-components-liquidglassnav-jsx-de3e60b-l4-8)

```js
const ITEMS = [
  { id: 'list', label: 'Rooms', accessibleLabel: 'Room list', icon: List },
  { id: 'saved', label: 'Saved', accessibleLabel: 'Saved rooms', icon: Bookmark },
  { id: 'map', label: 'Map', accessibleLabel: 'Map view', icon: Map },
];
```

## What I would change and measure

The reaction to login gave me a concrete concern about the working app. A signed-out student can choose a room, but [opening the account view clears the selection](../../evidence/index.html#login-departure). After sign-in the [return handler](../../evidence/index.html#login-return) restores the tab. Asking someone to locate the room again adds work precisely where participants were already reluctant to continue.

I would carry the room ID through sign-in, refresh its availability and ask for confirmation before reserving. I would compare the current and revised flows by recording how many students return to the intended room without help, where they stop and how many repeat a search. For Saved, I would give a returning student the same goal on the working app and record their first tap. That would test my placement recommendation separately from the team’s reservation findings.

## Project evidence

- [Heatmap Research Questions, pp. 1–2 · Myles’s reservation walkthrough and participant feedback](../../evidence/index.html#csc-324-heatmap-research-questions-p1-2)
- [Heatmap Research Questions, p. 2 · my Saved-room pointing task](../../evidence/index.html#csc-324-heatmap-research-questions-p2)
- [Prototype 1 · map and list sketches](../../evidence/index.html#prototyping1-p1) · [Prototype 2 · campus and floor views](../../evidence/index.html#prototyping2-p1)
- [Sprint 2 Planning, p. 1 · planned MVP study](../../evidence/index.html#sprint2planning-p1)
- [Project AI disclosure for frontend development · `README.md`, lines 163–173](../../evidence/index.html#readme-md-de3e60b-l161-179)
