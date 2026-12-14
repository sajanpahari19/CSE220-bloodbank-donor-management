# Sprint Ceremonies — Blood Bank / Donor Management System

## Sprint Capacity

| Sprint | Dates | Holidays | Working days | Capacity (h) | Committed pts | Completed pts |
|---|---|---|---|---|---|---|
| SP-1 | 2026-11-09 → 2026-11-20 | Veterans Day (Wed 11 Nov 2026) | 9 | 135 | 26 | 26 |
| SP-2 | 2026-11-23 → 2026-12-04 | Thanksgiving (Thu 26 – Fri 27 Nov 2026) | 8 | 120 | 24 | 24 |

Capacity = working days × 3 people × 5 focus hours/day.

## Daily Stand-ups

### 2026-11-12 — SP-1
Attendees: Sajan, Sameer, Bibek

| Member | Yesterday | Today | Blockers |
|---|---|---|---|
| Sajan | Finished the role/permission matrix (T-103) and started donor registration (T-102). | Finish duplicate-email check for T-102. | None |
| Sameer | Finished the registration form design (T-101). | Start login and account lockout (T-104). | None |
| Bibek | Finished eligibility rules (T-105) with the medical officer's thresholds. | Design appointment slots (T-107) and start writing Sprint 1 test cases (T-111). | Waiting for confirmation of camp slot capacity from SH-01 |

### 2026-11-17 — SP-1
Attendees: Sajan, Sameer, Bibek

| Member | Yesterday | Today | Blockers |
|---|---|---|---|
| Sajan | Merged T-102 to main via PR; drafted the bag-number scheme (T-109). | Finish T-109 and review Sameer's PR. | None |
| Sameer | Finished T-104; working on eligibility engine (T-106). | Finish T-106, then start T-110. | Merge conflict on README.md — resolved with Sajan |
| Bibek | Finished booking and cancellation (T-108); 30 of 40 test cases written. | Finish test cases; prepare test data. | None |

### 2026-11-30 — SP-2
Attendees: Sajan, Sameer, Bibek

| Member | Yesterday | Today | Blockers |
|---|---|---|---|
| Sajan | Updated FR to V-1.1 (FEFO, discard reason, FR-14) and finished the approval workflow (T-207). | Start stock search (T-204). | None |
| Sameer | Updated UML to V-1.1 (T-212); screening logic (T-202) in final review. | Start FEFO issuing (T-208). | None |
| Bibek | Request form submission (T-206) nearly done. | Write Sprint 2 test cases (T-213). | Thanksgiving break cut two working days; re-planned T-206 end date |

### 2026-12-02 — SP-2
Attendees: Sajan, Sameer, Bibek

| Member | Yesterday | Today | Blockers |
|---|---|---|---|
| Sajan | Finished stock search (T-204). | Start alerts and call-out (T-210). | None |
| Sameer | FEFO allocation logic done; testing concurrency case. | Finish T-208 and open PR. | None |
| Bibek | Finished thresholds/templates (T-209); 40 Sprint 2 test cases written. | Set up test data for execution (T-214). | SMS gateway sandbox account not approved yet |

## Sprint Review & Retrospective

| Sprint | What went well | What didn't go well | Action items |
|---|---|---|---|
| SP-1 | All 5 planned stories (26 points) done; IDs on every card made Trello and GitHub easy to cross-check; daily stand-ups kept everyone aligned. | 3 bugs found in testing, 2 of them at boundary values; README merge conflict; eligibility rules arrived late from the medical officer. | Write boundary-value acceptance criteria before building; always pull main before branching; involve SH-03 in sprint planning. |
| SP-2 | 24 of 24 points done despite the Thanksgiving holiday; boundary checklist reduced defects; FR and UML changes tracked cleanly as V-1.1. | SMS gateway sandbox was not ready, so TC-T-210-07 is pending; 2 bugs in notification/caching paths. | Request external service accounts in Pre-Sprint; carry TC-T-210-07 into Sprint 3 with US-11 and US-12. |
