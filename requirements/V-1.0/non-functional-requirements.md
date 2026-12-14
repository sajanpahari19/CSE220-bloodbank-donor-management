# Document Title: Non-Functional Requirements Specification
# Document ID: DOC-02
# Version: 1.0
# Project: Blood Bank / Donor Management System
# Author: Bibek Thapa Magar
# Stakeholder: SH-05 System Administrator
# Reviewed By: Sajan Pahari (Scrum Master)
# Approved By: Professor Gaman Aryal
# Created On: 2026-11-02
# Last Updated: 2026-11-03
# Status: Approved
# Change Description: Initial draft: NFR-01 to NFR-09

---

## Non-Functional Requirements

| ID | Requirement | Category |
|---|---|---|
| NFR-01 | Search and dashboard pages shall respond within 2 seconds for 95% of requests with 10,000 blood units in stock. | Performance |
| NFR-02 | Passwords shall be stored as salted bcrypt hashes and all traffic shall use HTTPS (TLS 1.2 or later). | Security |
| NFR-03 | Donor health and screening data shall be visible only to authorized roles, and every view or change shall be written to an audit log. | Privacy / Compliance |
| NFR-04 | The system shall be available 99.5% of the time each month, excluding announced maintenance. | Availability |
| NFR-05 | A first-time donor shall be able to register in 5 minutes or less on a mobile browser; the interface shall support English and Nepali. | Usability |
| NFR-06 | The database shall be backed up daily; maximum data loss (RPO) 24 hours and recovery time (RTO) 4 hours. | Reliability |
| NFR-07 | The system shall support at least 50 blood banks and 100,000 registered donors without redesign. | Scalability |
| NFR-08 | Every blood unit shall be traceable from donor to recipient, and records shall be kept for at least 10 years. | Traceability |
| NFR-09 | The system shall use a layered, modular design so that a module (e.g., SMS gateway) can be replaced without changing others. | Maintainability |

## Version History

| Version | Date | Author | Reviewer | Change |
|---|---|---|---|---|
| V-1.0 | 2026-11-03 | Bibek Thapa Magar | Sajan Pahari (Scrum Master) | Initial draft: NFR-01 to NFR-09 |
