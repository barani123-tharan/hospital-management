# Manual test plan

Use a fictional doctor, two test patients and a receptionist account. Record commit, browser, result and issue link for each case.

| ID | Action | Expected result |
|---|---|---|
| 01 | Submit one slot from two sessions | One booking, one conflict and refreshed availability |
| 02 | Reschedule into a taken slot | Original visit stays booked |
| 03 | Check in twice | Same token and one queue entry |
| 04 | Open another patient's report | Access denied and no file returned |
| 05 | View a pending report, then release it as reviewer | Only released result appears in the patient's portal |
| 06 | Record ₹200 against ₹500 and retry the same request | One receipt and ₹300 due |
| 07 | Book by keyboard and at 360 px width | All controls reachable and confirmation readable |

Report failed cases through Issues. Retest the original steps on develop after the fix merges.