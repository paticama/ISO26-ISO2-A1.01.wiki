# Requirements and Use Cases

This section contains the official software requirements inventory, prioritization criteria, dependency guidelines, and use case specifications for the *Comprehensive Management System for Radiodiagnostics and Medical Imaging (SESCAM)*.

---

## Methodological Framework: Iterative and Incremental Development

In compliance with course guidelines and industry engineering standards, project execution follows a hybrid model combining the **Unified Software Development Process (UP)** with **Scrum agile lifecycle practices**:
* **Iterative and Incremental Lifecycle:** The system evolves through time-boxed iterations organized across formal UP phases (Inception, Elaboration, Construction, Transition).
* **Weekly Sprints:** Each development iteration corresponds to a **1-week sprint**, delivering a tested, contract-compliant vertical increment.
* **Workload Baseline:** Standard capacity is modeled at approximately **7 billable/study hours per member per week**.

---

## Requirements Prioritization Criteria (ISO/IEC/IEEE 29148)

In accordance with **ISO/IEC/IEEE 29148:2018 (Systems and Software Engineering — Life Cycle Processes — Requirements Engineering)**, all Functional Requirements (FR) and Use Cases (UC) are prioritized using three objective categories:

| Priority Level | Category | Criteria Definition & Impact | Iteration Scheduling Target |
| :---: | :--- | :--- | :---: |
| **High** | **Essential / Mandatory** | Core capabilities that must be fulfilled to satisfy contractual obligations and validate the architectural baseline. The system cannot function without these. Includes core safety constraints and fundamental workflows. | **Early Sprints** (Elaboration Phase) |
| **Medium** | **Conditional / Workflow** | Important operational features that provide high clinical value and complete end-to-end departmental workflows. Executed once the architectural foundation is stable. | **Intermediate Sprints** (Construction Phase) |
| **Low** | **Optional / Supplementary** | Supplementary capabilities, advanced analytical metrics, or optional user surveys that enhance user experience or provide administrative insights without blocking core clinical operations. | **Late Sprints** (Late Construction / Transition) |

---

## Functional Dependencies Specification Guidelines

Requirements and use cases exhibit strict technical and clinical precedence relationships:
* **Precedence Rule:** If Requirement $B$ defines a dependency on Requirement $A$ (`Dependencies: FR-A`), Requirement $A$ must be fully implemented, verified, and integrated before or in parallel with Requirement $B$.
* **Scheduling Constraint:** A Use Case cannot be allocated to a sprint preceding the sprint of its prerequisite dependencies.
* **Client–Server Scope:** Every requirement and use case explicitly delineates whether it impacts the Client presentation tier, the Server business/persistence tier, or both.

---

## Functional Requirements Inventory

### 1. Patient User Subsystem (FR-PAT)
*(Refer to the verified Patient requirements table formulated by Alba).*

### 2. Physician User Subsystem (FR-PHY)
| ID | Description | Dependencies | Priority | Subsystem |
| :--- | :--- | :---: | :---: | :---: |
| **FR-PHY-01** | The system must display the Catalogue of Examination Types with attributes (modality, duration, preparation, contrast, safety rules). | — | High | Client / Server |
| **FR-PHY-02** | The system must capture diagnostic prescription details (clinical indication, clinical justification, priority tier). | FR-PHY-01 | High | Client |
| **FR-PHY-03** | The system must validate modality safety constraints, contrast contraindications, and informed consent requirements. | FR-PHY-02 | High | Server |
| **FR-PHY-04** | The system must record and store diagnostic orders with Pending Scheduling status in the central database. | FR-PHY-03 | High | Server |
| **FR-PHY-05** | The system must forward validated orders to the Administrative / Admissions worklist for slot booking. | FR-PHY-04 | High | Server |
| **FR-PHY-06** | The system must filter and display examination types eligible for periodic follow-up surveillance. | FR-PHY-01 | Medium | Client / Server |
| **FR-PHY-07** | The system must capture surveillance protocol parameters and configure recurrence intervals (3, 6, 12 months). | FR-PHY-06 | Medium | Client / Server |
| **FR-PHY-08** | The system must automatically generate future scheduling requirements for periodic surveillance plans. | FR-PHY-07 | Medium | Server |
| **FR-PHY-09** | The system must display tracking history and fulfillment status of prescribed orders (Ordered, Scheduled, Completed, Reported, Cancelled). | — | High | Client / Server |
| **FR-PHY-10** | The system must display clinical execution calendars and modality room/equipment availability. | — | Medium | Client / Server |
| **FR-PHY-11** | The system must allow modifying clinical details or cancelling unexecuted pending orders. | FR-PHY-09 | Medium | Client / Server |
| **FR-PHY-12** | The system must query and retrieve medical images from the departmental RIS/PACS platform via DICOM protocols. | FR-PHY-09 | High | Server |
| **FR-PHY-13** | The system must render DICOM medical images within an integrated compliant medical viewer. | FR-PHY-12 | High | Client |
| **FR-PHY-14** | The system must allow authoring and editing diagnostic reports with draft saving capability. | FR-PHY-13 | High | Client / Server |
| **FR-PHY-15** | The system must validate and digitally sign finalized diagnostic reports. | FR-PHY-14 | High | Client / Server |
| **FR-PHY-16** | The system must synchronize finalized reports with the hospital EHR (HCE) via HL7/FHIR standards. | FR-PHY-15 | High | Server |
| **FR-PHY-17** | The system must trigger automated patient notifications when a diagnostic report is finalized. | FR-PHY-15 | Medium | Server |
| **FR-PHY-18** | The system must log procedure execution details (start/end times, room/equipment used, contrast lot, consent). | — | Medium | Client / Server |
| **FR-PHY-19** | The system must record clinical incidents (adverse reactions) and operational incidents (equipment failure). | FR-PHY-18 | Medium | Client / Server |
| **FR-PHY-20** | The system must calculate and display operational metrics (waiting times, resource utilization, protocol adherence). | FR-PHY-09 | Low | Server / Client |

### 3. System Administrator Subsystem (FR-ADM)
*(In progress by Antonio).*

### 4. Administrative / Admissions Subsystem (FR-AAD)
*(In progress by Rafa).*

---

## Use Case Specifications Directory

Formal use case specifications are versioned as individual markdown files in the repository under `docs/use-cases/`:

* **Physician Subsystem:**
  - `UC-PHY-01`: [Order and Prescribe Diagnostic Procedure](https://github.com/paticama/ISO26-ISO2-A1.01/blob/features/docs/use-cases/UC-PHY-01.md) (Issue #19)
  - `UC-PHY-02`: [Order Periodic Follow-up Surveillance Procedure](https://github.com/paticama/ISO26-ISO2-A1.01/blob/features/docs/use-cases/UC-PHY-02.md) (Issue #20)
  - `UC-PHY-03`: [Manage Orders and Consult Clinical Execution Schedules](https://github.com/paticama/ISO26-ISO2-A1.01/blob/features/docs/use-cases/UC-PHY-03.md) (Issue #21)
  - `UC-PHY-04`: [Author, Edit, and Review Diagnostic Reports and Medical Images](https://github.com/paticama/ISO26-ISO2-A1.01/blob/features/docs/use-cases/UC-PHY-04.md) (Issue #22)
  - `UC-PHY-05`: [Log Procedure Execution Details and Clinical/Operational Incidents](https://github.com/paticama/ISO26-ISO2-A1.01/blob/features/docs/use-cases/UC-PHY-05.md) (Issue #23)
  - `UC-PHY-06`: [Consult Operational Metrics on Orders](https://github.com/paticama/ISO26-ISO2-A1.01/blob/features/docs/use-cases/UC-PHY-06.md) (Issue #24)

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>