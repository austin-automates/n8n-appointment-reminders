# Case study: appointment reminders and no-show follow-up for a small practice (demo build)

**This is a demo build I made to show how I work. It is not a client result, and the numbers below are goals, not measurements.**

Small dental, veterinary, and clinic teams still spend a lot of front-desk time chasing tomorrow’s schedule: calling or texting reminders by hand, then following up with people who missed a slot, then asking happy patients for a review when there is a spare minute. Reminders get skipped on busy days, the same person can be texted twice, and someone who asked to be left alone can still slip back onto the list.

I built a set of n8n workflows that read the practice’s Google Calendar, send SMS and email reminders about 24 hours and 2 hours before a visit (with confirm and reschedule wording), and then branch after the appointment: a friendly rebook message for a no-show, or a review request after a short delay when the visit happened. An attendance sheet is the source of truth for status, an opt-out list is checked on every send, and already-sent timestamps stop duplicate messages even if the schedule runs twice. Inbound STOP and YES texts are handled in a third workflow.

The expected outcome is fewer missed visits, less manual reminder work, and a steady, permission-respecting way to ask for reviews — to be confirmed against a practice’s own no-show and response numbers once it is piloted.

I build AI agents and n8n automations for small businesses. Before automation I spent years in heavy industry, including running a cement plant from quarry to shipping, which is where I learned to design processes that keep working unattended and to put the error paths in from the start.

— Austin Broyles
