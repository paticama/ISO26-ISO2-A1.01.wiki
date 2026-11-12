# Project Planification & Iteration Schedule

This document outlines the operational roadmap, lifecycle iterations, and effort estimation model for team **ISO26-ISO2-A1.01**, adhering to the **Unified Software Development Process (UP)** and agile principles with a one-week iteration cadence.

---

## 1. Project Timeframe & Capacity Model

In accordance with official academic deadlines and ratified meeting agreements:
- **Project Kick-off Date:** **October 13, 2026** (Date of official Meeting #1).
- **Final Project Delivery Deadline:** **December 14, 2026** (Strict final deliverable submission).
- **Total Project Horizon:** **9 calendar weeks** (63 days).
- **Engineering Team:** 6 software engineers.
- **Weekly Dedication Baseline:** ~7 hours per member per week ($\approx 42\text{ person-hours/week}$ team-wide).
- **Total Project Effort Budget:** $9\text{ weeks} \times 42\text{ person-hours/week} = \mathbf{378\text{ person-hours}}$.
- **Development Cadence:** Iterations 0–N, with four one-week development iterations (Iterations 1–4).
- **Macro Use Case Heuristic:** Restructured into **5 to 7 Macro Use Cases per actor** to ensure balanced, realistic implementation feasibility across iterations.

---

## 2. Unified Process Lifecycle Roadmap (9-Week Horizon)

```mermaid
flowchart LR
    subgraph Inception ["1. Inception Phase<br/>(Iteration 0: Oct 13 – Nov 13)"]
        I1["Project Kick-off & Toolchain"] --> I2["77 FRs Elicitation (4 Roles)"] --> I3["ADR Baseline & Git Flow Setup"]
    end

    subgraph Elaboration ["2. Elaboration Phase<br/>(Iterations 1–2: Nov 14 – Nov 27)"]
        E1["Macro UC Restructuring (5–7/role)"] --> E2["Multi-Module Maven pom.xml"] --> E3["Architectural Prototype (High-Prio UCs)"]
    end

    subgraph Construction ["3. Construction Phase<br/>(Iterations 3–4: Nov 28 – Dec 11)"]
        C1["Subsystems Implementation"] --> C2["Automated Testing (>80% cov)"] --> C3["Traceability & Integration Audit"] --> C4["Iteration 4: Late Construction"]
    end
    subgraph Transition ["4. Transition & Closure<br/>(Iteration N: Dec 12 – Dec 14)"]
        T1["System Packaging & Smoke Tests"] --> T2["Wiki & Deliverables Review"] --> T3["FINAL DELIVERY<br/>(December 14, 2026)"]
    end

    Inception --> Elaboration --> Construction --> Transition
```

### Phase Breakdown

1. **Inception Phase (Iteration 0: October 13 – November 13, 2026):**
   - Formal kick-off, team charter, and toolchain adoption (Java SE, Maven, VS Code, GitHub Copilot).
   - Domain exploration and elicitation of 77 initial functional requirements across all four roles (Patient, Physician, Admissions/Administrative, System Administrator).
   - Architectural guardrails established in `DECISIONS.md`, Git Flow branching conventions, and GitHub Wiki baseline.

2. **Elaboration Phase (Iterations 1–2: November 14 – November 27, 2026):**
   - Realizes 11 use cases: `UC-PAT-01`, `UC-PHY-01`, `UC-PHY-04`, `UC-PHY-05`, `UC-AAD-01`, `UC-AAD-02`, `UC-AAD-05`, `UC-ADM-01`, `UC-ADM-02`, `UC-ADM-03`, and `UC-ADM-04`.
   - Establishes the architectural boundaries, including the audit log written by diagnostic reports and order changes from Elaboration onwards (NFR-11), and the procedure execution data on which diagnostic reporting depends.
   - Sets up and verifies the root multi-module `pom.xml` build architecture. Use cases use Semantic Versioning initial-development versions (`0.y.z`); within each module the minor version follows delivery order.

3. **Construction Phase (Iterations 3–4: November 28 – December 11, 2026):**
   - Two one-week construction iterations (Iterations 3 and 4) covering the core business logic and service layers:
     - Order entry, scheduling worklists, diagnostic report authoring, PACS viewer integration, patient appointment portal, audit logging, and external EHR adapters.
   - Iteration 4 is the final, late Construction iteration; it is not a separate UP phase.
   - Comprehensive automated unit and integration testing suite using JUnit 5 and Mockito, targeting $>80\%$ line coverage.

4. **Transition Phase (Iteration N: December 12 – December 14, 2026):**
   - Final end-to-end integration and smoke verification across all modules.
   - Project packaging, documentation freeze, and Wiki baseline audit.
   - Team reflective self-assessment evaluation using the Emotions Wheel.
   - **Final Project Submission on December 14, 2026**.

---

## 3. Iteration-by-Iteration Execution Schedule

| Iteration | Calendar Dates | UP Phase | Planned Use Cases / Activities |
| :---: | :---: | :---: | :--- |
| **0** | 13/10–13/11 | Inception | Requirements, use cases, baseline architecture, SCM and SQA |
| **1** | 14/11–20/11 | Elaboration | `UC-ADM-01`, `UC-ADM-02`, `UC-ADM-03`, `UC-ADM-04`, `UC-AAD-01` |
| **2** | 21/11–27/11 | Elaboration | `UC-PHY-01` and `UC-AAD-02` → `UC-AAD-05` → `UC-PHY-05` → `UC-PHY-04`; `UC-PAT-01` |
| **3** | 28/11–04/12 | Construction | `UC-AAD-03`, `UC-AAD-04`, `UC-PHY-03`, `UC-PAT-02`, `UC-PAT-03`, `UC-PHY-02`, `UC-PAT-05` |
| **4** | 05/12–11/12 | Construction (late) | `UC-PAT-06`, `UC-PAT-04`, `UC-PHY-06`, `UC-AAD-06`, `UC-ADM-05` |
| **N** | 12/12–14/12 | Transition | Integration, integration testing, deployment packaging, user manual |

Arrows indicate required order within an iteration; use cases listed without arrows may proceed in parallel.

---

## 4. RADIT Effort Estimation Model

Every iteration addresses all disciplines of the **RADIT** engineering lifecycle:
- **Requirements (R):** Invariant definition, acceptance criteria, and traceability mapping.
- **Analysis & Architecture (A):** Domain entity modeling, state machine diagrams, and interaction flows.
- **Design (D):** Service interfaces, DTO definitions, and modular dependency design.
- **Implementation (I):** Java SE clean code, Maven multi-module structure, and user interfaces.
- **Testing (T):** Automated unit testing (JUnit 5 + Mockito) and integration test suites.

### Effort Breakdown for Core Macro Use Cases

| Use Case Identifier | Module | Hours without AI | Hours with AI | Hours with AI + 25% |
| :--- | :--- | :---: | :---: | :---: |
| **`UC-ADM-01`** | `sescam-catalogue` | 8 h | 4 h | 5 h |
| **`UC-ADM-02`** | `sescam-security` | 10 h | 5 h | 6.25 h |
| **`UC-ADM-03`** | `sescam-security` | 10 h | 5 h | 6.25 h |
| **`UC-ADM-04`** | `sescam-integration` | 12 h | 6 h | 7.5 h |
| **`UC-AAD-01`** | `sescam-admissions` | 8 h | 4 h | 5 h |
| **`UC-PHY-01`** | `sescam-orders` | 8 h | 3 h | 3.75 h |
| **`UC-AAD-02`** | `sescam-admissions` | 12 h | 6 h | 7.5 h |
| **`UC-AAD-05`** | `sescam-admissions` | 12 h | 6 h | 7.5 h |
| **`UC-PHY-05`** | `sescam-diagnostics` | 5 h | 2 h | 2.5 h |
| **`UC-PHY-04`** | `sescam-diagnostics` | 10 h | 4 h | 5 h |
| **`UC-PAT-01`** | `sescam-admissions` | 14 h | 8 h | 10 h |
| **`UC-AAD-03`** | `sescam-admissions` | 10 h | 5 h | 6.25 h |
| **`UC-AAD-04`** | `sescam-admissions` | 10 h | 5 h | 6.25 h |
| **`UC-PHY-03`** | `sescam-orders` | 6 h | 2.5 h | 3.13 h |
| **`UC-PAT-02`** | `sescam-diagnostics` | 8 h | 4.5 h | 5.63 h |
| **`UC-PAT-03`** | `sescam-communication` | 12 h | 7 h | 8.75 h |
| **`UC-PHY-02`** | `sescam-orders` | 6 h | 2.5 h | 3.13 h |
| **`UC-PAT-05`** | `sescam-communication` | 5 h | 3 h | 3.75 h |
| **`UC-PAT-06`** | `sescam-communication` | 6 h | 3.5 h | 4.38 h |
| **`UC-PAT-04`** | `sescam-orders` | 6 h | 3.5 h | 4.38 h |
| **`UC-PHY-06`** | `sescam-analytics` | 6 h | 2 h | 2.5 h |
| **`UC-AAD-06`** | `sescam-analytics` | 10 h | 5 h | 6.25 h |
| **`UC-ADM-05`** | `sescam-analytics` | 10 h | 5 h | 6.25 h |
| **Total** |  | **204 h** | **101.5 h** | **126.88 h** |

### Cost Estimate

**Hourly rate:** 12.5 €/h (Iteration 0: 1,000 € fixed cost / 80 h recorded).

| Cost Item | With AI | Without AI |
| :--- | :---: | :---: |
| Iteration 0 | 1,000 € (fixed) | 1,000 € (fixed) |
| Iterations 1–4 | 1,586 € (126.88 h) | 2,550 € (204 h) |
| Licences | 180 € (10 € × 6 users × 3 months) | 0 € |
| Iteration N | 2,000 € (fixed) | 2,000 € (fixed) |
| **Total** | **4,766 €** | **5,550 €** |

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
| **M2: Macro Use Cases & Architectural Baseline** | 11/11/2026 | Restructuring into 5–7 Macro Use Cases per role using Semantic Versioning initial-development versions (`0.y.z`); within each module the minor version follows delivery order. Root `pom.xml` multi-module Maven setup. | **Current / In Progress** |
| **M3: Core Elaboration Prototype** | 27/11/2026 | Executable Client-Server architectural prototype for high-priority workflows (`UC-PHY-01`, `UC-AAD-01`, `UC-ADM-01`, `UC-PAT-01`). | Scheduled |
| **M4: Construction & System Integration** | 11/12/2026 | Core business logic across all modules, reporting, automated unit & integration test coverage $>80\%$. | Scheduled |
| **M5: Final Delivery & Project Closure** | **14/12/2026** | Integrated system release, documentation freeze, complete Wiki audit guide, final reflective evaluation. | Scheduled |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>