# System Requirements & Use Cases

This document constitutes the official engineering baseline for system functional requirements and formal use cases for the **Comprehensive Management System for Radiodiagnostics and Medical Imaging (SESCAM)**, developed by team **ISO26-ISO2-A1.01**.

---

## 1. Prioritization Methodology

In accordance with **ISO/IEC/IEEE 29148:2018** (*Systems and software engineering — Life cycle processes — Requirements engineering*) which is used as a reference for priority criteria and the **Unified Software Development Process (UP)**, requirements and use cases are systematically prioritized to govern their implementation across the approved iterations.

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
| **High** | Essential capability or foundational architectural component. Non-negotiable for system viability. | **Elaboration Phase** |
| **Medium** | Standard operational workflow building upon established architecture. High stakeholder value. | **Construction Phase** |
| **Low** | Supplementary feature, elective analytics, or deferred survey report. Can be postponed without risk. | **Late Construction** |

“Late Construction” denotes the final Construction iteration; it is not a separate UP phase.

A use case takes the highest priority among the functional requirements it realizes; its phase follows from that priority (High → Elaboration, Medium → Construction, Low → Late Construction).

Elaboration realizes 11 use cases: `UC-PAT-01`, `UC-PHY-01`, `UC-PHY-04`, `UC-PHY-05`, `UC-AAD-01`, `UC-AAD-02`, `UC-AAD-05`, `UC-ADM-01`, `UC-ADM-02`, `UC-ADM-03`, and `UC-ADM-04`. Its architectural boundaries include the audit log, which diagnostic reports and order changes write to from Elaboration onwards (NFR-11), and the procedure execution data on which diagnostic reporting depends.

---

## 2. Architectural Evolution: Transition from Granular Requirements to Macro Use Cases

> [!NOTE]
> Following our initial elicitation sprint, the team observed that treating each individual Functional Requirement as an isolated Use Case resulted in severe workflow fragmentation (with some roles expanding to 26 granular items while others had 4). 
> 
> As ratified in the Extraordinary Meeting of 09.11.2026, **one requirement does not equal one use case**. In UML 2.5 and agile software engineering, a **Use Case** represents a complete, end-to-end user interaction sequence achieving an observable business or clinical goal, naturally realizing multiple **Functional Requirements** (the atomic capabilities the system must provide). Therefore, all subsystems have been restructured into **5 to 7 cohesive Macro Use Cases** using Semantic Versioning initial-development versions (`0.y.z`); within each module the minor version follows delivery order.

---

## 3. Functional Requirements

### 3.1 Patient

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PAT-01** | The system must display the list of scheduled appointments associated with the patient | — | High | `UC-PAT-01` ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-02** | The system must display detailed information about a selected scheduled appointment | FR-PAT-01 | High | `UC-PAT-01` ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-03** | The system must allow the patient to confirm a scheduled appointment | FR-PAT-01 | Medium | `UC-PAT-01` ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-04** | The system must allow the patient to request the rescheduling of a scheduled appointment | FR-PAT-01 | High | `UC-PAT-01` ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-05** | The system must allow the patient to cancel a scheduled appointment | FR-PAT-01 | High | `UC-PAT-01` ([#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102)) |
| **FR-PAT-06** | The system must provide guidance on preparation requirements and fasting for appointments | FR-PAT-01 | Low | `UC-PAT-04` ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |
| **FR-PAT-07** | The system must allow the patient to consult their diagnostic and clinical history | — | Medium | `UC-PAT-02` ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-08** | The system must allow the patient to view and download available diagnostic reports | FR-PAT-07 | Medium | `UC-PAT-02` ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-09** | The system must allow the patient to view and download associated medical imaging studies | FR-PAT-07 | Medium | `UC-PAT-02` ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-10** | The system must display a timeline view of past and upcoming appointments and follow-ups | FR-PAT-01, FR-PAT-07 | Medium | `UC-PAT-02` ([#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106)) |
| **FR-PAT-11** | The system must send automated reminders about upcoming appointments via SMS or email | FR-PAT-01 | Medium | `UC-PAT-03` ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-12** | The system must notify the patient when a new diagnostic report is available | FR-PAT-08 | Medium | `UC-PAT-03` ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-13** | The system must allow the patient to configure their notification preferences | — | Low | `UC-PAT-03` ([#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105)) |
| **FR-PAT-14** | The system must display clinical guidelines associated with a scheduled follow-up examination | — | Low | `UC-PAT-04` ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |
| **FR-PAT-15** | The system must display detailed information about a selected clinical guideline | FR-PAT-14 | Low | `UC-PAT-04` ([#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101)) |
| **FR-PAT-16** | The system must allow patients to submit incident reports | — | Medium | `UC-PAT-05` ([#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103)) |
| **FR-PAT-17** | The system must provide information about the status of a submitted incident | FR-PAT-16 | Medium | `UC-PAT-05` ([#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103)) |
| **FR-PAT-18** | The system must allow patients to submit satisfaction surveys about their experience | — | Low | `UC-PAT-06` ([#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104)) |
| **FR-PAT-19** | The system must provide questions about the general experience and the treatment received | FR-PAT-18 | Low | `UC-PAT-06` ([#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104)) |

---

### 3.2 Physician

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-PHY-01** | The system shall enable physicians to prescribe multi-modality diagnostic imaging procedures | — | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-02** | The system shall mandate structured clinical justifications for high-radiation procedures | FR-PHY-01 | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-03** | The system shall verify patient allergy records, renal function, and pregnancy status before order validation | FR-PHY-01 | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-04** | The system shall prevent ordering duplicate examinations within a configurable time window | FR-PHY-01 | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-05** | The system shall allow ordering physicians to track real-time order lifecycle transitions | FR-PHY-01 | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-06** | The system shall validate that selected procedure protocols conform to regulatory clinical pathways | FR-PHY-01 | High | `UC-PHY-01` ([#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19)) |
| **FR-PHY-07** | The system shall automate the scheduling of recurring periodic surveillance studies | FR-PHY-01 | Medium | `UC-PHY-02` ([#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20)) |
| **FR-PHY-08** | The system shall support clinical protocols for periodic surveillance procedures | FR-PHY-07 | Medium | `UC-PHY-02` ([#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20)) |
| **FR-PHY-09** | The system shall support tracking patient observations and follow-ups | FR-PHY-07 | Medium | `UC-PHY-02` ([#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20)) |
| **FR-PHY-10** | The system shall provide consult interfaces for examination schedules | — | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-11** | The system shall allow physicians to modify order clinical parameters prior to procedure execution | FR-PHY-01 | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-12** | The system shall permit cancellation of orders with mandatory audit justifications | FR-PHY-01 | Medium | `UC-PHY-03` ([#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21)) |
| **FR-PHY-13** | The system shall provide structured authoring tools for diagnostic reports | — | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-14** | The system shall integrate an interactive DICOM medical image viewer | FR-PHY-13 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-15** | The system shall require cryptographic digital signatures for finalizing diagnostic reports | FR-PHY-13 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-16** | The system shall alert ordering clinicians immediately upon recording critical emergency findings | FR-PHY-13 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-17** | The system shall provide versioned addenda capabilities for post-signature report amendments | FR-PHY-15 | High | `UC-PHY-04` ([#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22)) |
| **FR-PHY-18** | The system shall record cumulative radiation dosage metrics per procedure | — | High | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-19** | The system shall log contrast media type, volume, batch numbers, and adverse reactions | — | High | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-20** | The system shall capture technical radiotracer activity data for nuclear medicine | — | High | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-21** | The system shall record and categorize clinical incidents | — | High | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-22** | The system shall support clinical execution logging | — | High | `UC-PHY-05` ([#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23)) |
| **FR-PHY-23** | The system shall provide operational metric dashboards on order status | — | Low | `UC-PHY-06` ([#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24)) |

---

### 3.3 Administrative

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-AAD-01** | The system shall support the registration and updating of patient demographic and clinical information | — | High | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-02** | The system shall manage patient contact details and notification channels | FR-AAD-01 | High | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-03** | The system shall maintain historical logs of patient information changes for auditing purposes | FR-AAD-01 | High | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-04** | The system shall support patient record searches across multiple fields | FR-AAD-01 | High | `UC-AAD-01` ([#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84)) |
| **FR-AAD-05** | The system shall manage examination room availability, working hours, and operational capacity | — | High | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-06** | The system shall support the scheduling and management of technician and staff shifts per room | FR-AAD-05 | High | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-07** | The system shall allow the blocking of examination room slots for maintenance or downtime | FR-AAD-05 | High | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-08** | The system shall provide schedule visualization across various time horizons | FR-AAD-05 | High | `UC-AAD-02` ([#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85)) |
| **FR-AAD-09** | The system shall manage patient entries in waitlists by modality and procedure | — | Medium | `UC-AAD-03` ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| **FR-AAD-10** | The system shall calculate priority scores and re-rank waitlists dynamically | FR-AAD-09 | Medium | `UC-AAD-03` ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| **FR-AAD-11** | The system shall support manual priority adjustments with mandatory audit justifications | FR-AAD-10 | Medium | `UC-AAD-03` ([#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86)) |
| **FR-AAD-12** | The system shall generate daily worklists per room and modality | — | Medium | `UC-AAD-04` ([#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87)) |
| **FR-AAD-13** | The system shall track real-time patient reception, check-in, and waiting room statuses | FR-AAD-12 | Medium | `UC-AAD-04` ([#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87)) |
| **FR-AAD-14** | The system shall log timestamps for key workflow stages | FR-AAD-13 | Medium | `UC-AAD-04` ([#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87)) |
| **FR-AAD-15** | The system shall match examination requests against available slots | FR-AAD-05 | High | `UC-AAD-05` ([#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88)) |
| **FR-AAD-16** | The system shall handle slot locking and conflict prevention during booking | FR-AAD-15 | High | `UC-AAD-05` ([#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88)) |
| **FR-AAD-17** | The system shall generate appointment confirmations with preparation instructions | FR-AAD-15 | High | `UC-AAD-05` ([#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88)) |
| **FR-AAD-18** | The system shall generate operational reports on attendance, room occupancy, and wait times | — | Low | `UC-AAD-06` ([#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89)) |

---

### 3.4 System Administrator

| ID | Functional Requirement Description | Dependencies | Priority | Use Case(s) |
| :--- | :--- | :---: | :---: | :--- |
| **FR-ADM-01** | The system shall configure examination types, modalities, and standard durations | — | High | `UC-ADM-01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-02** | The system shall define triage categories, target response windows, and scoring algorithms | FR-ADM-01 | High | `UC-ADM-01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-03** | The system shall establish cancellation time limits and reschedule policies | FR-ADM-01 | High | `UC-ADM-01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-04** | The system must manage imaging procedure clinical protocols and guidelines | FR-ADM-01 | High | `UC-ADM-01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-05** | The system shall manage standard patient preparation instructions per procedure | FR-ADM-01 | High | `UC-ADM-01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-06** | The system shall configure notification dispatch rules, retry policies, and quiet hours | — | High | `UC-ADM-01` ([#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44)) |
| **FR-ADM-07** | The system shall configure user accounts and authentication mechanisms | — | High | `UC-ADM-02` ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-08** | The system shall manage role definitions, permissions, and access control policies (RBAC) | FR-ADM-07 | High | `UC-ADM-02` ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-09** | The system shall support account lifecycle operations | FR-ADM-07 | High | `UC-ADM-02` ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-10** | The system shall enforce password policies and session timeout configurations | FR-ADM-07 | High | `UC-ADM-02` ([#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50)) |
| **FR-ADM-11** | The system shall record security and operational audit logs for all sensitive transactions | — | High | `UC-ADM-03` ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-12** | The system shall provide audit log query, filtering, and export tools | FR-ADM-11 | High | `UC-ADM-03` ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-13** | The system shall detect and alert on anomalous access patterns or repeated security failures | FR-ADM-11 | High | `UC-ADM-03` ([#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54)) |
| **FR-ADM-14** | The system shall manage connections and credentials for external hospital information systems | — | High | `UC-ADM-04` ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-15** | The system shall monitor external interface statuses, latency, and throughput metrics | FR-ADM-14 | High | `UC-ADM-04` ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-16** | The system shall configure message retry queues and dead-letter handling | FR-ADM-14 | High | `UC-ADM-04` ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-17** | The system shall configure data retention periods and archiving policies | — | High | `UC-ADM-04` ([#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59)) |
| **FR-ADM-18** | The system shall provide analytical dashboards on system performance, usage, and uptime | — | Low | `UC-ADM-05` ([#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65)) |

---

## 4. Non-Functional Requirements

### 4.1 Product Quality Requirements

Product non-functional requirements are specified following **ISO/IEC 25010** quality characteristics and are prioritized based on clinical risk and regulatory criticality:

| ID | ISO/IEC 25010 Characteristic | Requirement Description | Priority |
| :---: | :--- | :--- | :---: |
| **NFR-01** | Functional Suitability (Completeness) | The system shall cover all specified operational workflows without requiring undocumented manual workarounds. | **High** |
| **NFR-02** | Reliability (Availability) | The system shall maintain $\ge 99.5\%$ operational availability during standard service hours. | **High** |
| **NFR-03** | Reliability (Fault tolerance) | System state and transactions shall recover consistently following unexpected service restarts. | **High** |
| **NFR-04** | Performance Efficiency (Time behavior) | Standard transactional queries shall complete in $\le 1.5\text{ s}$ under normal load conditions. | **Medium** |
| **NFR-05** | Performance Efficiency (Capacity) | The database layer shall support simultaneous concurrent access by up to 100 active sessions. | **Medium** |
| **NFR-06** | Usability (Operability) | Standard clinical flows shall be executable with minimal navigation steps, following consistent UI conventions. | **Medium** |
| **NFR-07** | Usability (Accessibility) | Web interfaces shall comply with WCAG 2.1 Level AA accessibility standards. | **Medium** |
| **NFR-08** | Security (Confidentiality) | Patient records, DICOM metadata, and diagnostic reports shall be encrypted at rest and in transit (TLS 1.3). | **High** |
| **NFR-09** | Security (Integrity) | Data modifications shall be cryptographically attributed to authenticated users and prevent unauthorized tampering. | **High** |
| **NFR-10** | Security (Non-repudiation) | Diagnostic reports and electronic prescriptions shall require non-repudiable digital signatures. | **High** |
| **NFR-11** | Security (Accountability) | All access to sensitive patient clinical and demographic data shall generate immutable audit records. | **High** |
| **NFR-12** | Maintainability (Modularity) | The system shall be partitioned into cohesive, loosely coupled components guided by SOLID principles. | **High** |
| **NFR-13** | Portability (Installability) | Core backend services shall package into reproducible Maven container artifacts executable on Linux and Windows. | **Medium** |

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

The complete consolidated inventory of Macro Use Cases registered across the team in GitHub Issues is structured across the **4 core user subsystems**, comprising **23 macro use cases**. Below, each subsystem presents its **Global UML Use Case Diagram**, its consolidated planning table, and the **detailed individual use case diagrams** specifying primary and secondary flows, system actors, and UML dependencies (`«include»`, `«extend»`).

---

### 5.1 Patients

The Patient subsystem empowers patients with autonomous appointment management, secure clinical report and DICOM image visualization, real-time notification subscriptions, and bi-directional hospital communication.

#### 5.1.0 Global Patient Use Case Diagram

<div align="center">
  <img width="620" alt="pat-usecases" src="https://github.com/user-attachments/assets/4510e79c-6d5c-4520-b50d-c3369d9aaef2" />
  <p><em>Figure 5.1: Global UML Use Case Diagram for the Patient Subsystem.</em></p>
</div>

> **[DEPRECATED] values (struck through in the Maven Module and Version columns):** module and version planned until 18/11/2026. *Reason:* on 18/11 the team approved ten domain modules (patients and schedules left `sescam-admissions`, ADR-014) and a new versioning rule (a domain module gets `v1.0.0` with its first use case, ADR-016). See [PLAN18-11.md](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/PLAN18-11.md) §5.

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase | Iteration |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :---: |
| `UC-PAT-01` | [#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102) | Manage My Appointments | `sescam-admissions` (C5) | `v1.1.0`<br><sub>~~`v0.4.0`~~</sub> | **High** | Elaboration | 2 |
| `UC-PAT-02` | [#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106) | Consult My Diagnostic History and Reports | `sescam-diagnostics` (C7) | `v1.2.0`<br><sub>~~`v0.3.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-PAT-03` | [#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105) | Notify Patient | `sescam-communication` (C8) | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-PAT-04` | [#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101) | Consult My Follow-ups and Clinical Guidelines | `sescam-orders` (C4) | `v1.3.0`<br><sub>~~`v0.4.0`~~</sub> | **Low** | Late Construction | 4 |
| `UC-PAT-05` | [#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103) | Submit Incident Report | `sescam-communication` (C8) | `v1.1.0`<br><sub>~~`v0.2.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-PAT-06` | [#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104) | Complete Satisfaction Survey | `sescam-communication` (C8) | `v1.2.0`<br><sub>~~`v0.3.0`~~</sub> | **Low** | Late Construction | 4 |

#### 5.1.1 Detailed Patient Use Case Diagrams

* **`UC-PAT-01`: Manage My Appointments** (Issue [#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102))  
  *Actor:* Patient • *Module:* `sescam-admissions` • *Realizes:* `FR-PAT-01`, `FR-PAT-02`, `FR-PAT-04`, `FR-PAT-05`, `FR-PAT-06`  
  *Description:* Consultation, confirmation, cancellation, and rescheduling of scheduled radiodiagnostic appointments.
  <div align="center">
    <img width="800" alt="uc-pat-01" src="https://github.com/user-attachments/assets/00c6e588-623a-4b83-96f5-4aed9755b80b" />
  </div>

* **`UC-PAT-02`: Consult My Diagnostic History and Reports** (Issue [#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106))  
  *Actor:* Patient • *Module:* `sescam-diagnostics` • *Realizes:* `FR-PAT-07`, `FR-PAT-08`, `FR-PAT-09`, `FR-PAT-10`  
  *Description:* Authenticated access to diagnostic reports, clinical findings summaries, and DICOM medical image viewer.
  <div align="center">
    <img width="720" alt="uc-pat-02" src="https://github.com/user-attachments/assets/111fba23-521c-4d6d-a197-6aa83b9381f3" />
  </div>

* **`UC-PAT-03`: Notify Patient** (Issue [#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105))  
  *Actor:* System / Communication Gateway (Interacts with Patient) • *Module:* `sescam-communication` • *Realizes:* `FR-PAT-11`, `FR-PAT-12`, `FR-PAT-13`  
  *Description:* Multi-channel delivery (SMS, email, push notifications) of appointment reminders, schedule changes, and preparation rules.
  <div align="center">
    <img width="500" alt="uc-pat-03" src="https://github.com/user-attachments/assets/5545f859-8886-496f-95e7-672bf546a277" />
  </div>

* **`UC-PAT-04`: Consult My Follow-ups and Clinical Guidelines** (Issue [#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101))  
  *Actor:* Patient • *Module:* `sescam-orders` • *Realizes:* `FR-PAT-03`, `FR-PAT-14`, `FR-PAT-15`  
  *Description:* Consultation of upcoming periodic surveillance dates and pre-procedure preparation guidelines (fasting, hydration).
  <div align="center">
    <img width="650" alt="uc-pat-04" src="https://github.com/user-attachments/assets/4f5c5621-4753-4411-9c06-ee1a814686d1" />
  </div>

* **`UC-PAT-05`: Submit Incident Report** (Issue [#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103))  
  *Actor:* Patient • *Module:* `sescam-communication` • *Realizes:* `FR-PAT-16`, `FR-PAT-17`  
  *Description:* Patient submission of logistical incidents, adverse post-examination reactions, or administrative claims.
  <div align="center">
    <img width="650" alt="uc-pat-05" src="https://github.com/user-attachments/assets/bf91070d-e92f-4635-953b-a1fda57e0623" />
  </div>

* **`UC-PAT-06`: Complete Satisfaction Survey** (Issue [#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104))  
  *Actor:* Patient • *Module:* `sescam-communication` • *Realizes:* `FR-PAT-18`, `FR-PAT-19`  
  *Description:* Post-procedure patient experience evaluation and anonymous quality survey completion.
  <div align="center">
    <img width="650" alt="uc-pat-06" src="https://github.com/user-attachments/assets/61c5f440-ba45-448b-a80e-d145f92c61b7" />
  </div>

---

### 5.2 Physicians

The Physician subsystem serves ordering clinicians and radiologist specialists. It governs clinical procedure prescription, surveillance order generation, structured diagnostic reporting, radiation dose logging, and departmental analytics.

#### 5.2.0 Global Physician Use Case Diagram

<div align="center">
  <img width="850" alt="phy-usecases" src="https://github.com/user-attachments/assets/e6fb858e-eabc-45a4-b629-4c29b164d657" />
  <p><em>Figure 5.2: Global UML Use Case Diagram for the Physician Subsystem.</em></p>
</div>

> **[DEPRECATED] values (struck through in the Maven Module and Version columns):** module and version planned until 18/11/2026. *Reason:* on 18/11 the team approved ten domain modules (patients and schedules left `sescam-admissions`, ADR-014) and a new versioning rule (a domain module gets `v1.0.0` with its first use case, ADR-016). See [PLAN18-11.md](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/PLAN18-11.md) §5.

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase | Iteration |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :---: |
| `UC-PHY-01` | [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19) | Order and Prescribe Diagnostic Procedure | `sescam-orders` (C4) | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **High** | Elaboration | 2 |
| `UC-PHY-02` | [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20) | Order Periodic Follow-up Surveillance Procedure | `sescam-orders` (C4) | `v1.1.0`<br><sub>~~`v0.3.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-PHY-03` | [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21) | Manage Orders and Consult Clinical Execution Schedules | `sescam-orders` (C4) | `v1.2.0`<br><sub>~~`v0.2.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-PHY-04` | [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22) | Author, Edit, and Review Diagnostic Reports and Medical Images | `sescam-diagnostics` (C7) | `v1.1.0`<br><sub>~~`v0.2.0`~~</sub> | **High** | Elaboration | 2 |
| `UC-PHY-05` | [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23) | Log Procedure Execution Details and Clinical/Operational Incidents | `sescam-diagnostics` (C7) | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **High** | Elaboration | 2 |
| `UC-PHY-06` | [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24) | Consult Operational Metrics on Orders | `sescam-analytics` (C10) | `v1.2.0`<br><sub>~~`v0.1.0`~~</sub> | **Low** | Late Construction | 4 |

#### 5.2.1 Detailed Physician Use Case Diagrams

* **`UC-PHY-01`: Order and Prescribe Diagnostic Procedure** (Issue [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19))  
  *Actor:* Physician • *Module:* `sescam-orders` • *Realizes:* `FR-PHY-01`, `FR-PHY-02`, `FR-PHY-03`, `FR-PHY-04`, `FR-PHY-06`  
  *UML Relationships:* `«include»` Verify Safety Restrictions & Patient Contraindications  
  *Description:* Clinical ordering of imaging procedures with protocol selection, justification, and mandatory contraindication screening.
  <div align="center">
    <img width="720" alt="uc-phy-01" src="https://github.com/user-attachments/assets/b8ee27fc-52b9-434f-954e-e0c380151788" />
  </div>

* **`UC-PHY-02`: Order Periodic Follow-up Surveillance Procedure** (Issue [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20))  
  *Actor:* Physician • *Module:* `sescam-orders` • *Realizes:* `FR-PHY-07`, `FR-PHY-08`, `FR-PHY-09`  
  *Description:* Automation of recurring surveillance schedules for oncological and chronic follow-up according to clinical guidelines.
  <div align="center">
    <img width="780" alt="uc-phy-02" src="https://github.com/user-attachments/assets/cbfd6e1a-700e-4c56-94e5-15beb9d9a61b" />
  </div>

* **`UC-PHY-03`: Manage Orders and Consult Clinical Execution Schedules** (Issue [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21))  
  *Actor:* Physician • *Module:* `sescam-orders` • *Realizes:* `FR-PHY-05`, `FR-PHY-10`, `FR-PHY-11`, `FR-PHY-12`  
  *Description:* Order lifecycle tracking, status consultation, cancellation/modification prior to execution, and room execution timeline monitoring.
  <div align="center">
    <img width="650" alt="uc-phy-03" src="https://github.com/user-attachments/assets/14025b23-a763-4894-8ee1-ff2eb7a763fc" />
  </div>

* **`UC-PHY-04`: Author, Edit, and Review Diagnostic Reports and Medical Images** (Issue [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22))  
  *Actor:* Physician / Radiologist • *Module:* `sescam-diagnostics` • *Realizes:* `FR-PHY-13`, `FR-PHY-14`, `FR-PHY-15`, `FR-PHY-16`, `FR-PHY-17`  
  *UML Relationships:* `«extend»` Acknowledge Critical Alert (when emergency findings are detected)  
  *Description:* Structured radiological reporting, PACS DICOM image manipulation, electronic signature ratification, and critical finding alerts.
  <div align="center">
    <img width="800" alt="uc-phy-04" src="https://github.com/user-attachments/assets/c2a7dc86-32a6-46e3-b885-0859b29a6767" />
  </div>

* **`UC-PHY-05`: Log Procedure Execution Details and Clinical/Operational Incidents** (Issue [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23))  
  *Actor:* Physician / Radiologist / Technician • *Module:* `sescam-diagnostics` • *Realizes:* `FR-PHY-18`, `FR-PHY-19`, `FR-PHY-20`, `FR-PHY-21`, `FR-PHY-22`  
  *Description:* Recording technical procedure execution parameters, radiation dose (DLP / CTDIvol), contrast agent lot, and adverse intra-procedure incidents.
  <div align="center">
    <img width="700" alt="uc-phy-05" src="https://github.com/user-attachments/assets/76be7989-cf2f-442d-9da7-9e55ad2008a6" />
  </div>

* **`UC-PHY-06`: Consult Operational Metrics on Orders** (Issue [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24))  
  *Actor:* Physician / Department Head • *Module:* `sescam-analytics` • *Realizes:* `FR-PHY-23`  
  *Description:* Operational dashboards detailing order turnaround times, examination demand volume, and protocol compliance metrics.
  <div align="center">
    <img width="580" alt="uc-phy-06" src="https://github.com/user-attachments/assets/76e3abee-3552-4a87-8bf0-92f24f288740" />
  </div>

---

### 5.3 Administrative / Admissions

The Admissions and Administrative subsystem orchestrates master patient demographic reconciliation, equipment room agendas, clinical waitlist triage, daily modality worklists (MWL), and slot booking.

#### 5.3.0 Global Admissions Use Case Diagram

<div align="center">
  <img width="750" alt="aad-usecases" src="https://github.com/user-attachments/assets/c54126d6-e5ab-40f0-919f-bf0cc7c7e601" />
  <p><em>Figure 5.3: Global UML Use Case Diagram for the Admissions Subsystem.</em></p>
</div>

> **[DEPRECATED] values (struck through in the Maven Module and Version columns):** module and version planned until 18/11/2026. *Reason:* on 18/11 the team approved ten domain modules (patients and schedules left `sescam-admissions`, ADR-014) and a new versioning rule (a domain module gets `v1.0.0` with its first use case, ADR-016). See [PLAN18-11.md](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/PLAN18-11.md) §5.

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase | Iteration |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :---: |
| `UC-AAD-01` | [#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84) | Manage Patient | `sescam-patients` (C6)<br><sub>~~`sescam-admissions`~~</sub> | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **High** | Elaboration | 1 |
| `UC-AAD-02` | [#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85) | Manage Schedules | `sescam-schedules` (C3)<br><sub>~~`sescam-admissions`~~</sub> | `v1.0.0`<br><sub>~~`v0.2.0`~~</sub> | **High** | Elaboration | 2 |
| `UC-AAD-03` | [#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86) | Manage Waitlist and Priority | `sescam-admissions` (C5) | `v1.2.0`<br><sub>~~`v0.5.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-AAD-04` | [#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87) | Manage Daily Worklist | `sescam-admissions` (C5) | `v1.3.0`<br><sub>~~`v0.6.0`~~</sub> | **Medium** | Construction | 3 |
| `UC-AAD-05` | [#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88) | Book Requested Examination | `sescam-admissions` (C5) | `v1.0.0`<br><sub>~~`v0.3.0`~~</sub> | **High** | Elaboration | 2 |
| `UC-AAD-06` | [#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89) | Generate Operational Reports | `sescam-analytics` (C10) | `v1.0.0`<br><sub>~~`v0.2.0`~~</sub> | **Low** | Late Construction | 4 |

#### 5.3.1 Detailed Admissions Use Case Diagrams

* **`UC-AAD-01`: Manage Patient** (Issue [#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84))  
  *Actor:* Administrative Staff • *Module:* `sescam-admissions` • *Realizes:* `FR-AAD-01`, `FR-AAD-02`, `FR-AAD-03`, `FR-AAD-04`  
  *Description:* Demographic registration, healthcare card validation, SIP reconciliation, and synchronization with central hospital EHR.
  <div align="center">
    <img width="650" alt="uc-aad-01" src="https://github.com/user-attachments/assets/21424b13-d03b-49b9-be64-a6437837c4f6" />
  </div>

* **`UC-AAD-02`: Manage Schedules** (Issue [#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85))  
  *Actor:* Administrative Staff • *Module:* `sescam-admissions` • *Realizes:* `FR-AAD-05`, `FR-AAD-06`, `FR-AAD-07`, `FR-AAD-08`  
  *Description:* Modality calendar configuration, technician shift assignments, room operational capacity, and maintenance downtime reservation.
  <div align="center">
    <img width="700" alt="uc-aad-02" src="https://github.com/user-attachments/assets/2ee77042-d220-4f10-a0fa-1486d67a90ce" />
  </div>

* **`UC-AAD-03`: Manage Waitlist and Priority** (Issue [#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86))  
  *Actor:* Administrative Staff • *Module:* `sescam-admissions` • *Realizes:* `FR-AAD-09`, `FR-AAD-10`, `FR-AAD-11`  
  *Description:* Administration of pending prescription queues, dynamic priority scoring, and clinical urgency slot reassignment.
  <div align="center">
    <img width="600" alt="uc-aad-03" src="https://github.com/user-attachments/assets/87aef755-33fe-4e59-9886-72d2a17a5c95" />
  </div>

* **`UC-AAD-04`: Manage Daily Worklist** (Issue [#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87))  
  *Actor:* Administrative Staff / Receptionist • *Module:* `sescam-admissions` • *Realizes:* `FR-AAD-12`, `FR-AAD-13`, `FR-AAD-14`  
  *Description:* Daily modality worklist tracking, patient reception check-in, waiting room queue status, and transit logging across scanning suites.
  <div align="center">
    <img width="600" alt="uc-aad-04" src="https://github.com/user-attachments/assets/6e0a42ea-12a3-4835-a158-e91143d81c0e" />
  </div>

* **`UC-AAD-05`: Book Requested Examination** (Issue [#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88))  
  *Actor:* Administrative Staff • *Module:* `sescam-admissions` • *Realizes:* `FR-AAD-15`, `FR-AAD-16`, `FR-AAD-17`  
  *Description:* Slot allocation execution, appointment reservation, preparation instructions verification, and confirmation dispatch.
  <div align="center">
    <img width="720" alt="uc-aad-05" src="https://github.com/user-attachments/assets/7019f0fe-6cb6-460a-a890-f6c25f6e6421" />
  </div>

* **`UC-AAD-06`: Generate Operational Reports** (Issue [#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89))  
  *Actor:* Administrative Staff • *Module:* `sescam-analytics` • *Realizes:* `FR-AAD-18`  
  *Description:* Administrative statistics on patient attendance, absenteeism rates (no-shows), room occupancy, and wait time averages.
  <div align="center">
    <img width="550" alt="uc-aad-06" src="https://github.com/user-attachments/assets/5280fe1b-9b52-489d-bcd8-2b95e80d6892" />
  </div>

---

### 5.4 System Administrators

The System Administrator subsystem enforces enterprise security policies, catalog and system configuration, immutable audit trails, and external healthcare interoperability connectors (DICOM, HL7, FHIR).

#### 5.4.0 Global Administrator Use Case Diagram

<div align="center">
  <img width="750" alt="adm-usecases" src="https://github.com/user-attachments/assets/9111e0bd-231e-44b8-9c0c-876d58cdfbb1" />
  <p><em>Figure 5.4: Global UML Use Case Diagram for the System Administrator Subsystem.</em></p>
</div>

> **[DEPRECATED] values (struck through in the Maven Module and Version columns):** module and version planned until 18/11/2026. *Reason:* on 18/11 the team approved ten domain modules (patients and schedules left `sescam-admissions`, ADR-014) and a new versioning rule (a domain module gets `v1.0.0` with its first use case, ADR-016). See [PLAN18-11.md](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/PLAN18-11.md) §5.

| UC Identifier | GitHub Issue | Title | Maven Module | Version | Priority (ISO 29148) | Phase | Iteration |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :---: |
| `UC-ADM-01` | [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44) | Manage System Configurations & Parameters | `sescam-catalogue` (C2) | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **High** | Elaboration | 1 |
| `UC-ADM-02` | [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50) | Manage User Roles & Access Control | `sescam-security` (C1) | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **High** | Elaboration | 1 |
| `UC-ADM-03` | [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54) | Audit & Compliance Management | `sescam-security` (C1) | `v1.1.0`<br><sub>~~`v0.2.0`~~</sub> | **High** | Elaboration | 1 |
| `UC-ADM-04` | [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59) | Manage External Integrations & Interoperability | `sescam-integration` (C9) | `v1.0.0`<br><sub>~~`v0.1.0`~~</sub> | **High** | Elaboration | 1 |
| `UC-ADM-05` | [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65) | Generate Statistics & Usage Analytics | `sescam-analytics` (C10) | `v1.1.0`<br><sub>~~`v0.3.0`~~</sub> | **Low** | Late Construction | 4 |

#### 5.4.1 Detailed Administrator Use Case Diagrams

* **`UC-ADM-01`: Manage System Configurations & Parameters** (Issue [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44))  
  *Actor:* System Administrator • *Module:* `sescam-catalogue` • *Realizes:* `FR-ADM-01`, `FR-ADM-02`, `FR-ADM-03`, `FR-ADM-04`, `FR-ADM-05`, `FR-ADM-06`  
  *Description:* Maintenance of imaging modality parameters, radiological examination catalogs, standard protocol definitions, and global system timeouts.
  <div align="center">
    <img width="600" alt="uc-adm-01" src="https://github.com/user-attachments/assets/378f628a-648d-4ff6-a583-28e408dea884" />
  </div>

* **`UC-ADM-02`: Manage User Roles & Access Control** (Issue [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50))  
  *Actor:* System Administrator • *Module:* `sescam-security` • *Realizes:* `FR-ADM-07`, `FR-ADM-08`, `FR-ADM-09`, `FR-ADM-10`  
  *Description:* Role-Based Access Control (RBAC) governance, user account provisioning, authentication policy enforcement, and permission matrices.
  <div align="center">
    <img width="600" alt="uc-adm-02" src="https://github.com/user-attachments/assets/0cdb1fd5-87e6-4cf7-b556-435307fe13ea" />
  </div>

* **`UC-ADM-03`: Audit & Compliance Management** (Issue [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54))  
  *Actor:* System Administrator • *Module:* `sescam-security` • *Realizes:* `FR-ADM-11`, `FR-ADM-12`, `FR-ADM-13`  
  *Description:* Cryptographically signed immutable audit logs, clinical record access tracing, digital signature verification, and GDPR compliance validation.
  <div align="center">
    <img width="600" alt="uc-adm-03" src="https://github.com/user-attachments/assets/842f5552-961f-48fc-b8c6-e6610cf34f39" />
  </div>

* **`UC-ADM-04`: Manage External Integrations & Interoperability** (Issue [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59))  
  *Actor:* System Administrator • *Module:* `sescam-integration` • *Realizes:* `FR-ADM-14`, `FR-ADM-15`, `FR-ADM-16`, `FR-ADM-17`  
  *Description:* Configuration and monitoring of external hospital EHR gateways, PACS DICOM endpoints, and regional billing/lab interfaces.
  <div align="center">
    <img width="580" alt="uc-adm-04" src="https://github.com/user-attachments/assets/fee624e4-ef67-44b4-8a4f-88cbcefa7ba5" />
  </div>

* **`UC-ADM-05`: Generate Statistics & Usage Analytics** (Issue [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65))  
  *Actor:* System Administrator • *Module:* `sescam-analytics` • *Realizes:* `FR-ADM-18`  
  *Description:* Infrastructure monitoring dashboards, API invocation latency metrics, database pool health, and storage growth forecasting.
  <div align="center">
    <img width="600" alt="uc-adm-05" src="https://github.com/user-attachments/assets/b40c32f4-306d-4286-95c4-57ac854f742a" />
  </div>


* **[UML Diagrams (Repository)](https://github.com/paticama/ISO26-ISO2-A1.01/tree/develop/docs/diagrams):** Version-controlled catalog of PlantUML sources (`.puml`) and rendered PNG images for Use Cases, Domain Classes, and Communication Diagrams.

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
> Outdated: shows the previous dependencies; to be regenerated.
<p align="center">
  <sub><b>Figure 5.1:</b> Global Use Case Dependency and Execution Precedence Graph (Levels 0 through 11). Solid lines denote explicit document dependencies; dashed lines denote architectural service inferences; red connectors identify resolved circular dependencies.</sub>
</p>

### Architectural Insights of the Dependency Graph:
1. **Foundation Level (Levels 0–2):** `ADM-02` (Roles & Access Control) and `ADM-01` (System Configurations) act as the foundational dependency root for the entire system; no clinical or administrative workflow can execute without security scopes and catalog parameters.
2. **Clinical Order Precedence (Levels 3–6):** A patient cannot have an imaging appointment booked (`AAD-05`) or a waitlist ticket created (`AAD-03`) without an active, certified diagnostic order prescribed by a physician (`PHY-01`).
3. **Execution & Reporting Pipeline (Levels 7–10):** Procedure execution data is recorded in `PHY-05` for a procedure booked via `AAD-05`; diagnostic reporting (`PHY-04`) depends on that data. In turn, patient report availability notifications (`PAT-03`) and historical record consultations (`PAT-02`) depend on finalized report signatures.
4. **Resolution of Circular Dependencies:** Red connectors (e.g., between schedule availability `AAD-02`, booking `AAD-05`, and order management `PHY-03`) are decoupled via asynchronous status flags and event-driven notifications to prevent deadlock in transaction boundaries.

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>
