# Document Title: UML Design Specification
# Document ID: DOC-05
# Version: 1.0
# Project: Blood Bank / Donor Management System
# Author: Sameer Kumar Shrestha
# Stakeholder: SH-01 Blood Bank Manager
# Reviewed By: Bibek Thapa Magar (QA Lead)
# Approved By: Professor Gaman Aryal
# Created On: 2026-11-02
# Last Updated: 2026-11-06
# Status: Approved
# Change Description: D-UC-01, D-UC-02, D-CL-01, D-SQ-01, D-SQ-02, D-ACT-01, D-ACT-02

---

## Diagrams in this version

| Diagram ID | Name | File | Traces to |
|---|---|---|---|
| D-UC-01 | Use Case – Donor & Donation Management | use-case-diagram-01.png | US-01–US-05 |
| D-UC-02 | Use Case – Inventory, Request & Issue | use-case-diagram-02.png | US-06–US-10 |
| D-CL-01 | Class Diagram – Domain Model | class-diagram.png | All |
| D-SQ-01 | Sequence – Book Donation Appointment | sequence-diagram-01.png | US-03, US-04 |
| D-SQ-02 | Sequence – Request, Approve & Issue Blood | sequence-diagram-02.png | US-08, US-09 |
| D-ACT-01 | Activity – Blood Donation Process | activity-diagram-01.png | US-03–US-06 |
| D-ACT-02 | Activity – Blood Request Processing | activity-diagram-02.png | US-08–US-10 |

Source files are PlantUML (`source/*.puml`). Render with `java -jar plantuml.jar -tpng source/*.puml` or paste into https://www.plantuml.com/plantuml.

## Version History

| Version | Date | Author | Reviewer | Change |
|---|---|---|---|---|
| V-1.0 | 2026-11-06 | Sameer Kumar Shrestha | Bibek Thapa Magar (QA Lead) | D-UC-01, D-UC-02, D-CL-01, D-SQ-01, D-SQ-02, D-ACT-01, D-ACT-02 |
