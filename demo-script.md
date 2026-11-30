# 60–90 second demo script (appointment reminders)

This is a **demo build, not a client result**. Use only the fictional sample contacts.

1. **Open the calendar (10s).** Show three fictional visits: one tomorrow (about 24 hours out), one in about two hours, and one that ended earlier today. Point at the description fields: Patient, Phone, Email.
2. **Show the sheet (10s).** Appointments tab with Status and the “sent” columns still blank. Opt-outs tab with one fictional number already listed.
3. **Run reminders (25s).** Open *Appointment Reminders*, click Test workflow. Watch the 24h and 2h visits get an SMS and an email; the opted-out visit is skipped. Refresh the sheet: timestamps appear, and a second run does not send again.
4. **After the visit (25s).** Mark the past visit Attended and run *No-show Follow-up & Review Request* (or show a No-show path). Mention the 2-hour delay before the review request, and the re-check for opt-outs after the wait.
5. **Close (15s).** Text STOP from a test phone, or POST to the opt-out webhook. Note that confirmations (YES) and review-link placeholders are already in the copy. Invite questions about wiring this to their real calendar and number.
