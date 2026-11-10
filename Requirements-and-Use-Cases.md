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
| **FR-PAT-01** | The system must display the list of scheduled appointments associated with the patient | — | High | `UC-PAT-01` (#71) |
| **FR-PAT-02** | The system must display detailed information about a selected scheduled appointment | FR-PAT-01 | High | `UC-PAT-01` (#71) |
| **FR-PAT-03** | The system must allow the patient to confirm a scheduled appointment | FR-PAT-01 | Medium | `UC-PAT-02` (#72) |
| **FR-PAT-04** | The system must allow the patient to request the rescheduling of a scheduled appointment | FR-PAT-01 | Low | `UC-PAT-03` (#73) |
| **FR-PAT-05** | The system must allow the patient to cancel a scheduled appointment | FR-PAT-01 | Medium | `UC-PAT-04` (#74) |
| **FR-PAT-06** | The system must send automated notifications and reminders to patients regarding relevant events and updates | — | Medium | `UC-PAT-05` (#75) |
| **FR-PAT-07** | The system must notify patients about their scheduled appointments and send appointment reminders | FR-PAT-06 | Medium | `UC-PAT-05` (#75) |
| **FR-PAT-08** | The system must send notifications and reminders regarding pre-procedure preparation instructions | FR-PAT-06 | Medium | `UC-PAT-05` (#75) |
| **FR-PAT-09** | The system must notify patients when their diagnostic reports become available | FR-PAT-06 | Medium | `UC-PAT-05` (#75) |
| **FR-PAT-10** | The system must allow patients to view pre-procedure preparation instructions associated with their scheduled diagnostic procedures | — | Medium | `UC-PAT-06` (#76) |
| **FR-PAT-11** | The system must allow patients to check the availability status of their diagnostic reports | — | High | `UC-PAT-07` (#77) |
| **FR-PAT-12** | The system must display the list of historical records of completed diagnostic procedures associated with the patient | — | High | `UC-PAT-08` (#78) |
| **FR-PAT-13** | The system must display detailed information about a selected historical diagnostic procedure | FR-PAT-12 | High | `UC-PAT-08` (#78) |
| **FR-PAT-14** | The system must allow patients to submit incident reports | — | Medium | `UC-PAT-09` (#79) |
| **FR-PAT-15** | The system must allow patients to complete and submit satisfaction surveys | — | Low | `UC-PAT-10` (#80) |
| **FR-PAT-16** | The system must display the scheduled follow-up examinations and periodic checkups associated with the patient | FR-PAT-01 | Medium | `UC-PAT-12` (#82) |
| **FR-PAT-17** | The system must display detailed information about a selected scheduled follow-up examination or periodic checkup | FR-PAT-16 | Medium | `UC-PAT-12` (#82) |
| **FR-PAT-18** | The system must display clinical guidelines associated with a scheduled follow-up examination or periodic checkup | FR-PAT-17 | Low | `UC-PAT-11` (#81) |
| **FR-PAT-19** | The system must display detailed information about a selected clinical guideline | FR-PAT-18 | Low | `UC-PAT-11` (#81) |

---

### 3.2 Physician

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PHY-01** | The system shall enable physicians to prescribe multi-modality diagnostic imaging procedures | — | High | `UC-PHY-01` (#19) |
| **FR-PHY-02** | The system shall capture diagnostic procedure requests with priority levels and clinical justifications | FR-PHY-01 | High | `UC-PHY-01` (#19) |
| **FR-PHY-03** | The system shall record anatomical regions, lateralities, and examination modalities | FR-PHY-01 | High | `UC-PHY-01` (#19) |
| **FR-PHY-04** | The system shall allow physicians to schedule periodic surveillance follow-ups | FR-PHY-01 | Low | `UC-PHY-02` (#20) |
| **FR-PHY-05** | The system shall generate automated alerts for pending periodic checkups | FR-PHY-04 | Low | `UC-PHY-02` (#20) |
| **FR-PHY-06** | The system shall provide consult interfaces for examination schedules | — | Medium | `UC-PHY-03` (#21) |
| **FR-PHY-07** | The system shall support modifying, rescheduling, and cancelling prescribed orders | FR-PHY-01 | Medium | `UC-PHY-03` (#21) |
| **FR-PHY-08** | The system shall enforce reason capture and audit logging for order cancellations | FR-PHY-07 | Medium | `UC-PHY-03` (#21) |
| **FR-PHY-09** | The system shall allow physicians to record detailed execution data of procedures | FR-PHY-01 | High | `UC-PHY-04` (#22), `UC-PHY-05` (#23) |
| **FR-PHY-10** | The system shall record radiopharmaceutical/contrast agent administration details | FR-PHY-09 | Medium | `UC-PHY-05` (#23) |
| **FR-PHY-11** | The system shall capture adverse reactions and procedural complications | FR-PHY-09 | Medium | `UC-PHY-05` (#23) |
| **FR-PHY-12** | The system shall provide structured authoring tools for diagnostic reports | FR-PHY-09 | High | `UC-PHY-04` (#22) |
| **FR-PHY-13** | The system shall support preliminary drafting and final digital signing of reports | FR-PHY-12 | High | `UC-PHY-04` (#22) |
| **FR-PHY-14** | The system shall integrate medical image viewing capabilities linked to reports | FR-PHY-12 | High | `UC-PHY-04` (#22) |
| **FR-PHY-15** | The system shall support addenda and amendments to finalized diagnostic reports | FR-PHY-13 | High | `UC-PHY-04` (#22) |
| **FR-PHY-16** | The system shall maintain complete audit history of all report revisions | FR-PHY-15 | High | `UC-PHY-04` (#22) |
| **FR-PHY-17** | The system shall record and categorize clinical incidents | — | Medium | `UC-PHY-05` (#23) |
| **FR-PHY-18** | The system shall provide operational metric dashboards on order status | — | Low | `UC-PHY-06` (#24) |
| **FR-PHY-19** | The system shall generate statistical reports on procedure turn-around times | FR-PHY-18 | Low | `UC-PHY-06` (#24) |
| **FR-PHY-20** | The system shall allow physicians to export clinical and statistical summaries | FR-PHY-18 | Low | `UC-PHY-06` (#24) |

---

### 3.3 Administrative

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-01** | The system must manage patient registration | System of patients | High | `UC-AAD-01` (#84) |
| **FR-02** | The system must manage patient discharge | FR-01 | Medium | `UC-AAD-01` (#84) |
| **FR-03** | The system must modify patient data | FR-01 | Medium | `UC-AAD-01` (#84) |
| **FR-04** | The system must manage the schedule of physicians | System of physicians | High | `UC-AAD-02` (#85) |
| **FR-05** | The system must cancel the schedule of a physician | System of physicians & FR-04 | Medium | `UC-AAD-02` (#85) |
| **FR-06** | The system must handle the rescheduling of a physician's schedule | System of physicians & FR-04 | Medium | `UC-AAD-02` (#85) |
| **FR-07** | The system must manage the schedule of medical staff | — | Medium | `UC-AAD-02` (#85) |
| **FR-08** | The system must manage the worklist of medical staff | — | High | `UC-AAD-04` (#87) |
| **FR-09** | The system must generate reports evaluating schedule occupancy rates, patient waiting times, and appointment cancellations. | — | High | `UC-AAD-06` (#89) |
| **FR-10** | The system must manage the patient waitlist | FR-01 | Medium | `UC-AAD-03` (#86) |
| **FR-11** | The system must manage patient priority | FR-10 | Low | `UC-AAD-03` (#86) |
| **FR-12** | The system must manage the patient calendar | FR-01 | Medium | `UC-AAD-05` (#88) |

---

### 3.4 System Administrator

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-ADM-01** | The system must manage system parameter configurations | — | High | `UC-SYS-01` (#44) |
| **FR-ADM-02** | The system must manage the catalogue and attributes of examination types | FR-ADM-01 | High | `UC-SYS-01` (#44) |
| **FR-ADM-03** | The system must manage imaging procedure clinical protocols and guidelines | FR-ADM-01 | High | `UC-SYS-01` (#44) |
| **FR-ADM-04** | The system must manage room and modality operating schedules | FR-ADM-01 | High | `UC-SYS-01` (#44) |
| **FR-ADM-05** | The system must manage appointment scheduling and slot allocation policies | FR-ADM-01 | High | `UC-SYS-01` (#44) |
| **FR-ADM-06** | The system must manage clinical triage and priority tiers | FR-ADM-01 | High | `UC-SYS-01` (#44) |
| **FR-ADM-07** | The system must manage user roles and security permissions | — | High | `UC-SYS-02` (#50) |
| **FR-ADM-08** | The system must manage role definitions and access capability profiles | FR-ADM-07 | High | `UC-SYS-02` (#50) |
| **FR-ADM-09** | The system must assign and revoke roles for system users | FR-ADM-07 | High | `UC-SYS-02` (#50) |
| **FR-ADM-10** | The system must enforce access control policies across system features | FR-ADM-07 | Medium | `UC-SYS-02` (#50) |
| **FR-ADM-11** | The system must audit system activities and clinical data access | — | High | `UC-SYS-03` (#54) |
| **FR-ADM-12** | The system must record audit logs of clinical data consultations | FR-ADM-11 | High | `UC-SYS-03` (#54) |
| **FR-ADM-13** | The system must record audit logs of diagnostic report modifications and order status changes | FR-ADM-11 | High | `UC-SYS-03` (#54) |
| **FR-ADM-14** | The system must display audit trail records and query filters for security inspections | FR-ADM-11 | High | `UC-SYS-03` (#54) |
| **FR-ADM-15** | The system must export audit reports for compliance and data protection inspections | FR-ADM-14 | Medium | `UC-SYS-03` (#54) |
| **FR-ADM-16** | The system must manage integrations with external hospital systems | — | High | `UC-SYS-04` (#59) |
| **FR-ADM-17** | The system must configure and authenticate via corporate Single Sign-On (SSO) | FR-ADM-16 | High | `UC-SYS-04` (#59) |
| **FR-ADM-18** | The system must configure data exchange with Electronic Health Record (EHR / HCE) | FR-ADM-16 | High | `UC-SYS-04` (#59) |
| **FR-ADM-19** | The system must configure data synchronization with patient admission and administration systems | FR-ADM-16 | High | `UC-SYS-04` (#59) |
| **FR-ADM-20** | The system must configure interoperability interfaces with departmental RIS/PACS platforms | FR-ADM-16 | High | `UC-SYS-04` (#59) |
| **FR-ADM-21** | The system must monitor status and communication health of external integration endpoints | FR-ADM-16 | Medium | `UC-SYS-04` (#59) |
| **FR-ADM-22** | The system must generate global statistics and usage reports | — | High | `UC-SYS-05` (#65) |
| **FR-ADM-23** | The system must generate operational statistics on resource utilization and waiting times | FR-ADM-22 | High | `UC-SYS-05` (#65) |
| **FR-ADM-24** | The system must generate global reports on examination throughput and order fulfillment | FR-ADM-22 | High | `UC-SYS-05` (#65) |
| **FR-ADM-25** | The system must generate system usage and user activity analytics | FR-ADM-22 | High | `UC-SYS-05` (#65) |
| **FR-ADM-26** | The system must export aggregated statistical reports in standard document formats | FR-ADM-22 | Medium | `UC-SYS-05` (#65) |

---

## 4. Use Cases

The complete consolidated inventory of Macro Use Cases registered across the team in GitHub Issues is structured as follows:

### 4.1 Patients

| UC Identifier | GitHub Issue | Title | Submodule | Maven Module | Version | Priority (ISO 29148) |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: |
| `UC-PAT-01` | [#71](https://github.com/paticama/ISO26-ISO2-A1.01/issues/71) | View Scheduled Appointments | Appointment Management | `sescam-patient-portal` | `v0.1.0` | **High** |
| `UC-PAT-02` | [#72](https://github.com/paticama/ISO26-ISO2-A1.01/issues/72) | Confirm Appointment | Appointment Management | `sescam-patient-portal` | `v0.3.0` | **Medium** |
| `UC-PAT-03` | [#73](https://github.com/paticama/ISO26-ISO2-A1.01/issues/73) | Request Appointment Rescheduling | Appointment Management | `sescam-patient-portal` | `v0.5.0` | **Low** |
| `UC-PAT-04` | [#74](https://github.com/paticama/ISO26-ISO2-A1.01/issues/74) | Cancel Appointment | Appointment Management | `sescam-patient-portal` | `v0.3.0` | **Medium** |
| `UC-PAT-05` | [#75](https://github.com/paticama/ISO26-ISO2-A1.01/issues/75) | Receive Notifications and Reminders | Notification Management | `sescam-patient-portal` | `v0.3.0` | **Medium** |
| `UC-PAT-06` | [#76](https://github.com/paticama/ISO26-ISO2-A1.01/issues/76) | View Pre-procedure Instructions | Procedure Information | `sescam-patient-portal` | `v0.4.0` | **Medium** |
| `UC-PAT-07` | [#77](https://github.com/paticama/ISO26-ISO2-A1.01/issues/77) | Check Diagnostic Report Availability | Diagnostic Reports | `sescam-patient-portal` | `v0.2.0` | **High** |
| `UC-PAT-08` | [#78](https://github.com/paticama/ISO26-ISO2-A1.01/issues/78) | View Historical Diagnostic Records | Diagnostic Records | `sescam-patient-portal` | `v0.2.0` | **High** |
| `UC-PAT-09` | [#79](https://github.com/paticama/ISO26-ISO2-A1.01/issues/79) | Submit Incident Report | Patient Feedback | `sescam-patient-portal` | `v0.4.0` | **Medium** |
| `UC-PAT-10` | [#80](https://github.com/paticama/ISO26-ISO2-A1.01/issues/80) | Complete Patient Satisfaction Survey | Patient Feedback | `sescam-patient-portal` | `v0.5.0` | **Low** |
| `UC-PAT-11` | [#81](https://github.com/paticama/ISO26-ISO2-A1.01/issues/81) | View Clinical Guidelines | Clinical Information | `sescam-patient-portal` | `v0.5.0` | **Low** |
| `UC-PAT-12` | [#82](https://github.com/paticama/ISO26-ISO2-A1.01/issues/82) | View Follow-up and Checkup Schedule | Follow-up Management | `sescam-patient-portal` | `v0.4.0` | **Medium** |

---

### 4.2 Physicians

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `UC-PHY-01` | [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19) | Order and Prescribe Diagnostic Procedure | `sescam-order-entry` | `v0.1.0` | **High** |
| `UC-PHY-02` | [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20) | Order Periodic Follow-up Surveillance Procedure | `sescam-order-entry` | `v0.2.0` | **Low** |
| `UC-PHY-03` | [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21) | Manage Orders and Consult Clinical Execution Schedules | `sescam-order-entry` | `v0.3.0` | **Medium** |
| `UC-PHY-04` | [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22) | Author, Edit, and Review Diagnostic Reports and Medical Images | `sescam-execution-reporting` | `v0.1.0` | **High** |
| `UC-PHY-05` | [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23) | Log Procedure Execution Details and Clinical/Operational Incidents | `sescam-execution-reporting` | `v0.2.0` | **Medium** |
| `UC-PHY-06` | [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24) | Consult Operational Metrics on Orders | `sescam-analytics` | `v0.1.0` | **Low** |

---

### 4.3 Administrative / Admissions

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `UC-AAD-01` | [#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84) | Manage Patient | `sescam-administrative` | `v0.1.0` | **High** |
| `UC-AAD-02` | [#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85) | Manage Schedules | `sescam-administrative` | `v0.2.0` | **High** |
| `UC-AAD-03` | [#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86) | Manage Waitlist and Priority | `sescam-administrative` | `v0.3.0` | **Medium** |
| `UC-AAD-04` | [#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87) | Manage Daily Worklist | `sescam-administrative` | `v0.4.0` | **High** |
| `UC-AAD-05` | [#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88) | Book Requested Examination | `sescam-administrative` | `v0.5.0` | **Medium** |
| `UC-AAD-06` | [#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89) | Generate Operational Reports | `sescam-administrative` | `v0.6.0` | **High** |

---

### 4.4 System Administrators

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `UC-SYS-01` | [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44) | Manage System Configurations & Parameters | `sescam-system-admin` | `v0.1.0` | **High** |
| `UC-SYS-02` | [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50) | Manage User Roles & Access Control | `sescam-system-admin` | `v0.2.0` | **High** |
| `UC-SYS-03` | [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54) | Audit & Compliance Management | `sescam-system-admin` | `v0.3.0` | **Medium** |
| `UC-SYS-04` | [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59) | Manage External Integrations & Interoperability | `sescam-system-admin` | `v0.4.0` | **High** |
| `UC-SYS-05` | [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65) | Generate Statistics & Usage Analytics | `sescam-system-admin` | `v0.5.0` | **Medium** |

---

## 5. Cross-Subsystem Dependency Graph & Precedence Hierarchy

In strict compliance with **Criterion 3 (Dependency & Precedence Hierarchy)** of our ISO/IEC/IEEE 29148 prioritization methodology, the following global dependency graph maps the inter-subsystem execution precedence across all four user roles:
- **System Administrator (SYS):** Parameter baseline, RBAC, integrations, and audit.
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
1. **Foundation Level (Levels 0–2):** `SYS-02` (Roles & Access Control) and `SYS-01` (System Configurations) act as the foundational dependency root for the entire system; no clinical or administrative workflow can execute without security scopes and catalog parameters.
2. **Clinical Order Precedence (Levels 3–6):** A patient cannot have an imaging appointment booked (`AAD-05`) or a waitlist ticket created (`AAD-03`) without an active, certified diagnostic order prescribed by a physician (`PHY-01`).
3. **Execution & Reporting Pipeline (Levels 7–10):** Diagnostic reporting (`PHY-04`) and incident logging (`PHY-05`) strictly require confirmed execution data from the daily worklist (`AAD-04`). In turn, patient report availability notifications (`PAT-07`) and historical record consultations (`PAT-08`) depend on finalized report signatures.
4. **Resolution of Circular Dependencies:** Red connectors (e.g., between schedule availability `AAD-02`, booking `AAD-05`, and order management `PHY-03`) are decoupled via asynchronous status flags and event-driven notifications to prevent deadlock in transaction boundaries.

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>