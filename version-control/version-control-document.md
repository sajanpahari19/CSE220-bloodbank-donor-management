# Document Title: Version Control Document
# Document ID: DOC-08
# Version: 1.0
# Project: Blood Bank / Donor Management System
# Author: Sajan Pahari
# Stakeholder: SH-08 Instructor
# Reviewed By: Sameer Kumar Shrestha (Product Owner proxy)
# Approved By: Professor Gaman Aryal
# Created On: 2026-12-07
# Last Updated: 2026-12-08
# Status: Approved
# Change Description: History of all versioned artifacts

---

## Versioned Artifacts

| Doc ID | Title | Version | Author | Reviewer | Date | Status | Change |
|---|---|---|---|---|---|---|---|
| DOC-01 | Functional Requirements Specification | V-1.0 | Sajan Pahari | Sameer Kumar Shrestha (Product Owner proxy) | 2026-11-03 | Approved | Initial draft: FR-01 to FR-13 |
| DOC-01 | Functional Requirements Specification | V-1.1 | Sajan Pahari | Sameer Kumar Shrestha (Product Owner proxy) | 2026-11-23 | Approved | After SP-1 review: FR-07 adds discard reason and donor flag; FR-10 specifies FEFO and traceability; new FR-14 emergency donor call-out |
| DOC-02 | Non-Functional Requirements Specification | V-1.0 | Bibek Thapa Magar | Sajan Pahari (Scrum Master) | 2026-11-03 | Approved | Initial draft: NFR-01 to NFR-09 |
| DOC-03 | Stakeholder Analysis | V-1.0 | Sajan Pahari | Bibek Thapa Magar (QA Lead) | 2026-10-30 | Approved | Stakeholders SH-01 to SH-08 with power/interest grid |
| DOC-04 | Requirement Gathering Techniques | V-1.0 | Sameer Kumar Shrestha | Sajan Pahari (Scrum Master) | 2026-10-30 | Approved | Six techniques and their outputs |
| DOC-05 | UML Design Specification | V-1.0 | Sameer Kumar Shrestha | Bibek Thapa Magar (QA Lead) | 2026-11-06 | Approved | D-UC-01, D-UC-02, D-CL-01, D-SQ-01, D-SQ-02, D-ACT-01, D-ACT-02 |
| DOC-05 | UML Design Specification | V-1.1 | Sameer Kumar Shrestha | Bibek Thapa Magar (QA Lead) | 2026-11-25 | Approved | D-CL-01 adds Notification/discardReason/FEFO method; D-ACT-02 adds emergency donor call-out branch (FR-14) |
| DOC-06 | Test Case Specification & Test Matrix | V-1.0 | Bibek Thapa Magar | Sajan Pahari (Scrum Master) | 2026-11-20 | Approved | 40 Sprint 1 test cases (T-102 to T-110), BUG-01 to BUG-03 |
| DOC-06 | Test Case Specification & Test Matrix | V-1.1 | Bibek Thapa Magar | Sajan Pahari (Scrum Master) | 2026-12-04 | Approved | Adds 40 Sprint 2 test cases (T-202 to T-210), BUG-04, BUG-05; 1 pending |
| DOC-07 | Deployment & Maintenance Plan | V-1.0 | Bibek Thapa Magar | Sameer Kumar Shrestha (Product Owner proxy) | 2026-12-10 | Approved | Phased deployment plan; MNT-01 to MNT-06 |
| DOC-08 | Version Control Document | V-1.0 | Sajan Pahari | Sameer Kumar Shrestha (Product Owner proxy) | 2026-12-08 | Approved | History of all versioned artifacts |
| DOC-09 | Project Management Plan (Backlog, Sprints, Gantt) | V-1.0 | Sajan Pahari | Bibek Thapa Magar (QA Lead) | 2026-11-06 | Approved | Backlog US-01–US-12, Sprint 1 plan |
| DOC-09 | Project Management Plan (Backlog, Sprints, Gantt) | V-1.1 | Sajan Pahari | Bibek Thapa Magar (QA Lead) | 2026-11-20 | Approved | Sprint 2 plan, updated capacity for Thanksgiving |

## Versioning Rules
- Semantic versions: V-MAJOR.MINOR. A MINOR bump (V-1.0 → V-1.1) adds or clarifies items; a MAJOR bump would change scope.
- Each new version is saved in its own folder (`/requirements/V-1.1/`, `/design/V-1.1/`, `/testing/V-1.1/`); older versions are never overwritten.
- Every change is made on a personal branch, committed with an ID-tagged message and merged through a reviewed pull request.
