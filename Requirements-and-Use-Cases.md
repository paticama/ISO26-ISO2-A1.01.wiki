# System Requirements & Use Cases

This document constitutes the official engineering baseline for system functional requirements and formal use cases for the **Comprehensive Management System for Radiodiagnostics and Medical Imaging (SESCAM)**, developed by team **ISO26-ISO2-A1.01**.

---

## 1. Prioritization Methodology

In accordance with **ISO/IEC/IEEE 29148:2018** (Systems and software engineering — Life cycle processes — Requirements engineering) and the **Unified Software Development Process (UP)**, requirements and use cases are systematically prioritized to govern their implementation across iterative development sprints (1-week Scrum cadence).

### Evaluation Criteria

1. **Architectural Significance & Technical Risk (Criterion 1):**
   - **High Priority:** Items that exercise core architectural boundaries (client-server remoting, data access layer, session tokens, audit logging), validate critical domain models, or eliminate high technical uncertainty. Must be implemented during the **Elaboration** phase to stabilize the architectural baseline.
   - **Medium / Low Priority:** Items following established CRUD or UI reporting mechanics without novel architectural challenges.

2. **Core Clinical & Stakeholder Value (Criterion 2):**
   - **High Priority:** Essential, non-negotiable capabilities required for healthcare workflows (e.g., prescribing imaging procedures, registering patients, viewing scheduled appointments).
   - **Medium / Low Priority:** Secondary enhancements, surveys, and optional metrics that do not block core operations.

3. **Dependency & Precedence Hierarchy (Criterion 3):**
   - If requirement/use case $B$ depends on domain state or services produced by $A$, $A$ **strictly precedes** $B$ and receives equal or higher scheduling priority.

### Priority Level Mapping (ISO/IEC/IEEE 29148)

| Priority Tier (ISO 29148) | Definition | Iteration Target |
| :---: | :--- | :---: |
| **High** | Essential capability or foundational architectural component. Non-negotiable for system viability. | **Elaboration Phase** (Sprints 1–3) |
| **Medium** | Standard operational workflow building upon established architecture. High stakeholder value. | **Construction Phase** (Sprints 4–7) |
| **Low** | Supplementary feature, elective analytics, or deferred survey report. Can be postponed without risk. | **Late Construction** (Sprints 8+) |

---

## 2. Functional Requirements Catalogue

### 2.1 Patient Subsystem (Lead: Alba De La Mata Domínguez)

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PAT-01** | The system must display the scheduled appointments of the patient | — | High | `UC-PAT-01` ([#71](https://github.com/paticama/ISO26-ISO2-A1.01/issues/71)) |
| **FR-PAT-02** | The system must display information about a scheduled appointment | FR-PAT-01 | High | `UC-PAT-01` ([#71](https://github.com/paticama/ISO26-ISO2-A1.01/issues/71)) |
| **FR-PAT-03** | The system must manage the confirmation of a scheduled appointment | FR-PAT-01 | Medium | `UC-PAT-02` ([#72](https://github.com/paticama/ISO26-ISO2-A1.01/issues/72)) |
| **FR-PAT-04** | The system must manage the rescheduling requests of a scheduled appointment | FR-PAT-01 | Low | `UC-PAT-03` ([#73](https://github.com/paticama/ISO26-ISO2-A1.01/issues/73)) |
| **FR-PAT-05** | The system must manage the cancellation of a scheduled appointment | FR-PAT-01 | Medium | `UC-PAT-04` ([#74](https://github.com/paticama/ISO26-ISO2-A1.01/issues/74)) |
| **FR-PAT-06** | The system must send notifications and reminders | — | Medium | `UC-PAT-05` ([#75](https://github.com/paticama/ISO26-ISO2-A1.01/issues/75)) |
| **FR-PAT-07** | The system must notify and provide reminders for appointment schedules | FR-PAT-06 | Medium | `UC-PAT-05` ([#75](https://github.com/paticama/ISO26-ISO2-A1.01/issues/75)) |
| **FR-PAT-08** | The system must notify and provide reminders for pre-procedure preparation instructions | FR-PAT-06 | Low | `CU-PAT-06` ([#76](https://github.com/paticama/ISO26-ISO2-A1.01/issues/76)) |
| **FR-PAT-09** | The system must notify and provide reminders for diagnosis report availability | FR-PAT-06 | Low | `CU07` ([#77](https://github.com/paticama/ISO26-ISO2-A1.01/issues/77)) |
| **FR-PAT-10** | The system must display the historical records of completed diagnostic procedures | — | High | `CU08` ([#78](https://github.com/paticama/ISO26-ISO2-A1.01/issues/78)) |
| **FR-PAT-11** | The system must display information about a historical record of completed diagnostic procedures | FR-PAT-10 | High | `CU08` ([#78](https://github.com/paticama/ISO26-ISO2-A1.01/issues/78)) |
| **FR-PAT-12** | The system must take in incident reports | — | High | `CU09` ([#79](https://github.com/paticama/ISO26-ISO2-A1.01/issues/79)) |
| **FR-PAT-13** | The system must take in satisfaction surveys | — | High | `CU10` ([#80](https://github.com/paticama/ISO26-ISO2-A1.01/issues/80)) |
| **FR-PAT-14** | The system must display scheduled follow-up examinations and periodic checkups | FR-PAT-01 | High | `CU12` ([#82](https://github.com/paticama/ISO26-ISO2-A1.01/issues/82)) |
| **FR-PAT-15** | The system must display information of a scheduled follow-up examination or periodic checkup | FR-PAT-14 | High | `CU12` ([#82](https://github.com/paticama/ISO26-ISO2-A1.01/issues/82)) |
| **FR-PAT-16** | The system must display clinical guidelines concerning a scheduled follow-up examination or periodic checkup | FR-PAT-15 | Medium | `CU11` ([#81](https://github.com/paticama/ISO26-ISO2-A1.01/issues/81)) |
| **FR-PAT-17** | The system must display information of a clinical guideline | FR-PAT-16 | Medium | `CU11` ([#81](https://github.com/paticama/ISO26-ISO2-A1.01/issues/81)) |

---

### 2.2 Physician Subsystem (Lead: Victoria Rodríguez Álamo)

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PHY-01** | The system shall enable physicians to prescribe multi-modality diagnostic imaging procedures | — | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-02** | The system shall capture diagnostic procedure requests with priority levels and clinical justifications | FR-PHY-01 | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-03** | The system shall record anatomical regions, lateralities, and examination modalities | FR-PHY-01 | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-04** | The system shall allow physicians to schedule periodic surveillance follow-ups | FR-PHY-01 | Low | `UC-PHY-02` ([#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20)) |
| **FR-PHY-05** | The system shall generate automated alerts for pending periodic checkups | FR-PHY-04 | Low | `UC-PHY-02` ([#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20)) |
| **FR-PHY-06** | The system shall provide consult interfaces for examination schedules | — | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-07** | The system shall support modifying, rescheduling, and cancelling prescribed orders | FR-PHY-01 | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-08** | The system shall enforce reason capture and audit logging for order cancellations | FR-PHY-07 | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-09** | The system shall allow physicians to record detailed execution data of procedures | FR-PHY-01 | Medium | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-10** | The system shall record radiopharmaceutical/contrast agent administration details | FR-PHY-09 | Medium | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-11** | The system shall capture adverse reactions and procedural complications | FR-PHY-09 | Medium | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-12** | The system shall provide structured authoring tools for diagnostic reports | FR-PHY-09 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-13** | The system shall support preliminary drafting and final digital signing of reports | FR-PHY-12 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-14** | The system shall integrate medical image viewing capabilities linked to reports | FR-PHY-12 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-15** | The system shall support addenda and amendments to finalized diagnostic reports | FR-PHY-13 | Medium | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-16** | The system shall maintain complete audit history of all report revisions | FR-PHY-15 | Medium | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-17** | The system shall record and categorize clinical incidents | — | Medium | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-18** | The system shall provide operational metric dashboards on order status | — | Low | `UC-PHY-06` ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |
| **FR-PHY-19** | The system shall generate statistical reports on procedure turn-around times | FR-PHY-18 | Low | `UC-PHY-06` ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |
| **FR-PHY-20** | The system shall allow physicians to export clinical and statistical summaries | FR-PHY-18 | Low | `UC-PHY-06` ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |

---

### 2.3 Administrative Subsystem (Lead: Rafael Camilo Rubio Quintero)

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-AAD-01** | The system must manage patient registration | Patient System | High | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-02** | The system must manage patient discharge | FR-AAD-01 | Medium | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-03** | The system must modify patient data | FR-AAD-01 | Medium | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-04** | The system must manage the schedule of physicians | Physician System | High | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-05** | The system must cancel the schedule of a physician | FR-AAD-04 | Medium | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-06** | The system must handle the rescheduling of a physician's schedule | FR-AAD-04 | Medium | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-07** | The system must manage the schedule of medical staff | — | Medium | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-08** | The system must manage the worklist of medical staff | — | High | `UC-AAD-04` ([#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87)) |
| **FR-AAD-09** | The system must generate reports | — | High | `UC-AAD-06` ([#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89)) |
| **FR-AAD-10** | The system must manage the patient waitlist | FR-AAD-01 | Medium | `UC-AAD-03` ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| **FR-AAD-11** | The system must manage patient priority | FR-AAD-10 | Low | `UC-AAD-03` ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| **FR-AAD-12** | The system must manage the patient calendar and booking | FR-AAD-01 | Medium | `UC-AAD-05` ([#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88)) |

---

### 2.4 System Administrator Subsystem (Lead: Antonio Natán Fechete Carpea)

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-ADM-01** | The system must manage system parameter configurations | — | High | `CU01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-02** | The system must manage the catalogue and attributes of examination types | FR-ADM-01 | High | `CU02` ([#45](https://github.com/paticama/ISO26-ISO2-A1.01/issues/45)) |
| **FR-ADM-03** | The system must manage imaging procedure clinical protocols and guidelines | FR-ADM-01 | High | `CU03` ([#46](https://github.com/paticama/ISO26-ISO2-A1.01/issues/46)) |
| **FR-ADM-04** | The system must manage room and modality operating schedules | FR-ADM-01 | High | `CU04` ([#47](https://github.com/paticama/ISO26-ISO2-A1.01/issues/47)) |
| **FR-ADM-05** | The system must manage appointment scheduling and slot allocation policies | FR-ADM-01 | High | `CU05` ([#48](https://github.com/paticama/ISO26-ISO2-A1.01/issues/48)) |
| **FR-ADM-06** | The system must manage clinical triage and priority tiers | FR-ADM-01 | High | `CU06` ([#49](https://github.com/paticama/ISO26-ISO2-A1.01/issues/49)) |
| **FR-ADM-07** | The system must manage user roles and security permissions | — | High | `CU07` ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-08** | The system must manage role definitions and access capability profiles | FR-ADM-07 | High | `CU08` ([#51](https://github.com/paticama/ISO26-ISO2-A1.01/issues/51)) |
| **FR-ADM-09** | The system must assign and revoke roles for system users | FR-ADM-07 | High | `CU09` ([#52](https://github.com/paticama/ISO26-ISO2-A1.01/issues/52)) |
| **FR-ADM-10** | The system must enforce access control policies across system features | FR-ADM-07 | Medium | `CU10` ([#53](https://github.com/paticama/ISO26-ISO2-A1.01/issues/53)) |
| **FR-ADM-11** | The system must audit system activities and clinical data access | — | High | `CU11` ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-12** | The system must record audit logs of clinical data consultations | FR-ADM-11 | High | `CU12` ([#55](https://github.com/paticama/ISO26-ISO2-A1.01/issues/55)) |
| **FR-ADM-13** | The system must record audit logs of diagnostic report modifications and order status changes | FR-ADM-11 | High | `CU13` ([#56](https://github.com/paticama/ISO26-ISO2-A1.01/issues/56)) |
| **FR-ADM-14** | The system must display audit trail records and query filters for security inspections | FR-ADM-11 | High | `CU14` ([#57](https://github.com/paticama/ISO26-ISO2-A1.01/issues/57)) |
| **FR-ADM-15** | The system must export audit reports for compliance and data protection inspections | FR-ADM-14 | Medium | `CU15` ([#58](https://github.com/paticama/ISO26-ISO2-A1.01/issues/58)) |
| **FR-ADM-16** | The system must manage integrations with external hospital systems | — | High | `CU16` ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-17** | The system must configure and authenticate via corporate Single Sign-On (SSO) | FR-ADM-16 | High | `CU17` ([#60](https://github.com/paticama/ISO26-ISO2-A1.01/issues/60)) |
| **FR-ADM-18** | The system must configure data exchange with Electronic Health Record (EHR / HCE) | FR-ADM-16 | High | `CU18` ([#61](https://github.com/paticama/ISO26-ISO2-A1.01/issues/61)) |
| **FR-ADM-19** | The system must configure data synchronization with patient admission and administration systems | FR-ADM-16 | High | `CU19` ([#62](https://github.com/paticama/ISO26-ISO2-A1.01/issues/62)) |
| **FR-ADM-20** | The system must configure interoperability interfaces with departmental RIS/PACS platforms | FR-ADM-16 | High | `CU20` ([#63](https://github.com/paticama/ISO26-ISO2-A1.01/issues/63)) |
| **FR-ADM-21** | The system must monitor status and communication health of external integration endpoints | FR-ADM-16 | Medium | `CU21` ([#64](https://github.com/paticama/ISO26-ISO2-A1.01/issues/64)) |
| **FR-ADM-22** | The system must generate global statistics and usage reports | — | High | `CU22` ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |
| **FR-ADM-23** | The system must generate operational statistics on resource utilization and waiting times | FR-ADM-22 | High | `CU23` ([#66](https://github.com/paticama/ISO26-ISO2-A1.01/issues/66)) |
| **FR-ADM-24** | The system must generate global reports on examination throughput and order fulfillment | FR-ADM-22 | High | `CU24` ([#67](https://github.com/paticama/ISO26-ISO2-A1.01/issues/67)) |
| **FR-ADM-25** | The system must generate system usage and user activity analytics | FR-ADM-22 | High | `CU25` ([#68](https://github.com/paticama/ISO26-ISO2-A1.01/issues/68)) |
| **FR-ADM-26** | The system must export aggregated statistical reports in standard document formats | FR-ADM-22 | Medium | `CU26` ([#69](https://github.com/paticama/ISO26-ISO2-A1.01/issues/69)) |

---

## 3. Team Use Cases Master Index

> [!IMPORTANT]
> ### Methodological Evolution: Transition from Granular Requisites to Macro Business Use Cases
> During the initial Inception phase, an exploratory approach was drafted where individual Use Cases were conceived for nearly each granular Functional Requirement. 
> 
> Following peer reviews, instructor feedback, and the formal tenets of the **Unified Software Development Process (UP)** and Ivar Jacobson's use-case driven design, the team recognized that a Use Case must represent an **end-to-end, cohesive business transaction** that delivers measurable value to a primary actor—rather than isolated UI buttons or single field updates.
> 
> Consequently, the Use Case catalogue has been refactored into **canonical Macro Use Cases** (e.g., 6 for Physicians, 6 for Admissions). Each macro use case cohesively realizes multiple interrelated functional requirements (e.g., `UC-PHY-01` encapsulates patient identification, catalogue consultation, safety constraint verification, priority assignment, and order persistence). This consolidation establishes an optimal, realistic $1\text{ Use Case} : 1\text{ Developer} : 1\text{ Sprint}$ cadence.

---

### 3.1 Physicians (Victoria Rodríguez Álamo)
| CU Code | GitHub Issue | Title | Module | Phase | Priority | Specification File |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: |
| `UC-PHY-01` | [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19) | Order and Prescribe Diagnostic Procedure | `sescam-order-entry` (v0.1.0) | Elaboration | **High** | [`UC-PHY-01.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-01.md) |
| `UC-PHY-02` | [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20) | Order Periodic Follow-up Surveillance Procedure | `sescam-order-entry` (v0.2.0) | Late Construction | **Low** | [`UC-PHY-02.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-02.md) |
| `UC-PHY-03` | [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21) | Manage Orders and Consult Clinical Execution Schedules | `sescam-order-entry` (v0.3.0) | Construction | **Medium** | [`UC-PHY-03.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-03.md) |
| `UC-PHY-04` | [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22) | Author, Edit, and Review Diagnostic Reports and Medical Images | `sescam-execution-reporting` (v0.1.0) | Elaboration | **High** | [`UC-PHY-04.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-04.md) |
| `UC-PHY-05` | [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23) | Log Procedure Execution Details and Clinical/Operational Incidents | `sescam-execution-reporting` (v0.2.0) | Construction | **Medium** | [`UC-PHY-05.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-05.md) |
| `UC-PHY-06` | [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24) | Consult Operational Metrics on Orders | `sescam-analytics` (v0.1.0) | Late Construction | **Low** | [`UC-PHY-06.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-06.md) |

### 3.2 Administrative Staff / Admissions (Rafael Camilo Rubio Quintero)
| CU Code | GitHub Issue | Title | Module | Phase | Priority | Specification File |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: |
| `UC-AAD-01` | [#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84) | Manage Patient | `Admissions` (v0.1.0) | Elaboration | High | [`UC-AAD-01-manage-patient.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-01-manage-patient.md) |
| `UC-AAD-02` | [#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85) | Manage Schedules | `Admissions` (v0.2.0) | Elaboration | High | [`UC-AAD-02-manage-schedules.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-02-manage-schedules.md) |
| `UC-AAD-03` | [#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86) | Manage Waitlist and Priority | `Admissions` (v0.3.0) | Elaboration | Medium | [`UC-AAD-03-manage-waitlist-and-priority.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-03-manage-waitlist-and-priority.md) |
| `UC-AAD-04` | [#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87) | Manage Daily Worklist | `Admissions` (v0.4.0) | Elaboration | High | [`UC-AAD-04-manage-daily-worklist.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-04-manage-daily-worklist.md) |
| `UC-AAD-05` | [#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88) | Book Requested Examination | `Admissions` (v0.5.0) | Elaboration | Medium | [`UC-AAD-05-book-requested-examination.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-05-book-requested-examination.md) |
| `UC-AAD-06` | [#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89) | Generate Operational Reports | `Admissions` (v0.6.0) | Elaboration | High | [`UC-AAD-06-generate-operational-reports.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-06-generate-operational-reports.md) |

### 3.3 System Administrators (Antonio Natán Fechete Carpea)
| CU Code | GitHub Issue | Title | Module | Phase | Priority |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `CU01` | [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44) | Configure System Parameters | `Administrators` (v1.0.0) | Inception | High |
| `CU02` | [#45](https://github.com/paticama/ISO26-ISO2-A1.01/issues/45) | Manage Examination Catalogue | `Administrators` (v1.1.0) | Inception | High |
| `CU03` | [#46](https://github.com/paticama/ISO26-ISO2-A1.01/issues/46) | Manage Clinical Protocols | `Administrators` (v1.2.0) | Inception | High |
| `CU04` | [#47](https://github.com/paticama/ISO26-ISO2-A1.01/issues/47) | Configure Operating Schedules | `Administrators` (v1.3.0) | Inception | High |
| `CU05` | [#48](https://github.com/paticama/ISO26-ISO2-A1.01/issues/48) | Configure Scheduling Policies | `Administrators` (v1.4.0) | Inception | High |
| `CU06` | [#49](https://github.com/paticama/ISO26-ISO2-A1.01/issues/49) | Configure Triage Tiers | `Administrators` (v1.5.0) | Inception | High |
| `CU07` | [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50) | Manage Security Permissions | `Administrators` (v1.0.0) | Inception | High |
| `CU08` | [#51](https://github.com/paticama/ISO26-ISO2-A1.01/issues/51) | Define Role Profiles | `Administrators` (v1.1.0) | Inception | High |
| `CU09` | [#52](https://github.com/paticama/ISO26-ISO2-A1.01/issues/52) | Assign User Roles | `Administrators` (v1.2.0) | Inception | High |
| `CU10` | [#53](https://github.com/paticama/ISO26-ISO2-A1.01/issues/53) | Enforce Access Policies | `Administrators` (v1.3.0) | Inception | Medium |
| `CU11` | [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54) | Audit System Activities | `Administrators` (v1.0.0) | Inception | High |
| `CU12` | [#55](https://github.com/paticama/ISO26-ISO2-A1.01/issues/55) | Log Data Consultations | `Administrators` (v1.1.0) | Inception | High |
| `CU13` | [#56](https://github.com/paticama/ISO26-ISO2-A1.01/issues/56) | Log Status Modifications | `Administrators` (v1.2.0) | Inception | High |
| `CU14` | [#57](https://github.com/paticama/ISO26-ISO2-A1.01/issues/57) | View Audit Trail | `Administrators` (v1.3.0) | Inception | High |
| `CU15` | [#58](https://github.com/paticama/ISO26-ISO2-A1.01/issues/58) | Export Compliance Reports | `Administrators` (v1.4.0) | Inception | Medium |
| `CU16` | [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59) | Manage External Integrations | `Administrators` (v1.0.0) | Inception | High |
| `CU17` | [#60](https://github.com/paticama/ISO26-ISO2-A1.01/issues/60) | Authenticate via SSO | `Administrators` (v1.1.0) | Inception | High |
| `CU18` | [#61](https://github.com/paticama/ISO26-ISO2-A1.01/issues/61) | Configure EHR Integration | `Administrators` (v1.2.0) | Inception | High |
| `CU19` | [#62](https://github.com/paticama/ISO26-ISO2-A1.01/issues/62) | Synchronize Patient Admission | `Administrators` (v1.3.0) | Inception | High |
| `CU20` | [#63](https://github.com/paticama/ISO26-ISO2-A1.01/issues/63) | Configure RIS/PACS Interoperability | `Administrators` (v1.4.0) | Inception | High |
| `CU21` | [#64](https://github.com/paticama/ISO26-ISO2-A1.01/issues/64) | Monitor Integration Health | `Administrators` (v1.5.0) | Inception | Medium |
| `CU22` | [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65) | Generate System Reports | `Administrators` (v1.0.0) | Inception | High |
| `CU23` | [#66](https://github.com/paticama/ISO26-ISO2-A1.01/issues/66) | Generate Operational Statistics | `Administrators` (v1.1.0) | Inception | High |
| `CU24` | [#67](https://github.com/paticama/ISO26-ISO2-A1.01/issues/67) | Generate Throughput Reports | `Administrators` (v1.2.0) | Inception | High |
| `CU25` | [#68](https://github.com/paticama/ISO26-ISO2-A1.01/issues/68) | View Usage Analytics | `Administrators` (v1.3.0) | Inception | High |
| `CU26` | [#69](https://github.com/paticama/ISO26-ISO2-A1.01/issues/69) | Export Aggregated Reports | `Administrators` (v1.4.0) | Inception | Medium |

### 3.4 Patients (Alba De La Mata Domínguez)
| CU Code | GitHub Issue | Title | Module | Phase | Priority |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `UC-PAT-01` | [#71](https://github.com/paticama/ISO26-ISO2-A1.01/issues/71) | View Scheduled Appointments | `Patient` (v0.1.0) | Inception | High |
| `UC-PAT-02` | [#72](https://github.com/paticama/ISO26-ISO2-A1.01/issues/72) | Confirm Appointment | `Patient` (v0.1.0) | Inception | Medium |
| `UC-PAT-03` | [#73](https://github.com/paticama/ISO26-ISO2-A1.01/issues/73) | Request Appointment Rescheduling | `Patient` (v0.2.0) | Inception | Low |
| `UC-PAT-04` | [#74](https://github.com/paticama/ISO26-ISO2-A1.01/issues/74) | Cancel Appointment | `Patient` (v0.2.0) | Inception | Medium |
| `UC-PAT-05` | [#75](https://github.com/paticama/ISO26-ISO2-A1.01/issues/75) | Receive Notifications and Reminders | `Patient` (v0.2.0) | Inception | Medium |
| `CU-PAT-06` | [#76](https://github.com/paticama/ISO26-ISO2-A1.01/issues/76) | View Pre-procedure Instructions | `Patient` (v0.2.0) | Inception | Low |
| `CU07` | [#77](https://github.com/paticama/ISO26-ISO2-A1.01/issues/77) | Check Diagnostic Report Availability | `Patient` (v0.0.1) | Inception | Low |
| `CU08` | [#78](https://github.com/paticama/ISO26-ISO2-A1.01/issues/78) | View Historical Diagnostic Records | `Patient` (v0.0.1) | Inception | High |
| `CU09` | [#79](https://github.com/paticama/ISO26-ISO2-A1.01/issues/79) | Submit Incident Report | `Patient` (v0.0.1) | Inception | High |
| `CU10` | [#80](https://github.com/paticama/ISO26-ISO2-A1.01/issues/80) | Complete Patient Satisfaction Survey | `Patient` (v0.0.1) | Inception | High |
| `CU11` | [#81](https://github.com/paticama/ISO26-ISO2-A1.01/issues/81) | View Clinical Guidelines | `Patient` (v0.0.1) | Inception | Medium |
| `CU12` | [#82](https://github.com/paticama/ISO26-ISO2-A1.01/issues/82) | View Follow-up and Checkup Schedule | `Patient` (v0.0.1) | Inception | High |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>