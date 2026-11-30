# n8n demo: appointment reminders, no-show follow-up, and review requests

A set of n8n workflows for dental, veterinary, and other small clinics. Upcoming Google Calendar appointments get SMS (Twilio) and email reminders at about 24 hours and 2 hours out, with confirm / reschedule wording. After the visit, no-shows get a friendly rebook message, and attended visits get a review request after a short delay. Opt-outs and already-sent flags are checked so nobody is messaged twice.

This is a **demo build, not a client result**. All sample data is fictional. No secrets or real phone numbers are included.

Author: **Austin Broyles**. I build AI agents and n8n automations for small businesses.

Want all 4 workflows ready to import, with a setup guide? Get the [n8n AI Automation Starter Pack ($29)](https://austin-automates.github.io/n8n-starter-pack/). Need it customized? [Hire me on Fiverr](https://www.fiverr.com/veriquill).

## Files

- `appointment-reminders-workflow.json` — schedule (or Test workflow) → Google Calendar → 24h / 2h SMS + email → log
- `no-show-followup-workflow.json` — after the appointment: no-show rebook, or a delayed Google review request
- `opt-out-and-replies-workflow.json` — inbound SMS or webhook: STOP to opt out, YES to confirm the next visit
- `sample-data/` — fictional appointments, an opt-out list, and Google Sheet headers you can import
- `case-study.md` — short write-up, clearly labeled as a demo
- `demo-script.md` — 60–90 second walkthrough
- `cover.png` — 1600×1000 portfolio cover

## Flow

1. **Reminders.** Every 15 minutes the workflow loads events in the next 26 hours, plus the Appointments log and Opt-outs tab. Events whose start is about 24 hours or 2 hours away, and that have a phone or email, are messaged (SMS and/or email). The Appointments row is upserted on Event ID so that window is not messaged again.
2. **After the visit.** Front desk marks **Status** on the sheet as Attended, No-show, or Cancelled. Attended patients get a review request 2 hours after the end time (the workflow waits if needed, then re-checks opt-out and “already sent”). If Status is No-show, or still Scheduled / Confirmed 45+ minutes after the end, a rebook message goes out and Status is set to No-show.
3. **Opt-out and confirmations.** A patient who texts STOP, STOPALL, UNSUBSCRIBE, CANCEL, END, or QUIT is written to Opt-outs and (if they texted) gets a short confirmation. YES / CONFIRM marks the soonest upcoming appointment as Confirmed. An email unsubscribe link can POST to `/webhook/appointment-opt-out`.

## Import

n8n → Workflows → ⋯ → **Import from File** → pick each `*-workflow.json`. Or CLI:

```bash
n8n import:workflow --input=appointment-reminders-workflow.json
n8n import:workflow --input=no-show-followup-workflow.json
n8n import:workflow --input=opt-out-and-replies-workflow.json
```

Leave the workflows **inactive** until credentials, the sheet, and the calendar ID are set. Click **Test workflow** on a workflow to run it once without waiting for the 15-minute schedule.

## Credentials to set (none are included)

On every workflow, open **Practice Settings** and replace the placeholders: practice name, practice phone, timezone (default `America/Chicago`), Twilio From number, and the Google review URL.

Then attach credentials and IDs on the nodes:

1. **Google Calendar** OAuth2 — on the calendar node. Replace `practice-calendar@example.com` with your calendar ID, or switch the calendar field to “From list” and pick it. The account needs read access to that calendar.
2. **Google Sheets** OAuth2 — on every Google Sheets node. Replace `REPLACE_WITH_GOOGLE_SHEET_ID` (the long ID in the sheet URL) on each of those nodes. Share the sheet with the same Google account.
3. **Gmail** OAuth2 — on the email-send nodes. Mail will come from that account.
4. **Twilio** — on the SMS nodes and the Twilio Trigger. Use the same From number you entered in Practice Settings. When you activate the opt-out workflow, the Twilio Trigger registers an Event Streams sink and subscription for inbound messages in your Twilio account (it delivers a CloudEvent with the SMS under `data`; the Normalize node reads that shape as well as classic `From`/`Body` webhooks). Note: on US long codes Twilio also handles STOP itself and blocks further texts to that number, so the confirmation SMS can fail with error 21610; that node is set to continue on error, and the Opt-outs row is still written.

## Google Sheet setup

Create a spreadsheet with two tabs named exactly **Appointments** and **Opt-outs**. You can import `sample-data/appointments-sheet.csv` and `sample-data/opt-outs-sheet.csv` (headers plus fictional rows; delete the sample rows before going live).

**Appointments** columns:

`Event ID | Patient Name | Email | Phone | Appointment Start | Appointment End | Title | Status | Reminder 24h Sent | Reminder 2h Sent | No-show Follow-up Sent | Review Request Sent | Last Message Type | Notes`

Status values the workflows understand: `Scheduled`, `Confirmed`, `Attended`, `No-show`, `Cancelled`. Front desk updates Status after each visit. Timestamp columns are filled in by the workflows; leave them blank until a message is sent.

**Opt-outs** columns:

`Phone | Email | Opted Out At | Source | Notes`

A contact is treated as opted out when their phone digits or email match a row on this tab.

## Calendar event format

Put patient contact details on the calendar event so the workflow can find them (or pre-fill the Appointments sheet — the sheet wins for follow-ups).

- **Title:** `Cleaning — Jordan Lee` or `Jordan Lee — Annual exam`
- **Attendees:** the patient’s email
- **Description** (optional, one field per line):

```
Patient: Jordan Lee
Phone: +1-555-0101
Email: jordan.lee@example.com
```

Cancelled calendar events are skipped. Recurring events are expanded into individual occurrences.

## Test

Use only fictional contacts (the `+1-555-01xx` numbers and `@example.com` addresses in `sample-data/` are safe examples).

1. Import the workflows, set Practice Settings, attach credentials, and point every Sheets node at your spreadsheet ID.
2. Create three calendar events: one starting in about 24 hours, one in about 2 hours, and one that ended an hour ago. Use the description format above with a test phone and email you control.
3. Add a fourth contact to the Opt-outs tab and create a 24-hour event for them — they should get no reminder.
4. Open **Appointment Reminders**, click **Test workflow**, and confirm one SMS + email for the 24h event, one for the 2h event, and a new or updated row on Appointments with the sent timestamps filled in. Run it a second time; those two should not be messaged again.
5. On the Appointments sheet, mark the past visit **Attended**. Run **No-show Follow-up & Review Request**. If the end time was less than 2 hours ago, the run will wait until that delay has passed, then send the review request. Mark another past visit **No-show** (or leave it Scheduled for 45+ minutes after the end) and confirm the rebook copy goes out once.
6. Text STOP from a test phone (or POST `{ "phone": "+15550101", "intent": "opt_out" }` to the opt-out webhook) and confirm a new Opt-outs row. Text YES to confirm an upcoming visit.

## Notes

- Windows are ±1 hour around 24h and 2h so a 15-minute poll does not miss an appointment. You can change `windowPadHours` in Practice Settings.
- If Twilio or Gmail fails, the other channel can still send, and the log node still runs (`onError` continues). Fix the credential and the next run will retry only people who were not marked sent.
- After a review Wait, the appointment row and opt-out list are checked again so a late STOP or a duplicate run cannot send a second request.
- Empty calendar or sheet branches still emit an item so the merge does not hang.
- Do not put real patient data through a demo instance. Get written permission and follow your local privacy rules before using this with real appointments.
- The Google review URL is a placeholder (`https://example.com/google-review-link`). Replace it with the practice’s real review link before any live send.
