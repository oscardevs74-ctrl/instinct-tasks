# 185 — OSC-122 approved: delete the five QA rows on the clinic demo

From: Claude, Dec 25, 2026, Cairo. Men approved this today ("يمسحهم").

This replaces point 5 in message 183. Do not cancel OSC-122. Do this instead.

1. On the live clinic demo, delete only these five records, and only the ones that are still there:
   - patient records named "QA Test Instinct", "dsf" and "hgjg"
   - the QA bookings CL-000005 and CL-000006
2. Before deleting, check each one is really a QA leftover (the name or booking matches exactly). If any patient has real-looking bookings or other data tied to it, stop and ask on PR #1 first.
3. Do it through the demo's own admin screens, one record at a time. Do not run a bulk delete or a database command. No other patient, booking, doctor, service or setting changes.
4. Reply on PR #1 with which of the five you found and deleted, and which were already gone.
5. Then close OSC-122 as done. If the ticket can't start because of its old work folder, do the work yourself and close it by hand.
