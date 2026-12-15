+++
title = "Medium-scale architecture"
category = "Development"
weight = 2
+++

## HSSC inventory across the three layers

> The frontend keeps those names in requests and room data while grouping them under HSSC for navigation. — [My HSSC integration handoff](../../evidence/index.html#frontend-integration-md-248dc74-l21-25)

Our HSSC room lookup uses a three-tier client–server architecture. [Component inventory in `README.md`, lines 14–20](../../evidence/index.html#readme-md-de3e60b-l14-20)

| Layer and project owner | HSSC room lookup |
| --- | --- |
| React + Vite client · my component | `useCampus` stores the fetched inventory. `loadCampus` requests rooms for each available wing and groups the returned rows under HSSC for navigation. [`frontend/src/lib/useCampus.js`, lines 18–38](../../evidence/index.html#frontend-src-lib-usecampus-js-de3e60b-l18-38) · [`frontend/src/lib/api.js`, lines 69–95](../../evidence/index.html#frontend-src-lib-api-js-de3e60b-l69-95) |
| Flask API · Mitch Paiva | The building route returns counts as JSON. The rooms route checks the building name and returns its rooms through the request’s database connection. [`backend/src/app.py`, lines 198–217](../../evidence/index.html#backend-src-app-py-de3e60b-l198-217) · [`backend/src/room_database.py`, lines 21–37](../../evidence/index.html#backend-src-room-database-py-de3e60b-l21-37) |
| MySQL · Myles Bohrer-Purnell | `get_rooms` binds the wing name to a SQL parameter through PyMySQL. [`db/src/abstractQueries.py`, lines 35–47](../../evidence/index.html#db-src-abstractqueries-py-de3e60b-l35-47) and [lines 64–74](../../evidence/index.html#db-src-abstractqueries-py-de3e60b-l64-74) |

I included all three HSSC floors in the frontend requirements and specified that the client should use our existing room API. Codex implemented the request, validation and grouping logic and ran the frontend checks. [My integration commit `248dc74`](../../evidence/index.html#commit-248dc74b4573)

## How I decided which layer should change

A request for HSSC gave me a practical test of the boundaries. Myles’s query can look up a wing using its stored name, and Mitch’s route can return the same records to any client. Combining those wings into one choice is a decision about how a student navigates. Keeping that decision in the client let me change the picker without changing the tables or asking the API to recognize an extra building.

The trade-off is that one screen depends on several responses. I could see the cost when [a simulated failure in Noyce](../../competencies/quality/index.html#one-failed-building-can-affect-the-whole-campus) delayed an HSSC update. I would keep the three layers and narrow the unit of refresh to one displayed building.

**Frontend request** · `frontend/src/lib/api.js`, lines 73–80

```js
const names = validateBuildings(await fetchApi('/api/buildings', options));
const roomLists = await Promise.all(
  names.map(async (name) => {
    if (!isBuildingAvailable(name)) return [];
    const rooms = await fetchApi(`/api/buildings/${encodeURIComponent(name)}/rooms`, options);
    return validateRooms(rooms, name);
  }),
);
```

## Project evidence

- [Room Reserve · components and technologies](../../evidence/index.html#readme-md-de3e60b-l14-20)
- [My frontend integration commit, `248dc74`](../../evidence/index.html#commit-248dc74b4573) · [HSSC wing naming handoff, `frontend/INTEGRATION.md`, lines 21–25](../../evidence/index.html#frontend-integration-md-248dc74-l21-25)
- [Component owners and team disclosure of AI assistance with frontend work, Flask routes and the MySQL migration · `README.md`, lines 161–179](../../evidence/index.html#readme-md-de3e60b-l161-179)
