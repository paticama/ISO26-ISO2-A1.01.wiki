# Project Planification & Iteration Schedule

This document outlines the operational roadmap, lifecycle iterations, and effort estimation model for team **ISO26-ISO2-A1.01**, adhering to the **Unified Software Development Process (UP)** and agile principles with 1-week sprint cadences.

---

## 1. Project Timeframe & Capacity Model

In accordance with official academic deadlines and ratified meeting agreements:
- **Project Kick-off Date:** **October 13, 2026** (Date of official Meeting #1).
- **Final Project Delivery Deadline:** **December 14, 2026** (Strict final deliverable submission).
- **Total Project Horizon:** **9 calendar weeks** (63 days).
- **Engineering Team:** 6 software engineers.
- **Weekly Dedication Baseline:** ~7 hours per member per week ($\approx 42\text{ person-hours/week}$ team-wide).
- **Total Project Effort Budget:** $9\text{ weeks} \times 42\text{ person-hours/week} = \mathbf{378\text{ person-hours}}$.
- **Development Cadence:** 1-week iterative Sprints (Sprints 1 through 9).
- **Macro Use Case Heuristic:** Restructured into **5 to 7 Macro Use Cases per actor** to ensure balanced, realistic implementation feasibility across sprints.

---

## 2. Unified Process Lifecycle Roadmap (9-Week Horizon)

```mermaid
flowchart LR
    subgraph Inception ["1. Inception Phase<br/>(Weeks 1–3: Oct 13 – Nov 02)"]
        I1["Project Kick-off & Toolchain"] --> I2["75 FRs Elicitation (4 Roles)"] --> I3["ADR Baseline & Git Flow Setup"]
    end

    subgraph Elaboration ["2. Elaboration Phase<br/>(Weeks 4–5: Nov 03 – Nov 16)"]
        E1["Macro UC Restructuring (5–7/role)"] --> E2["Multi-Module Maven pom.xml"] --> E3["Architectural Prototype (High-Prio UCs)"]
    end

    subgraph Construction ["3. Construction Phase<br/>(Weeks 6–8: Nov 17 – Dec 07)"]
        C1["Subsystems Implementation"] --> C2["Automated Testing (>80% cov)"] --> C3["Traceability & Integration Audit"]
    end

    subgraph Transition ["4. Transition & Closure<br/>(Week 9: Dec 08 – Dec 14)"]
        T1["System Packaging & Smoke Tests"] --> T2["Wiki & Deliverables Review"] --> T3["FINAL DELIVERY<br/>(December 14, 2026)"]
    end

    Inception --> Elaboration --> Construction --> Transition
```

### Phase Breakdown

1. **Inception Phase (Weeks 1–3: October 13 – November 02, 2026):**
   - Formal kick-off, team charter, and toolchain adoption (Java SE, Maven, VS Code, GitHub Copilot).
   - Domain exploration and elicitation of 75 initial functional requirements across all four roles (Patient, Physician, Admissions/Administrative, System Administrator).
   - Architectural guardrails established in `DECISIONS.md`, Git Flow branching conventions, and GitHub Wiki baseline.

2. **Elaboration Phase (Weeks 4–5: November 03 – November 16, 2026):**
   - Extraordinary meeting (09/11/2026) resolving the 1-to-1 mapping discrepancy; restructuring into balanced Macro Use Cases (5–7 per actor) versioned under `0.x.0`.
   - Setup and verification of root multi-module `pom.xml` build architecture.
   - Design and implementation of the executable architectural baseline addressing high-risk and high-priority use cases (`UC-PHY-01`, `UC-AAD-01`, `UC-SYS-01`, `UC-PAT-01`).

3. **Construction Phase (Weeks 6–8: November 17 – December 07, 2026):**
   - Three intensive 1-week implementation sprints covering the core business logic and service layers:
     - Order entry, scheduling worklists, diagnostic report authoring, PACS viewer integration, patient appointment portal, audit logging, and external EHR adapters.
   - Comprehensive automated unit and integration testing suite using JUnit 5 and Mockito, targeting $>80\%$ line coverage.

4. **Transition Phase (Week 9: December 08 – December 14, 2026):**
   - Final end-to-end integration and smoke verification across all modules.
   - Project packaging, documentation freeze, and Wiki baseline audit.
   - Team reflective self-assessment evaluation using the Emotions Wheel.
   - **Final Project Submission on December 14, 2026**.

---

## 3. Sprint-by-Sprint Execution Schedule

| Sprint | Calendar Dates | UP Phase | Primary Engineering Objectives & Deliverables | Milestone |
| :---: | :---: | :---: | :--- | :---: |
| **Sprint 1** | 13/10 – 19/10 | Inception | Project kick-off, team role allocation, initial toolchain evaluation, course specification review. | [**M0**](#milestone-schedule) |
| **Sprint 2** | 20/10 – 26/10 | Inception | Toolchain migration to GitHub Copilot, adoption of Alba's requirements template, Wiki presentation. | [**M0**](#milestone-schedule) |
| **Sprint 3** | 27/10 – 02/11 | Inception | Elicitation of 75 functional requirements, priority alignment (`High`/`Medium`/`Low`), Santa Tecla break. | [**M1**](#milestone-schedule) |
| **Sprint 4** | 03/11 – 09/11 | Elaboration | Extraordinary Meeting (09/11): restructuring into 5–7 Macro Use Cases per role, semantic versioning `0.x.0`. | [**M1**](#milestone-schedule) |
| **Sprint 5** | 10/11 – 16/11 | Elaboration | Root `pom.xml` multi-module Maven setup, architectural prototype, high-priority use cases baseline. | [**M2**](#milestone-schedule) |
| **Sprint 6** | 17/11 – 23/11 | Construction | Sescam order entry (`UC-PHY-01` to `03`), patient registration and scheduling (`UC-AAD-01` to `03`). | [**M3**](#milestone-schedule) |
| **Sprint 7** | 24/11 – 30/11 | Construction | Diagnostic reporting (`UC-PHY-04`/`05`), patient portal appointments (`UC-PAT-01` to `06`), sysadmin config. | [**M4**](#milestone-schedule) |
| **Sprint 8** | 01/12 – 07/12 | Construction | Operational reporting (`UC-AAD-06`, `UC-PHY-06`), external integrations (`UC-SYS-04`), automated test suite ($>80\%$). | [**M4**](#milestone-schedule) |
| **Sprint 9** | 08/12 – 14/12 | Transition | System validation, documentation freeze, final audit, **Final Project Delivery (14/12/2026)**. | [**M5**](#milestone-schedule) |

---

## 4. RADIT Effort Estimation Model

Every iteration addresses all disciplines of the **RADIT** engineering lifecycle:
- **Requirements (R):** Invariant definition, acceptance criteria, and traceability mapping.
- **Analysis & Architecture (A):** Domain entity modeling, state machine diagrams, and interaction flows.
- **Design (D):** Service interfaces, DTO definitions, and modular dependency design.
- **Implementation (I):** Java SE clean code, Maven multi-module structure, and user interfaces.
- **Testing (T):** Automated unit testing (JUnit 5 + Mockito) and integration test suites.

### Effort Breakdown for Core Macro Use Cases

| Use Case Identifier | Target Subsystem / Module | Baseline Manual Effort | AI-Augmented Effort (GitHub Copilot) | Estimated Efficiency Gain |
| :--- | :--- | :---: | :---: | :---: |
| **`UC-PHY-01`** (Prescribe Procedure) | `sescam-order-entry` | 8.0 h | 3.0 h | **62.5%** |
| **`UC-PHY-02`** (Surveillance Protocol) | `sescam-order-entry` | 7.0 h | 2.5 h | **64.3%** |
| **`UC-PHY-03`** (Order Management) | `sescam-order-entry` | 7.5 h | 3.0 h | **60.0%** |
| **`UC-PHY-04`** (Diagnostic Reporting) | `sescam-reporting` | 10.0 h | 4.0 h | **60.0%** |
| **`UC-PHY-05`** (Execution & Incidents) | `sescam-reporting` | 8.0 h | 3.0 h | **62.5%** |
| **`UC-PHY-06`** (Operational Metrics) | `sescam-analytics` | 6.0 h | 2.5 h | **58.3%** |
| **`UC-AAD-01`** (Manage Patient) | `sescam-admissions` | 37.0 h (full stack) | 14.0 h | **62.1%** |
| **`UC-AAD-02`** (Manage Schedules) | `sescam-admissions` | 32.0 h | 12.0 h | **62.5%** |
| **`UC-AAD-03`** (Waitlist & Priority) | `sescam-admissions` | 28.0 h | 11.0 h | **60.7%** |
| **`UC-AAD-04`** (Daily Worklist) | `sescam-admissions` | 30.0 h | 11.5 h | **61.6%** |
| **`UC-AAD-05`** (Book Examination) | `sescam-admissions` | 34.0 h | 13.0 h | **61.8%** |
| **`UC-AAD-06`** (Operational Reports) | `sescam-admissions` | 25.0 h | 10.0 h | **60.0%** |

> [!NOTE]
> AI-assisted development adheres strictly to **ADR-004**: GitHub Copilot accelerates boilerplate code, test scaffolding, and DTO mappings; all business logic, clinical invariants, and safety constraints remain under 100% human engineer review and verification.

---

<a id="milestone-schedule"></a>
## 5. Milestone Schedule

All project deliverables and review gates are structured to culminate on the **December 14, 2026** final deadline:

| Milestone | Target Date | Primary Deliverables & Review Criteria | Status |
| :---: | :---: | :--- | :---: |
| **M0: Project Setup & Governance** | 21/10/2026 | Team Charter, Git Flow configuration, Wiki baseline framework, Toolchain selection (`DECISIONS.md`). | **Completed** |
| **M1: Requirements & Preliminary UCs** | 04/11/2026 | Functional requirements catalogue (4 user roles), initial use case specifications, personal branches setup. | **Completed** |
| **M2: Macro Use Cases & Architectural Baseline** | 11/11/2026 | Restructuring into 5–7 Macro Use Cases per role (`0.x.0`), root `pom.xml` multi-module Maven setup. | **Current / In Progress** |
| **M3: Core Elaboration Prototype** | 20/11/2026 | Executable Client-Server architectural prototype for high-priority workflows (`UC-PHY-01`, `UC-AAD-01`, `UC-SYS-01`, `UC-PAT-01`). | Scheduled |
| **M4: Construction & System Integration** | 04/12/2026 | Core business logic across all modules, reporting, automated unit & integration test coverage $>80\%$. | Scheduled |
| **M5: Final Delivery & Project Closure** | **14/12/2026** | Integrated system release, documentation freeze, complete Wiki audit guide, final reflective evaluation. | Scheduled |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>