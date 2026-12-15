+++
title = "Personal reflection"
category = "CSC 324 · Room Reserve"
+++

## What I meant by “open”

At the beginning of the semester, I thought a good campus heatmap would tell me how busy a building was. Then [the student I interviewed](../required/needfinding/index.html) told me that a busy study space could actually help her concentrate. She also pointed out that one person in a large room could keep her whole group from using it. I could have built a perfectly accurate headcount and still sent her friends on a wasted walk.

That interview changed the decisions I cared about on the frontend. I wanted someone to be able to pick HSSC, narrow the list to a floor and a room type, and still see the wing they needed to walk to. One of my favorite changes was moving the room types out of a separate sheet. [The same search went from three taps to one](../competencies/user-interface-design/index.html). The bigger improvement for me was seeing the result while I was still making the choice.

## The mistake I would catch earlier now

I used to treat a successful refresh as evidence that the screen was current. Looking at the [failed refresh experiment](../competencies/quality/index.html) made me more careful about that word. In the test data, HSSC had already reported N1120 as Taken. Because a different building failed to load, the app kept the last complete list. A warning appeared, but the room still had a green Open badge.

I can defend keeping the old list. I would rather give a student something useful than make every room disappear. What I would change is asking that student to notice a warning at the top and remember it when they get to a card farther down. I would put the age of the information beside the decision it affects. I would also distinguish the time our app fetched a record from the time someone last checked the room itself.

## What I owe my teammates

The [reservation feature](../required/medium-scale-abstraction/index.html) gave me a better way to work with Mitch and Myles. “Reserve a room” sounds like a single button. Once I had to decide what the button should do when someone else booked first, I needed to understand which part of the system had the final say. The database decides whether the claim succeeds. My part was to make the result understandable and give the student a useful next move.

I used Codex to implement and test parts of the frontend. That made it easy to get a working screen quickly. It also made it easy to accept a test that checked only the example we had already thought of. In the [reservation experiment](../competencies/advanced-testing-strategies/index.html), a client that always sent 60 minutes passed the original tests. A second duration exposed the problem immediately. The question I want to keep asking in a review is simple. What wrong implementation could still pass this test?

## The next sprint I would run

I would start with one trip through the app while the whole team was together. A student finds a room, signs in, and discovers that someone else booked it in the meantime. Before splitting the work, I would have us agree on what should be stored, what the student should see, and where keyboard focus should land. Those three answers would give us a small integration test and a concrete reason to review each other’s changes before merging.

Then I would put the phone in someone else’s hands. I would watch whether they found another room without starting over. That is the outcome I would use to judge the next version of Room Reserve.
