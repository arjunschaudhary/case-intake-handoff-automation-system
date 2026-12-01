# Case Intake to Handoff Automation System

## Overview
This project automates the transformation of incoming client/onboarding cases into structured internal handoff tasks.

The system validates case readiness, assigns ownership based on service type, sets due dates based on priority, and ensures cases are processed only once.

---

## Problem
In many operations teams, incoming requests are:
- unstructured
- inconsistently assigned
- manually tracked
- prone to duplication

This leads to delays, confusion, and missed follow-ups.

---

## Solution
Built an automated workflow using n8n that:

- reads new cases from a central intake sheet  
- validates readiness status  
- routes cases to the correct team  
- assigns task status  
- sets due dates based on priority  
- handles exceptions (review / incomplete cases)  
- creates structured handoff records  
- prevents duplicate processing  

---

## Workflow Logic

### Input
Incoming_Cases sheet:
- client_name  
- service_type
- company_name
- priority  
- readiness_status  
- notes_summary  
- processing_status  
- case_id  

---

### Processing
1. Detect new cases (`processing_status = New`)  
2. Validate readiness  
3. Branch logic:
   - Ready → assign team + due date  
   - Review Needed → assign Ops Manager  
   - Incomplete → send to onboarding team  
4. Create handoff record  
5. Mark original case as processed  

---

### Output
Handoff_Control sheet:
- Case ID  
- Client Name  
- Company Name  
- Assigned Owner  
- Task Status  
- Created Date  
- Due Date  
- Escalation Flag  
- Notes  

---

## Import the example

Import the inactive n8n workflow from `workflow-export/`. Select your own test spreadsheet and Google Sheets credentials in each Sheets node, then reselect the intake or handoff tab as appropriate. Run with fictional records before enabling the schedule.

## Screenshots

### Workflow Overview
![Workflow](screenshots/workflow-overview.png)

### Incoming Cases
![Incoming Cases](screenshots/incoming-cases.png)

### Handoff Control Output
![Handoff Control](screenshots/handoff-control.png)

---

## Key Features

- Automated case routing  
- Priority-based SLA (due dates)  
- Exception handling (review / incomplete)  
- Idempotent processing (no duplicates)  
- Clear separation of intake vs execution  

---

## Tools Used

- n8n (workflow automation)  
- Google Sheets (data layer)  

---

## Outcome

- Reduced manual task assignment  
- Improved clarity of ownership  
- Standardized workflow structure  
- Prevented duplicate processing

---

## Verification — 1 Dec 2026

Simulated the exported workflow against fictional test data (`test-data/Incoming_Cases.csv`, 6 rows). Found and fixed 3 bugs in the 27 Nov sanitised export:

- **Review branch due date was empty** — `Set Review Due Date` named its field `=due_date`, so `Save Review Handoff` read an empty `$json.due_date`.
- **Incomplete branch due date was empty** — no due-date node on that branch, and `Save Incomplete Handoff` mapped Due Date to `=`.
- **Unknown service type gave a blank owner** — the owner map had no fallback.

Fixed workflow: `workflow-export/Case Intake to Handoff Automation System - FIXED.json` (17 nodes). Changes: review due-date field renamed to `due_date`, incomplete due date set to +3 days, unknown service falls back to `Ops Manager`, schedule slowed from every 1 minute to every 15 minutes.

Expected result: 5 handoff rows in `test-data/EXPECTED_Handoff_Control.csv`; the already-`Processed` row is correctly skipped (no duplicate). Full report: `TEST_REPORT.md`.

Live import test in a real n8n instance with a test Google Sheet is still to be done — see `TEST_REPORT.md` for the runbook.
