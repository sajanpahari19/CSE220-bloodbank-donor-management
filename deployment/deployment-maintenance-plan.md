# Document Title: Deployment & Maintenance Plan
# Document ID: DOC-07
# Version: 1.0
# Project: Blood Bank / Donor Management System
# Author: Bibek Thapa Magar
# Stakeholder: SH-05 System Administrator
# Reviewed By: Sameer Kumar Shrestha (Product Owner proxy)
# Approved By: Professor Gaman Aryal
# Created On: 2026-12-07
# Last Updated: 2026-12-10
# Status: Approved
# Change Description: Phased deployment plan; MNT-01 to MNT-06

---

## 1. Deployment Plan

| Step | Activity | Owner |
|---|---|---|
| DEP-01 | Environments: Development → Test → Staging → Production, each with its own database | Sameer |
| DEP-02 | Hosting: web application on a cloud virtual server behind HTTPS; managed relational database with daily backups | Sameer |
| DEP-03 | Data migration: import donor and stock records from paper registers / spreadsheets, validated by staff | Sajan |
| DEP-04 | Pilot: go live at one blood bank for 4 weeks with parallel paper records | All |
| DEP-05 | Training: 2-hour sessions for staff, lab technicians and hospital users; quick-start guide for donors | Bibek |
| DEP-06 | Go/No-Go check: all High-priority test cases pass, no open High bugs, backup restore tested | Bibek |
| DEP-07 | Rollback: keep previous release and database snapshot; switch back within 1 hour if a critical defect appears | Sameer |
| DEP-08 | Full rollout to other blood banks in phases after a successful pilot | All |

## 2. Maintenance Plan

| ID | Task | Frequency | Owner |
|---|---|---|---|
| MNT-01 | Database backup and restore check | Daily (backup) / monthly (restore test) | Bibek |
| MNT-02 | Security patches for OS, framework and libraries | Monthly or on critical advisory | Sameer |
| MNT-03 | Performance review against NFR-01 | Quarterly | Sajan |
| MNT-04 | Audit-log review for donor data access (NFR-03) | Monthly | Sajan |
| MNT-05 | Bug triage meeting | Weekly | All |
| MNT-06 | Update eligibility/screening rules when guidelines change | As needed (reviewed twice a year) | Bibek |

Maintenance types covered: corrective (bug fixes from MNT-05), adaptive (rule changes MNT-06), perfective (performance MNT-03) and preventive (backups and patches MNT-01, MNT-02).

## Version History

| Version | Date | Author | Reviewer | Change |
|---|---|---|---|---|
| V-1.0 | 2026-12-10 | Bibek Thapa Magar | Sameer Kumar Shrestha (Product Owner proxy) | Phased deployment plan; MNT-01 to MNT-06 |
