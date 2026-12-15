+++
title = "Self-learning"
category = "Engineering"
weight = 10
+++

## React state and room filters

Mitch Paiva and I created the React Tech Talk together. I saved revision 8449 of our slides. [Title slide and revision credit](../../evidence/index.html#react-slide-1)

The part of our tutorial I can trace most clearly into my own work is the relationship between props and state on [slide 6](../../evidence/index.html#react-slide-6) and [slide 7](../../evidence/index.html#react-slide-7). My project example starts when a student chooses a floor. The parent owns the selection. The list receives the matching rooms and a callback, so clicking a room can open its details without the list keeping a second copy of the selection.

**Rendering model** · The tutorial compares describing the UI for a given state with updating the DOM directly. [The Basics, slide 2](../../evidence/index.html#react-slide-2)

**State and rendering** · “Calling the setter updates state and triggers a re-render.” [Tutorial, slide 7](../../evidence/index.html#react-slide-7)

**Common Pitfalls** · [Our React Tech Talk, slide 13](../../evidence/index.html#react-slide-13)

```js
// wrong: no re-render
list.push(item);
// right: new array
setList([...list, item]);
```

I specified direct-tap room filters and asked to see all three HSSC floors in the preview. Codex implemented the React frontend. The `setFilters` callback keeps the current object when the selection is still valid and returns a new one when the building or floor changes. [`frontend/src/App.jsx` at `248dc74`, lines 150–167](../../evidence/index.html#frontend-src-app-jsx-248dc74-l150-167)

```js
return building === current.building && floor === current.floor
  ? current
  : { ...current, building, floor };
```

**Props in the room list** · `RoomList` receives the room data and `onSelect` from its parent. The click handler passes the selected room back to that parent. [Tutorial, slide 6](../../evidence/index.html#react-slide-6) · [`frontend/src/components/RoomList.jsx`, lines 12–24](../../evidence/index.html#frontend-src-components-roomlist-jsx-248dc74-l12-24)

## The part that took practice

For one button, directly changing a DOM class would have been simpler. Once I had to keep the selected chip, result count, visible cards and empty message in agreement, React earned its place. I could describe all four from the same filter state. The cost was learning to reason about when a render sees a change and when an effect will run again.

The pitfall I would demonstrate to a teammate is object identity. Mutating `current.floor` and handing React the same object can hide a real change. Returning a fresh object on every inventory refresh can also trigger unnecessary work when the selection is already valid. The callback above checks the previous selection, keeps the object when nothing changed and creates a new one only for a correction. I would test that by selecting a floor, refreshing inventory and checking whether a still-valid selection survives.

## Project evidence

- [Our React Tech Talk title slide](../../evidence/index.html#react-slide-1)
- [Slide 6 · Props](../../evidence/index.html#react-slide-6) · [Slide 7 · State](../../evidence/index.html#react-slide-7) · [Slide 13 · Common Pitfalls](../../evidence/index.html#react-slide-13)
- [RoomList.jsx · props, list keys and selection callback](../../evidence/index.html#frontend-src-components-roomlist-jsx-248dc74-l12-24)
- [App.jsx · functional state update for room filters](../../evidence/index.html#frontend-src-app-jsx-248dc74-l150-167)
- [My frontend commit containing both examples](../../evidence/index.html#commit-248dc74b4573) · [Project AI statement and contributor credits](../../evidence/index.html#readme-md-de3e60b-l161-179)
