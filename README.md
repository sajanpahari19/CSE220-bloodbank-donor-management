# CSE220-bloodbank-donor-management

**Blood Bank / Donor Management System** — CSE 220 Principles of Software Engineering, Lesson 8 Course Project
International American University · Professor Gaman Aryal

A web-based system that lets donors register, check eligibility and book donations, lets blood bank staff and lab technicians track every blood unit from collection to issue, and lets hospitals search stock and request blood. This repository stores the project's **documents and designs** (no code), managed with Agile Scrum across two sprints.

## Team and Git details

| Member | Role | GitHub branch | GitHub username |
|---|---|---|---|
| Sajan Pahari | Scrum Master & Requirements Analyst | `sajan_pahari` | _add your username_ |
| Sameer Kumar Shrestha | Product Owner (proxy) & System Designer | `sameer_shrestha` | _add your username_ |
| Bibek Thapa Magar | QA Lead & Deployment Planner | `bibek_thapamagar` | _add your username_ |

## Repository structure

```
CSE220-bloodbank-donor-management/
├── requirements/
│   ├── V-1.0/  functional-requirements.md, non-functional-requirements.md,
│   │           stakeholder-analysis.md, requirement-gathering-techniques.md
│   └── V-1.1/  functional-requirements.md   (updated after Sprint 1 review)
├── design/
│   ├── V-1.0/  use-case-diagram-01/02.png, class-diagram.png, sequence-diagram-01/02.png,
│   │           activity-diagram-01/02.png, source/*.puml, README.md
│   └── V-1.1/  class-diagram.png, activity-diagram-02.png (updated), README.md
├── testing/
│   ├── V-1.0/  test-cases.xlsx, test-matrix.xlsx   (Sprint 1: 40 test cases)
│   └── V-1.1/  test-cases.xlsx, test-matrix.xlsx   (Sprint 1 + 2: 80 test cases)
├── project-management/
│   ├── product-backlog.xlsx, sprint1-tasks.xlsx, sprint2-tasks.xlsx
│   ├── gantt-chart.xlsx, gantt-chart.png, sprint-ceremonies.md
│   ├── sprint1-trello-screenshots/
│   └── sprint2-trello-screenshots/
├── deployment/       deployment-maintenance-plan.md
├── version-control/  version-control-document.md, version-control-document.xlsx
└── README.md
```

## ID convention

EP- epics · US- user stories · T- tasks/Trello cards · BUG- defects · FR-/NFR- requirements · D-UC-/D-CL-/D-SQ-/D-ACT- diagrams · TC-T-xxx-yy test cases (grouped by ticket) · SH- stakeholders · DOC- documents · SP- sprints · V- versions. Full register: `version-control/version-control-document.xlsx` → *ID Register*.

## Branching and commits

- `main` is protected; each member works on their own branch (`firstname_lastname`) and merges through a pull request reviewed by another member.
- Commit messages start with the artifact ID, e.g. `[FR-14] Add emergency donor call-out requirement (V-1.1)`.

## Sprints

| Sprint | Dates | Goal | Stories | Points |
|---|---|---|---|---|
| SP-1 | Nov 9 – Nov 20, 2026 | Core Foundation | US-01 – US-05 | 26 |
| SP-2 | Nov 23 – Dec 4, 2026 | Inventory, Requests & Alerts | US-06 – US-10 | 24 |
| SP-3 (planned) | — | History & Reports | US-11, US-12 | 8 |
