# Project Planification & Iteration Schedule

This document outlines the operational roadmap, lifecycle iterations, and effort estimation model for team **ISO26-ISO2-A1.01**, adhering to the **Unified Software Development Process (UP)** and **Scrum** (1-week sprint cadence).

---

## 1. Workload Baseline & Capacity Model

As ratified in the official team minutes:
- **Team Size:** 6 engineers.
- **Weekly Capacity:** ~7 hours per member per week ($\approx 42\text{ person-hours/week}$).
- **Development Heuristic:** $1\text{ Use Case} : 1\text{ Developer} : 1\text{ Iteration (Sprint)}$.
- **Sprint Cadence:** 1-week iterations starting after the Elaboration architectural baseline approval.

---

## 2. Unified Process Lifecycle Phases

```mermaid
timeline
    title UP Lifecycle Roadmap (ISO26-ISO2-A1.01)
    Inception Phase (Weeks 1-3) : Requirements Elicitation : Role Allocation : Git Flow Setup : ADR Establishment
    Elaboration Phase (Weeks 4-7) : Core Architectural Baseline : Multimodality Order Entry (UC-PHY-01) : Patient Management (UC-AAD-01) : System Parameters (CU01)
    Construction Phase (Weeks 8-12) : Iterative Feature Delivery : Reporting & PACS Viewer : Worklists & Surveillance : Full Test Suite Passage
    Transition Phase (Weeks 13-14) : System Validation : Pilot Deployment : User Acceptance Testing : Final Project Delivery
```

---

## 3. RADIT Effort Estimation Model

Every iteration addresses all disciplines of the **RADIT** engineering lifecycle:
- **Requirements (R):** Elicitation, invariant definition, and acceptance criteria.
- **Analysis & Architecture (A):** Domain modeling, state transitions, and sequence flows.
- **Design (D):** Service contracts, DTO definitions, and REST API route design.
- **Implementation (I):** Clean Java SE code, multi-module Maven integration, and client UI.
- **Testing (T):** Automated unit testing (JUnit 5 + Mockito) and integration verification.

### Effort Breakdown for Elaboration Baseline Use Cases

Derived from the formal specifications committed in `docs/use-cases/`:

| Use Case | Module | Baseline Effort (Manual) | AI-Augmented Effort (GitHub Copilot) | Efficiency Gain |
| :--- | :--- | :---: | :---: | :---: |
| **`UC-PHY-01`** (Prescribe Procedure) | `sescam-order-entry` | 8.0 h | 3.0 h | **62.5%** |
| **`UC-PHY-02`** (Surveillance Protocol) | `sescam-order-entry` | 7.0 h | 2.5 h | **64.3%** |
| **`UC-PHY-03`** (Order Management) | `sescam-order-entry` | 7.5 h | 3.0 h | **60.0%** |
| **`UC-PHY-04`** (Diagnostic Reporting) | `sescam-reporting` | 10.0 h | 4.0 h | **60.0%** |
| **`UC-PHY-05`** (Execution & Incidents) | `sescam-reporting` | 8.0 h | 3.0 h | **62.5%** |
| **`UC-PHY-06`** (Operational Metrics) | `sescam-analytics` | 6.0 h | 2.5 h | **58.3%** |
| **`UC-AAD-01`** (Manage Patient) | `sescam-admissions` | 37.0 h (team-wide full stack) | 14.0 h | **62.1%** |
| **`UC-AAD-02`** (Manage Schedules) | `sescam-admissions` | 32.0 h | 12.0 h | **62.5%** |
| **`UC-AAD-03`** (Waitlist & Priority) | `sescam-admissions` | 28.0 h | 11.0 h | **60.7%** |
| **`UC-AAD-04`** (Daily Worklist) | `sescam-admissions` | 30.0 h | 11.5 h | **61.6%** |
| **`UC-AAD-05`** (Book Examination) | `sescam-admissions` | 34.0 h | 13.0 h | **61.8%** |
| **`UC-AAD-06`** (Operational Reports) | `sescam-admissions` | 25.0 h | 10.0 h | **60.0%** |

> [!NOTE]
> AI-assisted development adheres strictly to **ADR-004**: GitHub Copilot accelerates boilerplate code, test scaffolding, and DTO mappings; all business logic, contracts, and safety constraints remain under 100% human review and verification.

---

## 4. Milestone Schedule

| Milestone | Target Date | Primary Deliverables | Status |
| :---: | :---: | :--- | :---: |
| **M0: Project Setup** | 21/10/2026 | Team Charter, Git Flow configuration, Wiki baseline, Multi-module Maven setup | **Completed** |
| **M1: Requirements & Use Cases** | 04/11/2026 | Functional requirements catalogue (4 subsystems), Use case specifications (`docs/use-cases/`), GitHub Issues | **Completed** |
| **M2: Architectural Prototype** | 18/11/2026 | Executable Client–Server prototype, core DTOs, CI pipeline validation | **In Progress** |
| **M3: Core Elaboration** | 02/12/2026 | Prescriptions (`UC-PHY-01`), Admissions (`UC-AAD-01`), SysAdmin parameters (`CU01`) | Scheduled |
| **M4: Construction Baseline** | 23/12/2026 | Execution reporting, DICOM viewer integration, automated test coverage $>80\%$ | Scheduled |
| **M5: Final Delivery & Transition** | 13/01/2027 | System integration, user documentation, final self-assessments | Scheduled |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>