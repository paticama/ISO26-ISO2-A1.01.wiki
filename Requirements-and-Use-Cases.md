# System Requirements & Use Cases

This document constitutes the official engineering baseline for system functional requirements and formal use cases for the **Comprehensive Management System for Radiodiagnostics and Medical Imaging (SESCAM)**, developed by team **ISO26-ISO2-A1.01**.

---

## 1. Prioritization Methodology

In accordance with **ISO/IEC/IEEE 29148:2018** (Systems and software engineering — Life cycle processes — Requirements engineering) and the **Unified Software Development Process (UP)**, requirements and use cases are systematically prioritized to govern their implementation across iterative development sprints (1-week Scrum cadence).

### Evaluation Criteria

1. **Architectural Significance & Technical Risk (Criterion 1):**
   - **High Priority (Priority 0 / High):** Items that exercise core architectural boundaries (client-server remoting, data access layer, session tokens, audit logging), validate critical domain models, or eliminate high technical uncertainty. Must be implemented during the **Elaboration** phase.
   - **Lower Priority:** Items following established CRUD or UI reporting mechanics without novel architectural challenges.

2. **Core Clinical & Stakeholder Value (Criterion 2):**
   - **High Priority (Priority 1 / High):** Essential, non-negotiable capabilities required for healthcare workflows (e.g., prescribing imaging procedures, registering patients, viewing scheduled appointments).
   - **Lower Priority (Priority 2–3 / Medium–Low):** Secondary enhancements, surveys, and optional metrics.

3. **Dependency & Precedence Hierarchy (Criterion 3):**
   - If requirement/use case $B$ depends on domain state or services produced by $A$, $A$ **strictly precedes** $B$ and receives equal or higher scheduling priority.

### Priority Level Mapping

| Priority Tier (ISO 29148) | Numeric Code | Definition | Iteration Target |
| :---: | :---: | :--- | :---: |
| **High** | `0` / `1` | Essential core capability or foundational architectural component. | **Elaboration Phase** (Sprints 1–3) |
| **Medium** | `2` | Standard operational workflow building upon established architecture. | **Construction Phase** (Sprints 4–7) |
| **Low** | `3` | Supplementary feature, elective analytics, or deferred survey report. | **Late Construction** (Sprints 8+) |

---

## 2. Functional Requirements Catalogue

### 2.1 Patient Subsystem

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PAT-01** | The system must display the scheduled appointments of the patient | — | 0 (High) | `CU01` (#71) |
| **FR-PAT-02** | The system must display information about a scheduled appointment | FR-PAT-01 | 1 (High) | `CU01` (#71) |
| **FR-PAT-03** | The system must manage the confirmation of a scheduled appointment | FR-PAT-01 | 2 (Medium) | `CU02` (#72) |
| **FR-PAT-04** | The system must manage the rescheduling requests of a scheduled appointment | FR-PAT-01 | 3 (Low) | `CU03` (#73) |
| **FR-PAT-05** | The system must manage the cancellation of a scheduled appointment | FR-PAT-01 | 2 (Medium) | `CU04` (#74) |
| **FR-PAT-06** | The system must send notifications and reminders | — | 2 (Medium) | `CU05` (#75) |
| **FR-PAT-07** | The system must notify and provide reminders for appointment schedules | FR-PAT-06 | 2 (Medium) | `CU05` (#75) |
| **FR-PAT-08** | The system must notify and provide reminders for pre-procedure preparation instructions | FR-PAT-06 | 3 (Low) | `CU06` (#76) |
| **FR-PAT-09** | The system must notify and provide reminders for diagnosis report availability | FR-PAT-06 | 3 (Low) | `CU07` (#77) |
| **FR-PAT-10** | The system must display the historical records of completed diagnostic procedures | — | 0 (High) | `CU08` (#78) |
| **FR-PAT-11** | The system must display information about a historical record of completed diagnostic procedures | FR-PAT-10 | 1 (High) | `CU08` (#78) |
| **FR-PAT-12** | The system must take in incident reports | — | 1 (High) | `CU09` (#79) |
| **FR-PAT-13** | The system must take in satisfaction surveys | — | 1 (High) | `CU10` (#80) |
| **FR-PAT-14** | The system must display scheduled follow-up examinations and periodic checkups | FR-PAT-01 | 0 (High) | `CU12` (#82) |
| **FR-PAT-15** | The system must display information of a scheduled follow-up examination or periodic checkup | FR-PAT-14 | 1 (High) | `CU12` (#82) |
| **FR-PAT-16** | The system must display clinical guidelines concerning a scheduled follow-up examination or periodic checkup | FR-PAT-15 | 2 (Medium) | `CU11` (#81) |
| **FR-PAT-17** | The system must display information of a clinical guideline | FR-PAT-16 | 2 (Medium) | `CU11` (#81) |

---

### 2.2 Physician Subsystem

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PHY-01** | The system shall enable physicians to prescribe multi-modality diagnostic imaging procedures | — | High | `CU-PHY-01` (#19) |
| **FR-PHY-02** | The system shall capture diagnostic procedure requests with priority levels and clinical justifications | FR-PHY-01 | High | `CU-PHY-01` (#19) |
| **FR-PHY-03** | The system shall record anatomical regions, lateralities, and examination modalities | FR-PHY-01 | High | `CU-PHY-01` (#19) |
| **FR-PHY-04** | The system shall allow physicians to schedule periodic surveillance follow-ups | FR-PHY-01 | Medium | `CU-PHY-02` (#20) |
| **FR-PHY-05** | The system shall generate automated alerts for pending periodic checkups | FR-PHY-04 | Medium | `CU-PHY-02` (#20) |
| **FR-PHY-06** | The system shall provide consult interfaces for examination schedules | — | High | `CU-PHY-03` (#21) |
| **FR-PHY-07** | The system shall support modifying, rescheduling, and cancelling prescribed orders | FR-PHY-01 | High | `CU-PHY-03` (#21) |
| **FR-PHY-08** | The system shall enforce reason capture and audit logging for order cancellations | FR-PHY-07 | High | `CU-PHY-03` (#21) |
| **FR-PHY-09** | The system shall allow physicians to record detailed execution data of procedures | FR-PHY-01 | High | `CU-PHY-05` (#23) |
| **FR-PHY-10** | The system shall record radiopharmaceutical/contrast agent administration details | FR-PHY-09 | Medium | `CU-PHY-05` (#23) |
| **FR-PHY-11** | The system shall capture adverse reactions and procedural complications | FR-PHY-09 | High | `CU-PHY-05` (#23) |
| **FR-PHY-12** | The system shall provide structured authoring tools for diagnostic reports | FR-PHY-09 | High | `CU-PHY-04` (#22) |
| **FR-PHY-13** | The system shall support preliminary drafting and final digital signing of reports | FR-PHY-12 | High | `CU-PHY-04` (#22) |
| **FR-PHY-14** | The system shall integrate medical image viewing capabilities linked to reports | FR-PHY-12 | High | `CU-PHY-04` (#22) |
| **FR-PHY-15** | The system shall support addenda and amendments to finalized diagnostic reports | FR-PHY-13 | Medium | `CU-PHY-04` (#22) |
| **FR-PHY-16** | The system shall maintain complete audit history of all report revisions | FR-PHY-15 | High | `CU-PHY-04` (#22) |
| **FR-PHY-17** | The system shall record and categorize clinical incidents | — | Medium | `CU-PHY-05` (#23) |
| **FR-PHY-18** | The system shall provide operational metric dashboards on order status | — | Low | `CU-PHY-06` (#24) |
| **FR-PHY-19** | The system shall generate statistical reports on procedure turn-around times | FR-PHY-18 | Low | `CU-PHY-06` (#24) |
| **FR-PHY-20** | The system shall allow physicians to export clinical and statistical summaries | FR-PHY-18 | Low | `CU-PHY-06` (#24) |

---

### 2.3 Administrative Subsystem

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-AAD-01** | The system must manage patient registration | Patient System | 1 (High) | `CU01` (#25), `CU02` (#26) |
| **FR-AAD-02** | The system must manage patient discharge | FR-AAD-01 | 2 (Medium) | `CU03` (#27) |
| **FR-AAD-03** | The system must modify patient data | FR-AAD-01 | 2 (Medium) | `CU04` (#28) |
| **FR-AAD-04** | The system must manage the schedule of physicians | Physician System | 1 (High) | `CU05` (#29), `CU06` (#30) |
| **FR-AAD-05** | The system must cancel the schedule of a physician | FR-AAD-04 | 2 (Medium) | `CU07` (#31) |
| **FR-AAD-06** | The system must handle the rescheduling of a physician's schedule | FR-AAD-04 | 2 (Medium) | `CU08` (#32) |
| **FR-AAD-07** | The system must manage the schedule of medical staff | — | 2 (Medium) | `CU09` (#33) |
| **FR-AAD-08** | The system must manage the worklist of medical staff | — | 1 (High) | `CU10` (#34) |
| **FR-AAD-09** | The system must generate reports | — | 1 (High) | `CU11` (#35) |
| **FR-AAD-10** | The system must manage the patient waitlist | FR-AAD-01 | 2 (Medium) | `CU12` (#36), `CU13` (#37), `CU14` (#38) |
| **FR-AAD-11** | The system must manage patient priority | FR-AAD-10 | 3 (Low) | `CU15` (#39) |
| **FR-AAD-12** | The system must manage the patient calendar | FR-AAD-01 | 2 (Medium) | `CU16` (#40), `CU17` (#41), `CU18` (#42), `CU19` (#43) |

---

### 2.4 System Administrator Subsystem

| ID | Functional Requirement Description | Dependencies | Priority | Realizing Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-ADM-01** | The system must manage system parameter configurations | — | 0 (High) | `CU01` (#44) |
| **FR-ADM-02** | The system must manage the catalogue and attributes of examination types | FR-ADM-01 | 1 (High) | `CU02` (#45) |
| **FR-ADM-03** | The system must manage imaging procedure clinical protocols and guidelines | FR-ADM-01 | 1 (High) | `CU03` (#46) |
| **FR-ADM-04** | The system must manage room and modality operating schedules | FR-ADM-01 | 1 (High) | `CU04` (#47) |
| **FR-ADM-05** | The system must manage appointment scheduling and slot allocation policies | FR-ADM-01 | 1 (High) | `CU05` (#48) |
| **FR-ADM-06** | The system must manage clinical triage and priority tiers | FR-ADM-01 | 1 (High) | `CU06` (#49) |
| **FR-ADM-07** | The system must manage user roles and security permissions | — | 0 (High) | `CU07` (#50) |
| **FR-ADM-08** | The system must manage role definitions and access capability profiles | FR-ADM-07 | 1 (High) | `CU08` (#51) |
| **FR-ADM-09** | The system must assign and revoke roles for system users | FR-ADM-07 | 1 (High) | `CU09` (#52) |
| **FR-ADM-10** | The system must enforce access control policies across system features | FR-ADM-07 | 2 (Medium) | `CU10` (#53) |
| **FR-ADM-11** | The system must audit system activities and clinical data access | — | 0 (High) | `CU11` (#54) |
| **FR-ADM-12** | The system must record audit logs of clinical data consultations | FR-ADM-11 | 1 (High) | `CU12` (#55) |
| **FR-ADM-13** | The system must record audit logs of diagnostic report modifications and order status changes | FR-ADM-11 | 1 (High) | `CU13` (#56) |
| **FR-ADM-14** | The system must display audit trail records and query filters for security inspections | FR-ADM-11 | 1 (High) | `CU14` (#57) |
| **FR-ADM-15** | The system must export audit reports for compliance and data protection inspections | FR-ADM-14 | 2 (Medium) | `CU15` (#58) |
| **FR-ADM-16** | The system must manage integrations with external hospital systems | — | 0 (High) | `CU16` (#59) |
| **FR-ADM-17** | The system must configure and authenticate via corporate Single Sign-On (SSO) | FR-ADM-16 | 1 (High) | `CU17` (#60) |
| **FR-ADM-18** | The system must configure data exchange with Electronic Health Record (EHR / HCE) | FR-ADM-16 | 1 (High) | `CU18` (#61) |
| **FR-ADM-19** | The system must configure data synchronization with patient admission and administration systems | FR-ADM-16 | 1 (High) | `CU19` (#62) |
| **FR-ADM-20** | The system must configure interoperability interfaces with departmental RIS/PACS platforms | FR-ADM-16 | 1 (High) | `CU20` (#63) |
| **FR-ADM-21** | The system must monitor status and communication health of external integration endpoints | FR-ADM-16 | 2 (Medium) | `CU21` (#64) |
| **FR-ADM-22** | The system must generate global statistics and usage reports | — | 0 (High) | `CU22` (#65) |
| **FR-ADM-23** | The system must generate operational statistics on resource utilization and waiting times | FR-ADM-22 | 1 (High) | `CU23` (#66) |
| **FR-ADM-24** | The system must generate global reports on examination throughput and order fulfillment | FR-ADM-22 | 1 (High) | `CU24` (#67) |
| **FR-ADM-25** | The system must generate system usage and user activity analytics | FR-ADM-22 | 1 (High) | `CU25` (#68) |
| **FR-ADM-26** | The system must export aggregated statistical reports in standard document formats | FR-ADM-22 | 2 (Medium) | `CU26` (#69) |

---

## 3. Team Use Cases Master Index

The complete inventory of 63 Use Cases registered across the team in GitHub Issues is structured as follows:

### 3.1 Physicians
| CU Code | GitHub Issue | Title | Module | Phase | Priority |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `CU-PHY-01` | [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19) | Order and Prescribe Diagnostic Procedure | `sescam-order-entry` | Inception | High |
| `CU-PHY-02` | [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20) | Order Periodic Follow-up Surveillance Procedure | `sescam-order-entry` | Inception | Medium |
| `CU-PHY-03` | [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21) | Manage Orders and Consult Clinical Execution Schedules | `sescam-order-entry` | Inception | High |
| `CU-PHY-04` | [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22) | Author, Edit, and Review Diagnostic Reports and Medical Images | `sescam-execution-reporting` | Inception | High |
| `CU-PHY-05` | [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23) | Log Procedure Execution Details and Clinical/Operational Incidents | `sescam-execution-reporting` | Inception | High |
| `CU-PHY-06` | [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24) | Consult Operational Metrics on Orders | `sescam-analytics` | Inception | Low |

### 3.2 Administrative Staff
| CU Code | GitHub Issue | Title | Module | Phase | Priority |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `CU01` | [#25](https://github.com/paticama/ISO26-ISO2-A1.01/issues/25) | Register Patient | `Administrative` | Inception | High (1) |
| `CU02` | [#26](https://github.com/paticama/ISO26-ISO2-A1.01/issues/26) | View Patient Information | `Administrative` | Inception | High (1) |
| `CU03` | [#27](https://github.com/paticama/ISO26-ISO2-A1.01/issues/27) | Discharge Patient | `Administrative` | Inception | Medium (2) |
| `CU04` | [#28](https://github.com/paticama/ISO26-ISO2-A1.01/issues/28) | Update Patient Information | `Administrative` | Inception | Medium (2) |
| `CU05` | [#29](https://github.com/paticama/ISO26-ISO2-A1.01/issues/29) | Create Physician Schedule | `Administrative` | Inception | High (1) |
| `CU06` | [#30](https://github.com/paticama/ISO26-ISO2-A1.01/issues/30) | View Physician Schedule | `Administrative` | Inception | High (1) |
| `CU07` | [#31](https://github.com/paticama/ISO26-ISO2-A1.01/issues/31) | Cancel Physician Schedule | `Administrative` | Inception | Medium (2) |
| `CU08` | [#32](https://github.com/paticama/ISO26-ISO2-A1.01/issues/32) | Reschedule Physician Schedule | `Administrative` | Inception | Medium (2) |
| `CU09` | [#33](https://github.com/paticama/ISO26-ISO2-A1.01/issues/33) | Manage Medical Staff Schedule | `Administrative` | Inception | Medium (2) |
| `CU10` | [#34](https://github.com/paticama/ISO26-ISO2-A1.01/issues/34) | Manage Medical Staff Worklist | `Administrative` | Inception | High (1) |
| `CU11` | [#35](https://github.com/paticama/ISO26-ISO2-A1.01/issues/35) | Generate Administrative Report | `Administrative` | Inception | High (1) |
| `CU12` | [#36](https://github.com/paticama/ISO26-ISO2-A1.01/issues/36) | Add Patient To Waitlist | `Administrative` | Inception | Medium (2) |
| `CU13` | [#37](https://github.com/paticama/ISO26-ISO2-A1.01/issues/37) | Remove Patient From Waitlist | `Administrative` | Inception | Medium (2) |
| `CU14` | [#38](https://github.com/paticama/ISO26-ISO2-A1.01/issues/38) | View Waitlist | `Administrative` | Inception | Medium (2) |
| `CU15` | [#39](https://github.com/paticama/ISO26-ISO2-A1.01/issues/39) | Manage Patient Priority | `Administrative` | Inception | Low (3) |
| `CU16` | [#40](https://github.com/paticama/ISO26-ISO2-A1.01/issues/40) | Create Appointment | `Administrative` | Inception | Medium (2) |
| `CU17` | [#41](https://github.com/paticama/ISO26-ISO2-A1.01/issues/41) | Modify Appointment | `Administrative` | Inception | Medium (2) |
| `CU18` | [#42](https://github.com/paticama/ISO26-ISO2-A1.01/issues/42) | Cancel Appointment | `Administrative` | Inception | Medium (2) |
| `CU19` | [#43](https://github.com/paticama/ISO26-ISO2-A1.01/issues/43) | View Patient Calendar | `Administrative` | Inception | Medium (2) |

### 3.3 System Administrators
| CU Code | GitHub Issue | Title | Module | Phase | Priority |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `CU01` | [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44) | Configure System Parameters | `Administrators` | Inception | High (0) |
| `CU02` | [#45](https://github.com/paticama/ISO26-ISO2-A1.01/issues/45) | Manage Examination Catalogue | `Administrators` | Inception | High (1) |
| `CU03` | [#46](https://github.com/paticama/ISO26-ISO2-A1.01/issues/46) | Manage Clinical Protocols | `Administrators` | Inception | High (1) |
| `CU04` | [#47](https://github.com/paticama/ISO26-ISO2-A1.01/issues/47) | Configure Operating Schedules | `Administrators` | Inception | High (1) |
| `CU05` | [#48](https://github.com/paticama/ISO26-ISO2-A1.01/issues/48) | Configure Scheduling Policies | `Administrators` | Inception | High (1) |
| `CU06` | [#49](https://github.com/paticama/ISO26-ISO2-A1.01/issues/49) | Configure Triage Tiers | `Administrators` | Inception | High (1) |
| `CU07` | [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50) | Manage Security Permissions | `Administrators` | Inception | High (0) |
| `CU08` | [#51](https://github.com/paticama/ISO26-ISO2-A1.01/issues/51) | Define Role Profiles | `Administrators` | Inception | High (1) |
| `CU09` | [#52](https://github.com/paticama/ISO26-ISO2-A1.01/issues/52) | Assign User Roles | `Administrators` | Inception | High (1) |
| `CU10` | [#53](https://github.com/paticama/ISO26-ISO2-A1.01/issues/53) | Enforce Access Policies | `Administrators` | Inception | Medium (2) |
| `CU11` | [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54) | Audit System Activities | `Administrators` | Inception | High (0) |
| `CU12` | [#55](https://github.com/paticama/ISO26-ISO2-A1.01/issues/55) | Log Data Consultations | `Administrators` | Inception | High (1) |
| `CU13` | [#56](https://github.com/paticama/ISO26-ISO2-A1.01/issues/56) | Log Status Modifications | `Administrators` | Inception | High (1) |
| `CU14` | [#57](https://github.com/paticama/ISO26-ISO2-A1.01/issues/57) | View Audit Trail | `Administrators` | Inception | High (1) |
| `CU15` | [#58](https://github.com/paticama/ISO26-ISO2-A1.01/issues/58) | Export Compliance Reports | `Administrators` | Inception | Medium (2) |
| `CU16` | [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59) | Manage External Integrations | `Administrators` | Inception | High (0) |
| `CU17` | [#60](https://github.com/paticama/ISO26-ISO2-A1.01/issues/60) | Authenticate via SSO | `Administrators` | Inception | High (1) |
| `CU18` | [#61](https://github.com/paticama/ISO26-ISO2-A1.01/issues/61) | Configure EHR Integration | `Administrators` | Inception | High (1) |
| `CU19` | [#62](https://github.com/paticama/ISO26-ISO2-A1.01/issues/62) | Synchronize Patient Admission | `Administrators` | Inception | High (1) |
| `CU20` | [#63](https://github.com/paticama/ISO26-ISO2-A1.01/issues/63) | Configure RIS/PACS Interoperability | `Administrators` | Inception | High (1) |
| `CU21` | [#64](https://github.com/paticama/ISO26-ISO2-A1.01/issues/64) | Monitor Integration Health | `Administrators` | Inception | Medium (2) |
| `CU22` | [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65) | Generate System Reports | `Administrators` | Inception | High (0) |
| `CU23` | [#66](https://github.com/paticama/ISO26-ISO2-A1.01/issues/66) | Generate Operational Statistics | `Administrators` | Inception | High (1) |
| `CU24` | [#67](https://github.com/paticama/ISO26-ISO2-A1.01/issues/67) | Generate Throughput Reports | `Administrators` | Inception | High (1) |
| `CU25` | [#68](https://github.com/paticama/ISO26-ISO2-A1.01/issues/68) | View Usage Analytics | `Administrators` | Inception | High (1) |
| `CU26` | [#69](https://github.com/paticama/ISO26-ISO2-A1.01/issues/69) | Export Aggregated Reports | `Administrators` | Inception | Medium (2) |

### 3.4 Patients
| CU Code | GitHub Issue | Title | Module | Phase | Priority |
| :---: | :---: | :--- | :--- | :---: | :---: |
| `CU01` | [#71](https://github.com/paticama/ISO26-ISO2-A1.01/issues/71) | View Scheduled Appointments | `Patient` | Inception | High (0) |
| `CU02` | [#72](https://github.com/paticama/ISO26-ISO2-A1.01/issues/72) | Confirm Appointment | `Patient` | Inception | Medium (2) |
| `CU03` | [#73](https://github.com/paticama/ISO26-ISO2-A1.01/issues/73) | Request Appointment Rescheduling | `Patient` | Inception | Low (3) |
| `CU04` | [#74](https://github.com/paticama/ISO26-ISO2-A1.01/issues/74) | Cancel Appointment | `Patient` | Inception | Medium (2) |
| `CU05` | [#75](https://github.com/paticama/ISO26-ISO2-A1.01/issues/75) | Receive Notifications and Reminders | `Patient` | Inception | Medium (2) |
| `CU06` | [#76](https://github.com/paticama/ISO26-ISO2-A1.01/issues/76) | View Pre-procedure Instructions | `Patient` | Inception | Low (3) |
| `CU07` | [#77](https://github.com/paticama/ISO26-ISO2-A1.01/issues/77) | Check Diagnostic Report Availability | `Patient` | Inception | Low (3) |
| `CU08` | [#78](https://github.com/paticama/ISO26-ISO2-A1.01/issues/78) | View Historical Diagnostic Records | `Patient` | Inception | High (0) |
| `CU09` | [#79](https://github.com/paticama/ISO26-ISO2-A1.01/issues/79) | Submit Incident Report | `Patient` | Inception | High (1) |
| `CU10` | [#80](https://github.com/paticama/ISO26-ISO2-A1.01/issues/80) | Complete Patient Satisfaction Survey | `Patient` | Inception | High (1) |
| `CU11` | [#81](https://github.com/paticama/ISO26-ISO2-A1.01/issues/81) | View Clinical Guidelines | `Patient` | Inception | Medium (2) |
| `CU12` | [#82](https://github.com/paticama/ISO26-ISO2-A1.01/issues/82) | View Follow-up and Checkup Schedule | `Patient` | Inception | High (0) |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>