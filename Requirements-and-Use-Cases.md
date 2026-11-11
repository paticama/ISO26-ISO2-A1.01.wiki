# System Requirements & Use Cases

This document constitutes the official engineering baseline for system functional requirements and formal use cases for the **Comprehensive Management System for Radiodiagnostics and Medical Imaging (SESCAM)**, developed by team **ISO26-ISO2-A1.01**.

---

## 1. Prioritization Methodology

In accordance with **ISO/IEC/IEEE 29148:2018** (*Systems and software engineering — Life cycle processes — Requirements engineering*) and the **Unified Software Development Process (UP)**, requirements and use cases are systematically prioritized to govern their implementation across iterative development sprints (1-week Scrum cadence).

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

## 2. Architectural Evolution: Transition from Granular Requirements to Macro Use Cases

> [!NOTE]
> Following our initial elicitation sprint, the team observed that treating each individual Functional Requirement as an isolated Use Case resulted in severe workflow fragmentation (with some roles expanding to 26 granular items while others had 4). 
> 
> As ratified in the Extraordinary Meeting of 09.11.2026, **one requirement does not equal one use case**. In UML 2.5 and agile software engineering, a **Use Case** represents a complete, end-to-end user interaction sequence achieving an observable business or clinical goal, naturally realizing multiple **Functional Requirements** (the atomic capabilities the system must provide). Therefore, all subsystems have been restructured into **5 to 7 cohesive Macro Use Cases** versioned under semantic pre-releases (`0.x.0`).

---

## 3. Functional Requirements

### 3.1 Patient

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PAT-01** | The system must display the list of scheduled appointments associated with the patient | — | High | [`UC-PAT-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-01-manage-my-appointments.md) ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-02** | The system must display detailed information about a selected scheduled appointment | FR-PAT-01 | High | [`UC-PAT-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-01-manage-my-appointments.md) ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-03** | The system must allow the patient to confirm a scheduled appointment | FR-PAT-01 | Medium | [`UC-PAT-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-01-manage-my-appointments.md) ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-04** | The system must allow the patient to request the rescheduling of a scheduled appointment | FR-PAT-01 | Low | [`UC-PAT-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-01-manage-my-appointments.md) ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-05** | The system must allow the patient to cancel a scheduled appointment | FR-PAT-01 | Medium | [`UC-PAT-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-01-manage-my-appointments.md) ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-06** | The system must send automated notifications and reminders to patients regarding relevant events and updates | — | Medium | [`UC-PAT-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-03-notify-patient.md) ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-07** | The system must notify patients about their scheduled appointments and send appointment reminders | FR-PAT-06 | Medium | [`UC-PAT-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-03-notify-patient.md) ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-08** | The system must send notifications and reminders regarding pre-procedure preparation instructions | FR-PAT-06 | Medium | [`UC-PAT-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-03-notify-patient.md) ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-09** | The system must notify patients when their diagnostic reports become available | FR-PAT-06 | Medium | [`UC-PAT-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-03-notify-patient.md) ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-10** | The system must allow patients to view pre-procedure preparation instructions associated with their scheduled diagnostic procedures | — | Medium | [`UC-PAT-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-01-manage-my-appointments.md) ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-11** | The system must allow patients to check the availability status of their diagnostic reports | — | High | [`UC-PAT-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-02-consult-diagnostic-history-and-reports.md) ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-12** | The system must display the list of historical records of completed diagnostic procedures associated with the patient | — | High | [`UC-PAT-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-02-consult-diagnostic-history-and-reports.md) ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-13** | The system must display detailed information about a selected historical diagnostic procedure | FR-PAT-12 | High | [`UC-PAT-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-02-consult-diagnostic-history-and-reports.md) ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-14** | The system must allow patients to submit incident reports | — | Medium | [`UC-PAT-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-05-submit-incident-report.md) ([#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103)) |
| **FR-PAT-15** | The system must allow patients to complete and submit satisfaction surveys | — | Low | [`UC-PAT-06`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-06-complete-satisfaction-survey.md) ([#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104)) |
| **FR-PAT-16** | The system must display the scheduled follow-up examinations and periodic checkups associated with the patient | FR-PAT-01 | Medium | [`UC-PAT-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-04-consult-follow-ups-and-clinical-guidelines.md) ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |
| **FR-PAT-17** | The system must display detailed information about a selected scheduled follow-up examination or periodic checkup | FR-PAT-16 | Medium | [`UC-PAT-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-04-consult-follow-ups-and-clinical-guidelines.md) ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |
| **FR-PAT-18** | The system must display clinical guidelines associated with a scheduled follow-up examination or periodic checkup | FR-PAT-17 | Low | [`UC-PAT-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-04-consult-follow-ups-and-clinical-guidelines.md) ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |
| **FR-PAT-19** | The system must display detailed information about a selected clinical guideline | FR-PAT-18 | Low | [`UC-PAT-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PAT-04-consult-follow-ups-and-clinical-guidelines.md) ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |

---

### 3.2 Physician

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PHY-01** | The system shall enable physicians to prescribe multi-modality diagnostic imaging procedures | — | High | [`UC-PHY-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-01.md) ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-02** | The system shall capture diagnostic procedure requests with priority levels and clinical justifications | FR-PHY-01 | High | [`UC-PHY-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-01.md) ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-03** | The system shall record anatomical regions, lateralities, and examination modalities | FR-PHY-01 | High | [`UC-PHY-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-01.md) ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-04** | The system shall allow physicians to schedule periodic surveillance follow-ups | FR-PHY-01 | Low | [`UC-PHY-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-02.md) ([#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20)) |
| FR-PHY-05 | The system shall automatically generate the future scheduling requests of a periodic follow-up | FR-PHY-04 | Low | [`UC-PHY-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-02.md) ([#20](<copilot-ref kind="issue" target-id="https://github.com/paticama/ISO26-ISO2-A1.01/issues/20" label="Issue #20" />)) |
| **FR-PHY-06** | The system shall provide consult interfaces for examination schedules | — | Medium | [`UC-PHY-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-03.md) ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| FR-PHY-07 | The system shall allow physicians to modify the clinical details and priority of, or cancel, a prescribed order | FR-PHY-01 | Medium | [`UC-PHY-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-03.md) ([#21](<copilot-ref kind="issue" target-id="https://github.com/paticama/ISO26-ISO2-A1.01/issues/21" label="Issue #21" />)) |
| **FR-PHY-08** | The system shall enforce reason capture and audit logging for order cancellations | FR-PHY-07 | Medium | [`UC-PHY-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-03.md) ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-09** | The system shall allow physicians to record detailed execution data of procedures | FR-PHY-01 | High | [`UC-PHY-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-05.md) ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| FR-PHY-10 | The system shall record the contrast medium details administered during a procedure | FR-PHY-09 | Medium | [`UC-PHY-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-05.md) ([#23](<copilot-ref kind="issue" target-id="https://github.com/paticama/ISO26-ISO2-A1.01/issues/23" label="Issue #23" />)) |
| **FR-PHY-11** | The system shall capture adverse reactions and procedural complications | FR-PHY-09 | Medium | [`UC-PHY-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-05.md) ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-12** | The system shall provide structured authoring tools for diagnostic reports | FR-PHY-09 | High | [`UC-PHY-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-04.md) ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-13** | The system shall support preliminary drafting and final digital signing of reports | FR-PHY-12 | High | [`UC-PHY-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-04.md) ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-14** | The system shall integrate medical image viewing capabilities linked to reports | FR-PHY-12 | High | [`UC-PHY-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-04.md) ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-15** | The system shall support addenda and amendments to finalized diagnostic reports | FR-PHY-13 | High | [`UC-PHY-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-04.md) ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-16** | The system shall maintain complete audit history of all report revisions | FR-PHY-15 | High | [`UC-PHY-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-04.md) ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-17** | The system shall record and categorize clinical incidents | — | Medium | [`UC-PHY-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-05.md) ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-18** | The system shall provide operational metric dashboards on order status | — | Low | [`UC-PHY-06`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-06.md) ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |
| **FR-PHY-19** | The system shall generate statistical reports on procedure turn-around times | FR-PHY-18 | Low | [`UC-PHY-06`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-06.md) ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |
| **FR-PHY-20** | The system shall allow physicians to export clinical and statistical summaries | FR-PHY-18 | Low | [`UC-PHY-06`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-PHY-06.md) ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |

---

### 3.3 Administrative

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-AAD-01** | The system must manage patient registration | — | High | [`UC-AAD-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-01-manage-patient.md) ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-02** | The system must manage patient discharge | FR-AAD-01 | Medium | [`UC-AAD-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-01-manage-patient.md) ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-03** | The system must modify patient data | FR-AAD-01 | Medium | [`UC-AAD-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-01-manage-patient.md) ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-04** | The system must manage the schedule of physicians | — | High | [`UC-AAD-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-02-manage-schedules.md) ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-05** | The system must cancel the schedule of a physician | FR-AAD-04 | Medium | [`UC-AAD-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-02-manage-schedules.md) ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-06** | The system must handle the rescheduling of a physician's schedule | FR-AAD-04 | Medium | [`UC-AAD-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-02-manage-schedules.md) ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-07** | The system must manage the schedule of medical staff | — | Medium | [`UC-AAD-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-02-manage-schedules.md) ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-08** | The system must manage the worklist of medical staff | FR-AAD-07, FR-AAD-12 | High | [`UC-AAD-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-04-manage-daily-worklist.md) ([#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87)) |
| **FR-AAD-09** | The system must generate reports evaluating schedule occupancy rates, patient waiting times, and appointment cancellations. | FR-AAD-04, FR-AAD-08, FR-AAD-10, FR-AAD-12 | High | [`UC-AAD-06`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-06-generate-operational-reports.md) ([#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89)) |
| **FR-AAD-10** | The system must manage the patient waitlist | FR-AAD-01 | Medium | [`UC-AAD-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-03-manage-waitlist-and-priority.md) ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| **FR-AAD-11** | The system must manage patient priority | FR-AAD-10 | Low | [`UC-AAD-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-03-manage-waitlist-and-priority.md) ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| FR-AAD-12 | The system must allow admissions staff to book physician-ordered examinations into available slots, and to reschedule or cancel appointments, including those requested by patients. | FR-AAD-01, FR-AAD-04 | High | [`UC-AAD-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-AAD-05-book-requested-examination.md) ([#88](<copilot-ref kind="issue" target-id="https://github.com/paticama/ISO26-ISO2-A1.01/issues/88" label="Issue #88" />)) |

---

### 3.4 System Administrator

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-ADM-01** | The system must manage system parameter configurations | — | High | [`UC-ADM-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-01-manage-system-configurations-and-parameters.md) ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-02** | The system must manage the catalogue and attributes of examination types | FR-ADM-01 | High | [`UC-ADM-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-01-manage-system-configurations-and-parameters.md) ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-03** | The system must manage imaging procedure clinical protocols and guidelines | FR-ADM-01 | High | [`UC-ADM-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-01-manage-system-configurations-and-parameters.md) ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-04** | The system must manage room and modality operating schedules | FR-ADM-01 | High | [`UC-ADM-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-01-manage-system-configurations-and-parameters.md) ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-05** | The system must manage appointment scheduling and slot allocation policies | FR-ADM-01 | High | [`UC-ADM-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-01-manage-system-configurations-and-parameters.md) ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-06** | The system must manage clinical triage and priority tiers | FR-ADM-01 | High | [`UC-ADM-01`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-01-manage-system-configurations-and-parameters.md) ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-07** | The system must manage user roles and security permissions | — | High | [`UC-ADM-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-02-manage-user-roles-and-access-control.md) ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-08** | The system must manage role definitions and access capability profiles | FR-ADM-07 | High | [`UC-ADM-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-02-manage-user-roles-and-access-control.md) ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-09** | The system must assign and revoke roles for system users | FR-ADM-07 | High | [`UC-ADM-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-02-manage-user-roles-and-access-control.md) ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-10** | The system must enforce access control policies across system features | FR-ADM-07 | Medium | [`UC-ADM-02`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-02-manage-user-roles-and-access-control.md) ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-11** | The system must audit system activities and clinical data access | — | High | [`UC-ADM-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-03-audit-and-compliance-management.md) ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-12** | The system must record audit logs of clinical data consultations | FR-ADM-11 | High | [`UC-ADM-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-03-audit-and-compliance-management.md) ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-13** | The system must record audit logs of diagnostic report modifications and order status changes | FR-ADM-11 | High | [`UC-ADM-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-03-audit-and-compliance-management.md) ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-14** | The system must display audit trail records and query filters for security inspections | FR-ADM-11 | High | [`UC-ADM-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-03-audit-and-compliance-management.md) ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-15** | The system must export audit reports for compliance and data protection inspections | FR-ADM-14 | Medium | [`UC-ADM-03`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-03-audit-and-compliance-management.md) ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-16** | The system must manage integrations with external hospital systems | — | High | [`UC-ADM-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-04-manage-external-integrations-and-interoperability.md) ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-17** | The system must configure and authenticate via corporate Single Sign-On (SSO) | FR-ADM-16 | High | [`UC-ADM-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-04-manage-external-integrations-and-interoperability.md) ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-18** | The system must configure data exchange with Electronic Health Record (EHR / HCE) | FR-ADM-16 | High | [`UC-ADM-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-04-manage-external-integrations-and-interoperability.md) ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-19** | The system must configure data synchronization with patient admission and administration systems | FR-ADM-16 | High | [`UC-ADM-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-04-manage-external-integrations-and-interoperability.md) ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-20** | The system must configure interoperability interfaces with departmental RIS/PACS platforms | FR-ADM-16 | High | [`UC-ADM-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-04-manage-external-integrations-and-interoperability.md) ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-21** | The system must monitor status and communication health of external integration endpoints | FR-ADM-16 | Medium | [`UC-ADM-04`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-04-manage-external-integrations-and-interoperability.md) ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-22** | The system must generate global statistics and usage reports | — | High | [`UC-ADM-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-05-generate-statistics-and-usage-analytics.md) ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |
| **FR-ADM-23** | The system must generate operational statistics on resource utilization and waiting times | FR-ADM-22 | High | [`UC-ADM-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-05-generate-statistics-and-usage-analytics.md) ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |
| **FR-ADM-24** | The system must generate global reports on examination throughput and order fulfillment | FR-ADM-22 | High | [`UC-ADM-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-05-generate-statistics-and-usage-analytics.md) ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |
| **FR-ADM-25** | The system must generate system usage and user activity analytics | FR-ADM-22 | High | [`UC-ADM-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-05-generate-statistics-and-usage-analytics.md) ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |
| **FR-ADM-26** | The system must export aggregated statistical reports in standard document formats | FR-ADM-22 | Medium | [`UC-ADM-05`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/docs/use-cases/UC-ADM-05-generate-statistics-and-usage-analytics.md) ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |

---

## 4. Non-Functional Requirements

---

### 4.1 Product Quality Requirements

| ID | ISO Characteristic | Requirement | Priority |
| :---: | :--- | :--- | :---: |
| **NFR-01** | Compatibility (Interoperability) | The system shall support smooth and progressive integration with the corporate Single Sign-On (SSO), the Electronic Health Record (EHR/HCE), the patient administration and admission systems, and the departmental RIS/PACS platform. | **High** |
| **NFR-02** | Compatibility (Interoperability) | Integrations with external healthcare systems shall use standard healthcare interoperability protocols: DICOM, HL7 and FHIR. | **High** |
| **NFR-03** | Security (Authenticity) | User authentication shall be integrated with the corporate Single Sign-On (SSO). | **High** |
| **NFR-04** | Security (Confidentiality, Integrity) | Access to system functions and data shall be controlled through roles and permissions. | **High** |
| **NFR-05** | Safety | Each examination type shall define its safety constraints, contrast medium requirements and informed consent protocols, and the system shall take them into account. | **High** |
| **NFR-06** | Flexibility (Adaptability) | The system shall follow a client-server architecture capable of supporting heterogeneous client applications. | **High** |
| **NFR-07** | Flexibility (Adaptability, Installability) | The system shall support desktop clients on Windows, Linux and macOS, and mobile clients on Android, iOS and iPadOS. | **Medium** |
| **NFR-08** | Flexibility / Interaction Capability | The system shall guarantee web-based access, including DICOM-compliant medical image viewers. | **High** |
| **NFR-09** | Maintainability (Modularity) | The system shall be partitioned into cohesive, loosely coupled components guided by SOLID principles, collaborating only through explicit interfaces within a multi-tier architecture. | **High** |
| **NFR-10** | Maintainability (Modularity) | Each component shall be an individual Maven submodule within a root multi-module project. | **High** |
| **NFR-11** | Security (Accountability, Integrity) | Every access to clinical data and every change to diagnostic reports and order status shall be recorded in an audit log (user, action, timestamp and patient affected). Audit records shall not be modifiable or deletable through the system and shall be retained for the period agreed with SESCAM (to be agreed). | **High** |
| **NFR-12** | Security (Confidentiality) | Notifications sent through external channels (e-mail, SMS, mobile push) shall not contain diagnostic findings or any other clinical content; they shall only announce appointments, preparation instructions or report availability and direct the patient to the authenticated patient portal. | **Medium** |
| **NFR-13** | Maintainability (Testability) | Each component shall reach at least 80% line coverage with automated unit tests (target to be agreed), verified before every pull request is merged. | **Medium** |
---

### 4.2 Development Constraints

The following requirements are imposed by the course specification on **how the system is built**, not on the quality of the product itself. They are listed here for traceability. 

| ID | ISO Characteristic | Requirement | Priority |
| :---: | :--- | :--- | :---: |
| **NFR-14** | Maintainability (Development constraint) | Core development shall be conducted in Java, using Eclipse and Visual Paradigm as the primary development environments. | **High** |
| **NFR-15** | Maintainability (Development constraint) | Component versions shall follow Semantic Versioning 2.0.0 and be mirrored across Git Flow release and feature branches. | **High** |
| **NFR-16** | Maintainability (Development constraint) | The repository shall follow Git Flow: direct commits to the main branch are prohibited and all mainline integrations shall go through peer-reviewed Pull Requests. | **High** |
| **NFR-17** | Maintainability (Development constraint) | Human engineers shall direct decisions and audit all AI-generated deliverables; ultimate accountability for the system rests with the human team members. | **High** |

---

## 5. Use cases

The complete consolidated inventory of Macro Use Cases registered across the team in GitHub Issues is structured as follows:

### 5.1 Patients

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| `UC-PAT-01` | [#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102) | Manage My Appointments | `sescam-patient-portal` | `v0.1.0` | **High** | Elaboration |
| `UC-PAT-02` | [#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106) | Consult My Diagnostic History and Reports | `sescam-patient-portal` | `v0.2.0` | **Medium** | Construction |
| `UC-PAT-03` | [#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105) | Notify Patient | `sescam-patient-portal` | `v0.3.0` | **Medium** | Construction |
| `UC-PAT-04` | [#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101) | Consult My Follow-ups and Clinical Guidelines | `sescam-patient-portal` | `v0.4.0` | **Medium** | Construction |
| `UC-PAT-05` | [#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103) | Submit Incident Report | `sescam-patient-portal` | `v0.5.0` | **Medium** | Construction |
| `UC-PAT-06` | [#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104) | Complete Satisfaction Survey | `sescam-patient-portal` | `v0.6.0` | **Low** | Late Construction |

---

### 5.2 Physicians

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| `UC-PHY-01` | [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19) | Order and Prescribe Diagnostic Procedure | `sescam-order-entry` | `v0.1.0` | **High** | Elaboration |
| `UC-PHY-02` | [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20) | Order Periodic Follow-up Surveillance Procedure | `sescam-order-entry` | `v0.2.0` | **Low** | Late Construction |
| `UC-PHY-03` | [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21) | Manage Orders and Consult Clinical Execution Schedules | `sescam-order-entry` | `v0.3.0` | **Medium** | Construction |
| `UC-PHY-04` | [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22) | Author, Edit, and Review Diagnostic Reports and Medical Images | `sescam-execution-reporting` | `v0.1.0` | **High** | Elaboration |
| `UC-PHY-05` | [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23) | Log Procedure Execution Details and Clinical/Operational Incidents | `sescam-execution-reporting` | `v0.2.0` | **Medium** | Construction |
| `UC-PHY-06` | [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24) | Consult Operational Metrics on Orders | `sescam-analytics` | `v0.1.0` | **Low** | Late Construction |

---

### 5.3 Administrative / Admissions

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| `UC-AAD-01` | [#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84) | Manage Patient | `sescam-administrative` | `v0.1.0` | **High** | Elaboration |
| `UC-AAD-02` | [#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85) | Manage Schedules | `sescam-administrative` | `v0.2.0` | **High** | Elaboration |
| `UC-AAD-03` | [#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86) | Manage Waitlist and Priority | `sescam-administrative` | `v0.3.0` | **Medium** | Construction |
| `UC-AAD-04` | [#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87) | Manage Daily Worklist | `sescam-administrative` | `v0.4.0` | **Medium** | Construction |
| `UC-AAD-05` | [#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88) | Book Requested Examination | `sescam-administrative` | `v0.5.0` | **High** | Elaboration |
| `UC-AAD-06` | [#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89) | Generate Operational Reports | `sescam-administrative` | `v0.6.0` | **Low** | Late Construction |

---

### 5.4 System Administrators

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| `UC-ADM-01` | [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44) | Manage System Configurations & Parameters | `sescam-system-admin` | `v0.1.0` | **High** | Elaboration |
| `UC-ADM-02` | [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50) | Manage User Roles & Access Control | `sescam-system-admin` | `v0.2.0` | **High** | Elaboration |
| `UC-ADM-03` | [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54) | Audit & Compliance Management | `sescam-system-admin` | `v0.3.0` | **Low** | Late Construction |
| `UC-ADM-04` | [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59) | Manage External Integrations & Interoperability | `sescam-system-admin` | `v0.4.0` | **High** | Elaboration |
| `UC-ADM-05` | [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65) | Generate Statistics & Usage Analytics | `sescam-system-admin` | `v0.5.0` | **Low** | Late Construction |

---

## 6. Cross-Subsystem Dependency Graph & Precedence Hierarchy

In strict compliance with **Criterion 3 (Dependency & Precedence Hierarchy)** of our ISO/IEC/IEEE 29148 prioritization methodology, the following global dependency graph maps the inter-subsystem execution precedence across all four user roles:
- **System Administrator (ADM):** Parameter baseline, RBAC, integrations, and audit.
- **Administrative / Admissions (AAD):** Patient master index, physician schedules, and worklists.
- **Physician (PHY):** Multi-modality prescription, execution logging, and diagnostic reporting.
- **Patient (PAT):** Appointment portal, clinical guidance, notifications, and satisfaction surveys.

<p align="center">
  <img src="https://github.com/user-attachments/assets/512eef24-ad1f-4074-85ad-6f551162411f" alt="Global Use Case Dependency Graph" width="920" />
</p>
<p align="center">
  <sub><b>Figure 5.1:</b> Global Use Case Dependency and Execution Precedence Graph (Levels 0 through 11). Solid lines denote explicit document dependencies; dashed lines denote architectural service inferences; red connectors identify resolved circular dependencies.</sub>
</p>

### Architectural Insights of the Dependency Graph:
1. **Foundation Level (Levels 0–2):** `ADM-02` (Roles & Access Control) and `ADM-01` (System Configurations) act as the foundational dependency root for the entire system; no clinical or administrative workflow can execute without security scopes and catalog parameters.
2. **Clinical Order Precedence (Levels 3–6):** A patient cannot have an imaging appointment booked (`AAD-05`) or a waitlist ticket created (`AAD-03`) without an active, certified diagnostic order prescribed by a physician (`PHY-01`).
3. **Execution & Reporting Pipeline (Levels 7–10):** Diagnostic reporting (`PHY-04`) and incident logging (`PHY-05`) strictly require confirmed execution data from the daily worklist (`AAD-04`). In turn, patient report availability notifications (`PAT-03`) and historical record consultations (`PAT-02`) depend on finalized report signatures.
4. **Resolution of Circular Dependencies:** Red connectors (e.g., between schedule availability `AAD-02`, booking `AAD-05`, and order management `PHY-03`) are decoupled via asynchronous status flags and event-driven notifications to prevent deadlock in transaction boundaries.

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>