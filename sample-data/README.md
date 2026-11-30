# Sample data (fictional)

Every name, email, and phone number in this folder is made up. Phones use the North American `+1 555 01xx` fiction range. The practice name “Willow Creek Family Dental” is a demo label only — not a client.

- `appointments.json` — appointments, expected actions, calendar-shaped events, and inbound SMS/webhook examples. Times are anchored to `demo_as_of` (30 Nov 2026, 9:00 America/Chicago). For a live test, create events at the **relative** offsets (`in_24h`, `in_2h`, `ended_1h_ago`, …) rather than those exact timestamps.
- `appointments-sheet.csv` / `opt-outs-sheet.csv` — import these as the **Appointments** and **Opt-outs** tabs (or copy the header row and add your own test rows).

Delete sample rows before connecting a real calendar or Twilio number.
