# Document Title: Functional Requirements Specification
# Document ID: DOC-01
# Version: 1.0
# Project: Blood Bank / Donor Management System
# Author: Sajan Pahari
# Stakeholder: SH-01 Blood Bank Manager
# Reviewed By: Sameer Kumar Shrestha (Product Owner proxy)
# Approved By: Professor Gaman Aryal
# Created On: 2026-10-30
# Last Updated: 2026-11-03
# Status: Approved
# Change Description: Initial draft: FR-01 to FR-13

---

## 1. Purpose
This document lists the functional requirements of the Blood Bank / Donor Management System. Each requirement has a unique ID and is traced to a user story and sprint.

## 2. Functional Requirements

| ID | Requirement | Priority | Sprint | User Story | Status |
|---|---|---|---|---|---|
| FR-01 | The system shall allow a donor to register with full name, date of birth, gender, phone, email, address and ABO/Rh blood group, and shall reject a phone number or email that is already registered. | High | SP-1 | US-01 | Planned |
| FR-02 | The system shall authenticate users by email or phone and password, and shall lock an account for 15 minutes after 5 consecutive failed attempts. | High | SP-1 | US-02 | Planned |
| FR-03 | The system shall enforce role-based access for five roles: Donor, Blood Bank Staff, Lab Technician, Hospital User and Administrator. | High | SP-1 | US-02 | Planned |
| FR-04 | The system shall screen donor eligibility before donation: age 18–60, weight at least 45 kg, hemoglobin at least 12.5 g/dL, at least 90 days since the last whole-blood donation, and a health questionnaire with temporary deferrals. | High | SP-1 | US-03 | Planned |
| FR-05 | The system shall let an eligible donor book, reschedule or cancel one active appointment at a blood bank or camp, limited by slot capacity. | High | SP-1 | US-04 | Planned |
| FR-06 | The system shall record a donation, generate a unique bag number, and create blood units per component with expiry dates (whole blood 35 days, red cells 42 days, platelets 5 days, plasma 1 year). | High | SP-1 | US-05 | Planned |
| FR-07 | The system shall record five screening results per unit and move the unit from Quarantined to Available, or to Discarded if any result is reactive. | High | SP-2 | US-06 | Planned |
| FR-08 | The system shall let hospital users search available (non-expired, released) stock by blood group, component and blood bank. | High | SP-2 | US-07 | Planned |
| FR-09 | The system shall let hospital users submit a blood request with patient details, blood group, component, number of units, urgency (Routine, Urgent, Emergency) and a requisition form. | High | SP-2 | US-08 | Planned |
| FR-10 | The system shall let staff approve or reject a request (with a reason) and issue units. | High | SP-2 | US-09 | Planned |
| FR-11 | The system shall raise an alert on the staff dashboard and by email when stock of a blood group falls below its minimum level or a unit is within 3 days of expiry. | Medium | SP-2 | US-10 | Planned |
| FR-12 | The system shall show a donor's donation history and allow download of a donation certificate. | Low | SP-3 (Backlog) | US-11 | Planned |
| FR-13 | The system shall generate monthly reports of donations, issues, discards and wastage per blood bank. | Medium | SP-3 (Backlog) | US-12 | Planned |

## Version History

| Version | Date | Author | Reviewer | Change |
|---|---|---|---|---|
| V-1.0 | 2026-11-03 | Sajan Pahari | Sameer Kumar Shrestha (Product Owner proxy) | Initial draft: FR-01 to FR-13 |
