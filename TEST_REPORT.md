# Case Intake to Handoff — completion test
Repo: arjunschaudhary/case-intake-handoff-automation-system
Export tested: `workflow-export/Case Intake to Handoff Automation System.json` (38,946 bytes, 17 nodes, inactive, last commit 27 Nov 2026 "Sanitize the public Case Intake workflow template", c7c900c)
Date: 1 Dec 2026

## Flow (as exported)
Schedule Trigger (every 1 min) → Read Incoming Cases (Google Sheets, Incoming_Cases) → Add Created Date → Check New Case (processing_status = New) → Validate Readiness Status (readiness_status = Ready)
- Ready → Assign Owner (Service Type map) → Set Due Date (Urgent +1d, High +2d, else +3d) → Save Ready Handoff → Update Ready Case Status (Processed)
- Not Ready → Check Review Requirement (Review Needed?)
  - Yes → Assign Ops Manager → Set Review Due Date → Save Review Handoff → Update Review Case Status
  - No → Handle Incomplete Case (Onboarding Team, Waiting on Clarification) → Save Incomplete Handoff → Update Incomplete Case Status

## Simulation (logic mirror, 1 Dec 2026)
Fictional data in `Incoming_Cases.csv` (6 rows). Simulated in `simulate.py`, mirroring the exact n8n expressions.

| Case | Branch | Owner | Due | Result |
|---|---|---|---|---|
| CASE-101 Asha Verma, Urgent, Ready | Ready | Automation Team | 2026-12-02 | Pass |
| CASE-102 Rohan Mehta, High, Ready | Ready | Sales Ops Team | 2026-12-03 | Pass |
| CASE-103 Priya Nair, High, Review Needed | Review | Ops Manager | EMPTY | **Fail — bug 1** |
| CASE-104 Kabir Shah, Low, Incomplete | Incomplete | Onboarding Team | EMPTY | **Fail — bug 2** |
| CASE-105 Anita Rao, High, Ready, already Processed | — | — | — | Pass — skipped, no duplicate handoff |
| CASE-106 Vikram Singh, Urgent, Ready, unknown service | Ready | EMPTY | 2026-12-02 | **Fail — bug 3** |

## Bugs found in the export
1. **Review branch due date empty.** `Set Review Due Date` names its field `=due_date` (with a leading `=`), so it creates a field literally called `=due_date`. `Save Review Handoff` reads `$json.due_date`, which is empty.
2. **Incomplete branch due date empty.** There is no due-date node on that branch, and `Save Incomplete Handoff` maps Due Date to just `=`. Every incomplete handoff lands with a blank due date.
3. **Unknown service_type → blank owner.** `Assign Owner (Service Type)` has no fallback. A service type outside the 7 mapped values gets an empty `assigned_owner`, but the task is still marked Assigned.
4. **Schedule every 1 minute.** Reads the whole sheet every minute and risks overlapping runs — a second run can append a duplicate before the first run flips `processing_status` to Processed. Idempotency relies only on that flip, not on anything atomic.
5. Minor: `Client Name` mappings in all three Save nodes are written `=    {{ ... }}` with leading spaces. Harmless in n8n, but sloppy.

## Fixes applied (local copy only — NOT pushed yet)
File: `Case Intake to Handoff Automation System - FIXED.json` (17 nodes, JSON validated, all connections resolve)
- Set Review Due Date: `=due_date` → `due_date`
- Save Incomplete Handoff: Due Date `=` → +3 days from today (same default SLA as the Ready branch)
- Assign Owner: unknown service_type → `Ops Manager` fallback
- Schedule Trigger: every 1 minute → every 15 minutes

Expected output after fixes is in `EXPECTED_Handoff_Control.csv` (5 handoffs; CASE-105 correctly skipped).

## What still needs a live run (cannot do from here)
I have no n8n instance connected and no Google Sheets credentials for Arjun. The live test needs, in Arjun's own n8n:
1. Create a test Google Sheet from `Incoming_Cases.csv` — tabs `Incoming_Cases` and `Handoff_Control` (headers as in the CSVs, fictional data only).
2. Import the FIXED workflow, keep it inactive, select the test sheet + Google Sheets credentials in each Sheets node, replace `REPLACE_WITH_YOUR_TEST_SHEET_ID`.
3. Execute once manually (not via the schedule). Check: 5 rows in Handoff_Control matching `EXPECTED_Handoff_Control.csv`, all 6 intake rows now `Processed` except — actually all New rows become Processed, CASE-105 was already Processed.
4. Execute again immediately. Check: 0 new handoff rows (idempotency).
5. Only then activate the schedule.

## To finish the repo
- Push the fixed workflow + test CSVs + this report, and add a "Tested 1 Dec 2026" section to the README with the 5-row expected output.
- That makes it a verified, importable n8n project instead of an unproven export.
