+++
title = "Security"
category = "Development"
weight = 3
+++

## Who gets to change a room?

Students need to know whether a room is free. They do not need to know who is inside. That distinction shaped my security review. I started with what the interface lets each person see or change, then checked which decisions the server has to enforce even when the screen is out of date.

In [my reservation PR #23](../../evidence/index.html#pr-23), I separated student reservations from the manual status controls used by administrators. Codex helped implement the frontend and its tests. Mitch Paiva wrote the backend threat model with Claude Code. For this assessment I used Codex to organize the team's existing risks around the people and data affected, check their classifications and compare the controls with the tests. [Team credits](../../evidence/index.html#readme-md-de3e60b-l161-179) · [Risk definitions](../../evidence/index.html#risk-definitions)

## Where people and services interact

| Participant | Point of interaction | What needs protection |
| --- | --- | --- |
| Visitor | Map, search, building totals and room details | Accurate public availability and the privacy of individual students |
| Applicant or returning student | Registration, email verification, login and logout | Ownership of the account, a working session and reliable access |
| Signed-in student | Saved list, current booking, reservation and cancellation | Only the owner's data can change. Two students cannot hold the same room. |
| Administrator | Manual room status controls | Authority to mark a room Open, Taken or Locked and accountability for changes |
| Project team and service providers | Deployment, dependencies, email delivery, records and logs | Reliable service, confidential settings and appropriate access to stored data |

The browser can make the right action easy to find. It cannot grant authority. The database, the Flask service, and the email service each make decisions outside the browser. I considered what each participant could lose if a decision were wrong, including students who never sign in but rely on the room counts.

## Following one rule through the layers

Take a student who wants to mark a room unavailable to everyone else. The asset is the shared inventory. The objective is to keep other students out. I treated a legitimate booking and a manual change of status as different actions, even though both can make the screen say **Taken**.

[The room sheet](../../evidence/index.html#role-controls) presents the controls for the current role. [The frontend test](../../evidence/index.html#role-client-test) checks that the student sees the reason when the service refuses a change. The stronger evidence is in [the backend test](../../evidence/index.html#role-state-test). It checks all three possible room states and compares the stored rows before and after the rejected changes.

```python
self.assert_json_error(response, 403, "Only admins can change a room's status")
self.assertEqual(self.all_rooms_in_db(), before)
```

The first assertion checks the reply. The second checks what happened to the rooms. I need both before I can say the application protected the inventory.

## How I prioritized the risks

I used the team's residual risk ratings, which combine likelihood and impact **after** existing controls. The model lists **37 risks**. Of those, 18 are mitigated, 10 have partial protection, 6 are open and 3 are accepted. Ten have medium residual risk and 27 have low residual risk. The counts describe decisions at the [reviewed revision](../../evidence/index.html#commit-de3e60bd3818). A mitigated entry still needs its regression test.

My first priority before a wider release would be **location privacy**. A visitor only needs availability. A signed-in student also needs to know which reservation is theirs. I would give each view only the information it needs and test the same room as a visitor, its holder and another student. Next I would protect registration capacity so a burst of demand cannot leave an entire class waiting for verification mail. For disputed administrative changes, I would keep a short-lived record of the action and time, with a clear deletion schedule.

## Decisions for all 37 risks

Each group lists the actor, the unwanted action or outcome, the asset at stake and the response. The status reflects the team's model. Proposed changes are follow-up work.

{{< risk-register >}}

## Project evidence

- Team model · `backend/THREAT_MODEL.md` at `de3e60b` · interactions and assets, lines 62–103 · [classification rules, lines 117–129](../../evidence/index.html#risk-definitions) · risk entries, lines 140–201
- [My frontend PR #23](../../evidence/index.html#pr-23) · [Mitch’s backend PR #22](../../evidence/index.html#pr-22) · [`frontend/src/App.jsx`, lines 124–143](../../evidence/index.html#role-controls)
- [`frontend/tests/api.test.js`, lines 525–529](../../evidence/index.html#role-client-test) · [`backend/tests/test_app.py`, lines 1887–1888](../../evidence/index.html#role-state-test)
- [Reservation ownership in the data model](../../evidence/index.html#quality-one-room) · [Stale availability test](../../evidence/index.html#quality-stale-read) · [CI results](../../evidence/files/quality-ci.txt)
