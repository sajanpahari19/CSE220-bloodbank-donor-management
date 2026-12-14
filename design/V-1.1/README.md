# Document Title: UML Design Specification
# Document ID: DOC-05
# Version: 1.1
# Project: Blood Bank / Donor Management System
# Author: Sameer Kumar Shrestha
# Stakeholder: SH-01 Blood Bank Manager
# Reviewed By: Bibek Thapa Magar (QA Lead)
# Approved By: Professor Gaman Aryal
# Created On: 2026-11-02
# Last Updated: 2026-11-25
# Status: Approved
# Change Description: D-CL-01 adds Notification/discardReason/FEFO method; D-ACT-02 adds emergency donor call-out branch (FR-14)

---

## Diagrams in this version

| Diagram ID | Name | File | Traces to |
|---|---|---|---|
| D-CL-01 | Class Diagram – Domain Model | class-diagram.png | All |
| D-ACT-02 | Activity – Blood Request Processing | activity-diagram-02.png | US-08–US-10 |

Source files are PlantUML (`source/*.puml`). Render with `java -jar plantuml.jar -tpng source/*.puml` or paste into https://www.plantuml.com/plantuml.

Only changed diagrams are stored here; unchanged diagrams remain current in `/design/V-1.0/`.

## Version History

| Version | Date | Author | Reviewer | Change |
|---|---|---|---|---|
| V-1.0 | 2026-11-06 | Sameer Kumar Shrestha | Bibek Thapa Magar (QA Lead) | D-UC-01, D-UC-02, D-CL-01, D-SQ-01, D-SQ-02, D-ACT-01, D-ACT-02 |
| V-1.1 | 2026-11-25 | Sameer Kumar Shrestha | Bibek Thapa Magar (QA Lead) | D-CL-01 adds Notification/discardReason/FEFO method; D-ACT-02 adds emergency donor call-out branch (FR-14) |
