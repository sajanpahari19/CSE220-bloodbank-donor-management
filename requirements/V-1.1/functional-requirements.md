# Document Title: Functional Requirements Specification
# Document ID: DOC-01
# Version: 1.1
# Project: Blood Bank / Donor Management System
# Author: Sajan Pahari
# Stakeholder: SH-01 Blood Bank Manager
# Reviewed By: Sameer Kumar Shrestha (Product Owner proxy)
# Approved By: Professor Gaman Aryal
# Created On: 2026-10-30
# Last Updated: 2026-11-23
# Status: Approved
# Change Description: After SP-1 review: FR-07 adds discard reason and donor flag; FR-10 specifies FEFO and traceability; new FR-14 emergency donor call-out

---

## 1. Purpose
This document lists the functional requirements of the Blood Bank / Donor Management System. Each requirement has a unique ID and is traced to a user story and sprint.

## 2. Functional Requirements

| ID | Requirement | Priority | Sprint | User Story | Status |
|---|---|---|---|---|---|
| FR-01 | The system shall allow a donor to register with full name, date of birth, gender, phone, email, address and ABO/Rh blood group, and shall reject a phone number or email that is already registered. | High | SP-1 | US-01 | Implemented |
| FR-02 | The system shall authenticate users by email or phone and password, and shall lock an account for 15 minutes after 5 consecutive failed attempts. | High | SP-1 | US-02 | Implemented |
| FR-03 | The system shall enforce role-based access for five roles: Donor, Blood Bank Staff, Lab Technician, Hospital User and Administrator. | High | SP-1 | US-02 | Implemented |
| FR-04 | The system shall screen donor eligibility before donation: age 18–60, weight at least 45 kg, hemoglobin at least 12.5 g/dL, at least 90 days since the last whole-blood donation, and a health questionnaire with temporary deferrals. | High | SP-1 | US-03 | Implemented |
| FR-05 | The system shall let an eligible donor book, reschedule or cancel one active appointment at a blood bank or camp, limited by slot capacity. | High | SP-1 | US-04 | Implemented |
| FR-06 | The system shall record a donation, generate a unique bag number, and create blood units per component with expiry dates (whole blood 35 days, red cells 42 days, platelets 5 days, plasma 1 year). | High | SP-1 | US-05 | Implemented |
| FR-07 | The system shall record five screening results per unit and move the unit from Quarantined to Available, or to Discarded if any result is reactive; every discard shall record a reason, and a reactive donor shall be flagged for counselling and deferral. | High | SP-2 | US-06 | Planned (in SP-2) |
| FR-08 | The system shall let hospital users search available (non-expired, released) stock by blood group, component and blood bank. | High | SP-2 | US-07 | Planned (in SP-2) |
| FR-09 | The system shall let hospital users submit a blood request with patient details, blood group, component, number of units, urgency (Routine, Urgent, Emergency) and a requisition form. | High | SP-2 | US-08 | Planned (in SP-2) |
| FR-10 | The system shall let staff approve or reject a request (a rejection requires a reason) and issue units using First-Expiry-First-Out (FEFO), linking each issued unit to the request and patient for traceability. | High | SP-2 | US-09 | Planned (in SP-2) |
| FR-11 | The system shall raise an alert on the staff dashboard and by email when stock of a blood group falls below its minimum level or a unit is within 3 days of expiry. | Medium | SP-2 | US-10 | Planned (in SP-2) |
| FR-12 | The system shall show a donor's donation history and allow download of a donation certificate. | Low | SP-3 (Backlog) | US-11 | Planned |
| FR-13 | The system shall generate monthly reports of donations, issues, discards and wastage per blood bank. | Medium | SP-3 (Backlog) | US-12 | Planned |
| FR-14 | When an Emergency request cannot be met from stock, the system shall notify eligible donors of the matching blood group within 5 km by SMS and email (emergency donor call-out). | Medium | SP-2 | US-10 | Planned (in SP-2) |

## 3. Changes from V-1.0
- **FR-07** updated: discard reason and donor counselling flag added (lab technician feedback in SP-1 review).
- **FR-10** updated: FEFO issuing and donor-to-patient traceability made explicit.
- **FR-14** added: emergency donor call-out (blood bank manager request in SP-1 review).

## Version History

| Version | Date | Author | Reviewer | Change |
|---|---|---|---|---|
| V-1.0 | 2026-11-03 | Sajan Pahari | Sameer Kumar Shrestha (Product Owner proxy) | Initial draft: FR-01 to FR-13 |
| V-1.1 | 2026-11-23 | Sajan Pahari | Sameer Kumar Shrestha (Product Owner proxy) | After SP-1 review: FR-07 adds discard reason and donor flag; FR-10 specifies FEFO and traceability; new FR-14 emergency donor call-out |
