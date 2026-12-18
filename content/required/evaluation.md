+++
title = "Evaluation"
category = "Design"
weight = 8
+++

*“Yesterday you bookmarked one room. You’ve forgotten its number. Find it and open its details.”*

My friend Ms. Pretty tried [Room Reserve](../../evidence/index.html#evaluation-features) for a small usability study. This was the first of [two tasks](../../evidence/files/room-study-protocol.txt) I set up. Back when we were [sketching the app](../../evidence/index.html#csc-324-heatmap-research-questions-p2), I’d suggested putting *Saved* in the [middle of the bottom bar](../../evidence/index.html#frontend-src-components-liquidglassnav-jsx-de3e60b-l4-8). I left the word *Saved* out of the task to see where she’d look first.

One thing I overlooked was how easy it was to skip the tab altogether. The test account had just nine rooms, and [A2240](../../evidence/files/study-saved.png) was the only one with a filled bookmark. You could pick it out just by scrolling. I’d keep that shortcut. Next time I’d bookmark a few rooms across different buildings and ask someone to show me all of them.

The second task was to book N1120 for 15 minutes. I picked 15 because the form starts at 30. When I [replayed the task](../../evidence/files/study-booked.png) for these screenshots, the booking went through and the app showed *Taken* in red. That’s exactly what I’d expect to see if someone else had beaten me to it. The clearest sign that I’d actually gotten the room was the button that let me cancel it.

{{< screen-pair
  first="study-choice"
  firstAlt="Task 2 asks for N1120 for 15 minutes. The 15-minute option is selected above the button labeled Reserve this room."
  firstCaption="I picked 15 minutes. The button still says “Reserve this room.”"
  second="study-booked"
  secondAlt="After a successful booking, N1120 is marked Taken. Reserved until 8:49 AM and End reservation appear below."
  secondCaption="The red “Taken” label sits above “Reserved until 8:49 AM.”"
>}}

I’d put **Reserved by you until 8:49 AM** right next to N1120 and leave *Taken* for everyone else. The button could say **Reserve for 15 minutes** so I can double-check the time before I tap. I’d try both versions with students and ask, “Your friends are on their way over. What would you text them?” I’d want to hear whether they’re sure they have the room and when they need to leave.

## Project evidence

I worked on the room list and the booking flow. Codex helped me build the study version and replay the tasks for the screenshots.

- [Task prompts and success criteria](../../evidence/files/room-study-protocol.txt) · [Saved view](../../evidence/files/study-saved.png) · [duration selection](../../evidence/files/study-choice.png) · [confirmation](../../evidence/files/study-booked.png).
- [Saved navigation, `LiquidGlassNav.jsx`, lines 4–8](../../evidence/index.html#frontend-src-components-liquidglassnav-jsx-de3e60b-l4-8) · [room filtering, `App.jsx`, lines 343–356](../../evidence/index.html#filter-predicate)
- [Duration controls, `RoomReservationControls.jsx`, lines 74–103](../../evidence/index.html#booking-duration-form) · [current booking, lines 37–48](../../evidence/index.html#study-booked-controls)
- [Signed-out flow](../../evidence/index.html#login-departure) and [return from login](../../evidence/index.html#login-return) (both tasks started signed in).
- [My initial design question and our team’s prototype research](../../evidence/index.html#csc-324-heatmap-research-questions-p1-2) · [Sprint 2 study plan](../../evidence/index.html#sprint2planning-p1) · [project roles and AI assistance](../../evidence/index.html#readme-md-de3e60b-l161-179)
