# Project Planification, Architecture & Quality Baseline

This document defines the official engineering roadmap, lifecycle iterations, component architecture, effort estimation model, **Software Configuration Management (SCM) Plan**, and **Software Quality Assurance (SQA) Plan** for team **ISO26-ISO2-A1.01**, adhering strictly to the **Unified Software Development Process (UP)** and academic deliverables for the **SESCAM Comprehensive Radiodiagnostics and Medical Imaging Management System**.

---

## 1. Project Timeframe, Lifecycle & Capacity Model

In accordance with official course specifications and ratified team agreements:
- **Project Horizon:** **9 calendar weeks** (October 13 – December 14, 2026).
- **Engineering Team:** 6 software engineers.
- **Weekly Capacity:** ~7 hours per member/week ($\approx \mathbf{42\text{ person-hours/week}}$ team capacity).
- **Total Project Effort Budget:** $9\text{ weeks} \times 42\text{ h/week} = \mathbf{378\text{ person-hours}}$.
- **Development Cadence:** 6 iterations following the Unified Process: Inception (Iteration 0), Elaboration (Iterations 1–2), Construction (Iterations 3–4), and Transition (Iteration N).

```mermaid
flowchart LR
    subgraph Inception ["1. Inception Phase<br/>(Iteration 0: 13/10 – 13/11)"]
        I0["Requirements & 23 Macro UCs Baseline<br/>SCM & SQA Plans Approved"]
    end

    subgraph Elaboration ["2. Elaboration Phase<br/>(Iterations 1–2: 14/11 – 27/11)"]
        E1["Iteration 1 (14/11–20/11)<br/>5 High-Risk UCs (Admin & Admissions)"] --> E2["Iteration 2 (21/11–27/11)<br/>6 Core Workflow UCs (Physician & Patient)<br/>Architectural Baseline Approved"]
    end

    subgraph Construction ["3. Construction Phase<br/>(Iterations 3–4: 28/11 – 11/12)"]
        C1["Iteration 3 (28/11–04/12)<br/>7 Standard Operational UCs"] --> C2["Iteration 4 (05/12–11/12)<br/>5 Late Construction UCs<br/>(Analytics & Surveys)"]
    end

    subgraph Transition ["4. Transition Phase<br/>(Iteration N: 12/12 – 14/12)"]
        T1["Final System Integration & Packaging<br/>Automated Testing Verification<br/>FINAL DELIVERY (14/12/2026)"]
    end

    Inception --> Elaboration --> Construction --> Transition
```

---

## 2. Iteration-by-Iteration Execution Schedule

The 23 consolidated macro use cases are realized across the 6 iterations based on their **ISO/IEC/IEEE 29148:2018 priority** (High $\rightarrow$ Elaboration; Medium $\rightarrow$ Construction; Low $\rightarrow$ Late Construction):

| Iteration | Dates | UP Phase | Planned Use Cases & Primary Focus | Deliverables & Gates |
| :---: | :---: | :---: | :--- | :--- |
| **0** | 13/10 – 13/11 | **Inception** | 77 Functional Requirements, 23 Use Cases baseline, SCM Plan, SQA Plan, initial toolchain setup. | Requirements Baseline approved; `DECISIONS.md` established. |
| **1** | 14/11 – 20/11 | **Elaboration** | `UC-ADM-01`, `UC-ADM-02`, `UC-ADM-03`, `UC-ADM-04`, `UC-AAD-01` | Foundational security, RBAC, parameter catalogue, external integration adapters, patient master index. |
| **2** | 21/11 – 27/11 | **Elaboration** | `UC-PHY-01`, `UC-AAD-02`, `UC-AAD-05`, `UC-PHY-05`, `UC-PHY-04`, `UC-PAT-01` | Core clinical workflow: prescription, scheduling, execution, DICOM reporting, patient portal. **Architectural Baseline approved**. |
| **3** | 28/11 – 04/12 | **Construction** | `UC-AAD-03`, `UC-AAD-04`, `UC-PHY-03`, `UC-PAT-02`, `UC-PAT-03`, `UC-PHY-02`, `UC-PAT-05` | Operational worklists, waitlists, periodic surveillance, patient notifications, incident reporting. |
| **4** | 05/12 – 11/12 | **Construction (Late)** | `UC-PAT-06`, `UC-PAT-04`, `UC-PHY-06`, `UC-AAD-06`, `UC-ADM-05` | Elective analytics, operational reporting, satisfaction surveys, follow-up guidelines. |
| **N** | 12/12 – 14/12 | **Transition** | Final integration into `sescam-parent`, smoke tests, user documentation, final audit. | **Product Baseline v1.0.0; Final Delivery (14/12/2026)**. |

> [!NOTE]
> The **Elaboration phase** realizes **11 use cases** (`UC-PAT-01`, `UC-PHY-01`, `UC-PHY-04`, `UC-PHY-05`, `UC-AAD-01`, `UC-AAD-02`, `UC-AAD-05`, `UC-ADM-01`, `UC-ADM-02`, `UC-ADM-03`, `UC-ADM-04`), which together exercise every critical architectural boundary: SSO authentication, client-server remoting, slot booking transactions, DICOM image viewing, EHR/PACS integrations, and the immutable audit log required by `NFR-11`.

---

## 3. Architecture & Domain Components (Maven Multi-Module)

The system follows a layered, client-server architecture implemented as a multi-module Maven project partitioned strictly by **domain areas** (rather than user actors):

| Layer | Maven Module | Architectural Responsibility |
| :--- | :--- | :--- |
| **Contracts** | `sescam-common` | Shared interfaces, DTOs, domain exceptions, and constants used by both client and server. |
| **Domain (server)** | `sescam-security` (C1) | User authentication, role definitions, access capability profiles, and immutable audit logging (`NFR-11`). |
| **Domain (server)** | `sescam-catalogue` (C2) | Examination catalogue, clinical protocols, durations, scheduling policies, triage tiers, and parameters. |
| **Domain (server)** | `sescam-schedules` (C3) | Room agendas and slots, technician shifts, equipment availability, and room/modality operating hours (to be confirmed). |
| **Domain (server)** | `sescam-admissions` (C5) | Slot booking (patient appointments), waitlist, and daily worklists. |
| **Domain (server)** | `sescam-patients` (C6) | Patient administrative master records: registration, demographic data, and clinical history records. |
| **Domain (server)** | `sescam-orders` (C4) | Medical prescription workflows, periodic follow-up surveillance plans, and order lifecycle management. |
| **Domain (server)** | `sescam-diagnostics` (C7) | Procedure execution recording, clinical incidents, DICOM image retrieval, and diagnostic reporting. |
| **Domain (server)** | `sescam-communication` (C8) | Automated patient notifications, appointment reminders, incident reports, and satisfaction surveys. |
| **Domain (server)** | `sescam-integration` (C9) | External hospital adapters: EHR (HL7 FHIR), RIS/PACS (DICOM C-FIND/WADO-RS), Patient Admission System, and SSO. |
| **Domain (server)** | `sescam-analytics` (C10) | Read-only statistical reports, throughput calculation, and operational KPI dashboards. |
| **Applications** | `sescam-server-app` | Server application bootstrap: REST API controllers, dependency injection, and database persistence. |
| **Applications** | `sescam-client-app` | Single client desktop/web application providing unified, role-based views. |

<details>
<summary><b>[DEPRECATED] Module responsibilities until 18/11 (8 domain modules)</b></summary>

*Reason:* patient records and schedules lived inside `sescam-admissions` (about a third of all hours, and a dependency cycle between orders and admissions). On 18/11 they moved to `sescam-patients` (C6) and `sescam-schedules` (C3), and room/modality schedules left catalogue. See ADR-014 in [DECISIONS18-11.md](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS18-11.md).

| Layer | Maven Module | Architectural Responsibility |
| :--- | :--- | :--- |
| **Domain (server)** | `sescam-catalogue` | Examination catalogue, room/modality schedules, clinical protocols, and scheduling policies. |
| **Domain (server)** | `sescam-admissions` | Patient administrative master records, schedules, waitlist, slot booking, and daily worklists. |

</details>

### Component Dependency Architecture

```mermaid
flowchart TB
    subgraph Applications ["Applications Layer"]
        CLIENT["sescam-client-app<br/>(Unified Role Views)"]
        SERVER["sescam-server-app<br/>(REST API & Bootstrap)"]
    end

    subgraph Contracts ["Contracts Layer"]
        COMMON["sescam-common<br/>(DTOs, Interfaces, Exceptions)"]
    end

    subgraph Domain ["Domain Layer (Server Modules)"]
        SEC["sescam-security"]
        CAT["sescam-catalogue"]
        SCH["sescam-schedules"]
        PATS["sescam-patients"]
        ADM["sescam-admissions"]
        ORD["sescam-orders"]
        DIAG["sescam-diagnostics"]
        COMM["sescam-communication"]
        INT["sescam-integration"]
        ANA["sescam-analytics"]
    end

    CLIENT -.->|API Contracts| COMMON
    SERVER -.->|API Contracts| COMMON
    CLIENT -->|HTTP/REST| SERVER

    SERVER --> ADM
    SERVER --> ORD
    SERVER --> DIAG
    SERVER --> COMM
    SERVER --> SEC
    SERVER --> CAT
    SERVER --> INT
    SERVER --> ANA
    SERVER --> SCH
    SERVER --> PATS

    ORD -->|Orders to book| ADM
    ADM -->|Booked slots| DIAG
    DIAG -->|Orders to execute| ORD
    COMM -->|Appointments| ADM
    COMM -->|Report availability| DIAG
    ORD -->|Protocols & policies| CAT
    ADM -->|Examination types| CAT
    ADM -->|Free slots| SCH
    ORD -->|Patient data| PATS
    ADM -->|Patient data| PATS

    ORD -->|Audit events| SEC
    DIAG -->|Audit events| SEC
    ADM -->|Audit events| SEC

    ORD -->|EHR sync| INT
    DIAG -->|PACS & EHR| INT
    ADM -->|Admission sync| INT
    SEC -->|SSO auth| INT

    ANA -.->|Reads operational data| DIAG
    ANA -.->|Reads order history| ORD
    ANA -.->|Reads scheduling data| ADM
    ANA -.->|Reads audit metrics| SEC
```

---

## 4. RADIT Effort Estimation & Cost Model

Effort is estimated per use case across all disciplines of the **RADIT** lifecycle (*Requirements, Analysis, Design, Implementation, Testing*), comparing baseline development without AI against GitHub Copilot-assisted development:
- To counteract AI optimism, an official **safety margin of +25%** is added to all AI-assisted implementation figures.
- Iteration 0 recorded **80 hours** of actual effort for a fixed academic cost of **1,000 €**, yielding an effective hourly rate of **12.50 €/h** (conforming to standard junior software engineering rates in Spain).

### Detailed Effort Estimation per Use Case

| Iteration | Use Case Identifier | Domain Module | Without AI (h) | With AI (h) | With AI + 25% (h) |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **1** | `UC-ADM-01` | `sescam-catalogue` | 8.00 | 4.00 | 5.00 |
| **1** | `UC-ADM-02` | `sescam-security` | 10.00 | 5.00 | 6.25 |
| **1** | `UC-ADM-03` | `sescam-security` | 10.00 | 5.00 | 6.25 |
| **1** | `UC-ADM-04` | `sescam-integration` | 12.00 | 6.00 | 7.50 |
| **1** | `UC-AAD-01` | `sescam-patients` | 8.00 | 4.00 | 5.00 |
| **1** | **Iteration 1 Subtotal** | — | **48.00** | **24.00** | **30.00** |
| **2** | `UC-PHY-01` | `sescam-orders` | 8.00 | 3.00 | 3.75 |
| **2** | `UC-AAD-02` | `sescam-schedules` | 12.00 | 6.00 | 7.50 |
| **2** | `UC-AAD-05` | `sescam-admissions` | 12.00 | 6.00 | 7.50 |
| **2** | `UC-PHY-05` | `sescam-diagnostics` | 5.00 | 2.00 | 2.50 |
| **2** | `UC-PHY-04` | `sescam-diagnostics` | 10.00 | 4.00 | 5.00 |
| **2** | `UC-PAT-01` | `sescam-admissions` | 14.00 | 8.00 | 10.00 |
| **2** | **Iteration 2 Subtotal** | — | **61.00** | **29.00** | **36.25** |
| **3** | `UC-AAD-03` | `sescam-admissions` | 10.00 | 5.00 | 6.25 |
| **3** | `UC-AAD-04` | `sescam-admissions` | 10.00 | 5.00 | 6.25 |
| **3** | `UC-PHY-03` | `sescam-orders` | 6.00 | 2.50 | 3.13 |
| **3** | `UC-PAT-02` | `sescam-diagnostics` | 8.00 | 4.50 | 5.63 |
| **3** | `UC-PAT-03` | `sescam-communication` | 12.00 | 7.00 | 8.75 |
| **3** | `UC-PHY-02` | `sescam-orders` | 6.00 | 2.50 | 3.13 |
| **3** | `UC-PAT-05` | `sescam-communication` | 5.00 | 3.00 | 3.75 |
| **3** | **Iteration 3 Subtotal** | — | **57.00** | **29.50** | **36.88** |
| **4** | `UC-PAT-06` | `sescam-communication` | 6.00 | 3.50 | 4.38 |
| **4** | `UC-PAT-04` | `sescam-orders` | 6.00 | 3.50 | 4.38 |
| **4** | `UC-PHY-06` | `sescam-analytics` | 6.00 | 2.00 | 2.50 |
| **4** | `UC-AAD-06` | `sescam-analytics` | 10.00 | 5.00 | 6.25 |
| **4** | `UC-ADM-05` | `sescam-analytics` | 10.00 | 5.00 | 6.25 |
| **4** | **Iteration 4 Subtotal** | — | **38.00** | **19.00** | **23.75** |
| **Total** | **All 23 Use Cases** | — | **204.00 h** | **101.50 h** | **126.88 h** |

### Project Budget & Economic Assessment

| Lifecycle Stage / Cost Item | Hours with AI | Cost with AI (€) | Hours without AI | Cost without AI (€) |
| :--- | :---: | :---: | :---: | :---: |
| **Iteration 0 (Inception)** | 80.00 h | 1,000.00 € (fixed) | 80.00 h | 1,000.00 € (fixed) |
| **Iterations 1–4 (Elaboration & Construction)** | 126.88 h | 1,586.00 € | 204.00 h | 2,550.00 € |
| **Iteration N (Transition & Final Delivery)** | — | 2,000.00 € (fixed) | — | 2,000.00 € (fixed) |
| **AI Tooling & Licences** (10 € × 6 engineers × 3 months) | — | 180.00 € | — | 0.00 € |
| **Total Project Budget** | **206.88 h** | **4,766.00 €** | **284.00 h** | **5,550.00 €** |

> [!TIP]
> AI-assisted development yields a **net cost saving of 784.00 € (14.1%)** and reduces active coding effort by **77.12 person-hours (37.8%)**, while preserving complete human architectural control and peer-reviewed code verification.

---

## 5. Release Calendar (Semantic Versioning 2.0.0)

All modules adhere to **Semantic Versioning (SemVer 2.0.0)**. Since 18/11 (`PLAN18-11.md` §5), every use case raises the version of one domain module: `v1.0.0` with its first use case, then one minor version per use case. `sescam-parent`, `sescam-common`, `sescam-server-app` and `sescam-client-app` go up once per iteration (`v0.1.0` … `v0.4.0`) and reach `v1.0.0` at the final release:

| Domain Module | Iteration 1 (20/11) | Iteration 2 (27/11) | Iteration 3 (04/12) | Iteration 4 (11/12) | Transition (12/12 – 13/12)⁶ ⁷ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `sescam-security` (C1) | `v1.1.0` (`ADM-02`, `ADM-03`) | — | — | — | ~~`v1.2.0`~~ `v1.2.1` (#181, #182, #184)⁶ ⁷ |
| `sescam-catalogue` (C2) | `v1.0.0` (`ADM-01`) | — | — | `v1.0.1` (`PAT-04`)⁵ | `v1.1.0` (#252)⁶ |
| `sescam-schedules` (C3) | — | `v1.0.0` (`AAD-02`) | — | — | `v1.1.0` (#252)⁶ |
| `sescam-orders` (C4) | — | ~~`v1.0.0`~~ ~~`v1.0.2`~~ `v1.0.3` (`PHY-01`)¹ | ~~`v1.2.0`~~ `v1.2.1` (`PHY-02`, `PHY-03`)⁴ | `v1.3.0` (`PAT-04`) | — |
| `sescam-admissions` (C5) | — | `v1.1.0` (`AAD-05`, `PAT-01`)³ | ~~`v1.3.0`~~ `v1.4.1` (`AAD-03`, `AAD-04`)⁴ | — | — |
| `sescam-patients` (C6) | `v1.0.0` (`AAD-01`) | — | — | — | — |
| `sescam-diagnostics` (C7) | — | `v1.1.0` (`PHY-05`, `PHY-04`)² | `v1.2.0` (`PAT-02`) | — | — |
| `sescam-communication` (C8) | — | — | `v1.1.0` (`PAT-03`, `PAT-05`) | `v1.2.0` (`PAT-06`) | — |
| `sescam-integration` (C9) | `v1.0.0` (`ADM-04`) | — | — | — | — |
| `sescam-analytics` (C10) | — | — | — | `v1.2.0` (`AAD-06`, `ADM-05`, `PHY-06`) | — |

¹ **[Updated 25/11]** UC-PHY-01 was delivered as `v1.0.0` (#174, #175) and then received two patches from its code review, without interface changes (SemVer): `v1.0.1` audits the order before storing it (#185) and `v1.0.2` records a compensating audit entry if storing fails (#189, closes #187). ~~`sescam-orders` ends Iteration 2 at `v1.0.2`; the minor versions of Iteration 3 and 4 do not change.~~ **[Updated 28/11]** A third patch, `v1.0.3`, requires the acknowledged constraint IDs on a safety override (#197, closes #183); it adds one field to `CreateOrderDTO` in `sescam-common` and keeps the old constructor. `sescam-orders` ends Iteration 2 at `v1.0.3`; the minor versions of Iteration 3 and 4 do not change.
² **[Updated 25/11]** UC-PHY-05 was delivered as `v1.0.0` (#176, #177) and patched to `v1.0.1` with the server points of its review (#190, part of #188). UC-PHY-04 still raises the module to `v1.1.0`.
³ **[Updated 28/11]** UC-AAD-05 was delivered as `v1.0.0` (#196, #198) and patched to `v1.0.1` with its review follow-ups and the connection with `sescam-patients` (#200, closes #199). UC-PAT-01 raised the module to `v1.1.0` (#201, #202).
⁴ **[Updated 04/12]** UC-AAD-04 raised `sescam-admissions` to `v1.3.0` (#210, #211) and UC-AAD-03 to `v1.4.0`, because its review changed C5 interfaces (#216, #217). The connection of C4, C5 and C7 (#225, It2 audit F5) added a patch to both modules: `sescam-orders` `v1.2.1` and `sescam-admissions` `v1.4.1`. See the Configuration Audit of Iteration 3 (F1).
⁵ **[Updated 11/12]** UC-PAT-04 moved the clinical guidelines into `sescam-catalogue` (#243) and raised it to `v1.0.1` (not in the plan). `sescam-analytics` `v1.0.0` (`AAD-06`) and `v1.1.0` were not tagged on their own; the Iteration 4 release tags `v1.2.0` only. UC-ADM-05 was delivered inside `v1.2.0` (#234, #244). See the Configuration Audit of Iteration 4 (F1).
⁶ **[Updated 12/12]** Final release (PR #254, `main` `57eeeb0`), done on 12/12 instead of 14/12. `sescam-parent`, `sescam-common`, `sescam-server-app` and `sescam-client-app` reach `v1.0.0`. C1 now decides every role check (#252, closes #181, #182, #184; ADR-021 still proposed), which raises `sescam-security` to `v1.2.0` and `sescam-catalogue` and `sescam-schedules` to `v1.1.0`. The other modules keep their last tag. See issue #255.
⁷ **[Updated 13/12]** The final version of `sescam-parent`, `sescam-common`, `sescam-server-app` and `sescam-client-app` is `v1.1.1`, not `v1.0.0`. `v1.0.1` (#267) fixed the build on a clean machine. `v1.1.0` (#279) released what was still only on `develop` (web client start page and layout, one Java package root, patient safety check, user manual) and raised `sescam-security` to `v1.2.1`. `v1.1.1` (#283) fixed the 400 error on wrong filter values (#281).

<details>
<summary><b>[DEPRECATED] Release calendar until 18/11 (0.x versions)</b></summary>

*Reason:* since 18/11 a domain module gets `v1.0.0` with its first use case and one minor version per later use case; patients and schedules are new modules; `sescam-common` goes up once per iteration. The old table also put every domain module at `v1.0.0` at the final release, which did not match `PLAN.md`. See ADR-016.

All modules adhere to **Semantic Versioning (SemVer 2.0.0)**. During initial development (`0.y.z`), the minor version increments once for each delivered use case, culminating in `v1.0.0` at final release:

| Domain Module | Iteration 1 (20/11) | Iteration 2 (27/11) | Iteration 3 (04/12) | Iteration 4 (11/12) | Final Release (14/12) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `sescam-security` | `v0.2.0` (`ADM-02`, `ADM-03`) | — | — | — | `v1.0.0` |
| `sescam-catalogue` | `v0.1.0` (`ADM-01`) | — | — | — | `v1.0.0` |
| `sescam-integration` | `v0.1.0` (`ADM-04`) | — | — | — | `v1.0.0` |
| `sescam-admissions` | `v0.1.0` (`AAD-01`) | `v0.4.0` (`AAD-02`, `AAD-05`, `PAT-01`) | `v0.6.0` (`AAD-03`, `AAD-04`) | — | `v1.0.0` |
| `sescam-orders` | — | `v0.1.0` (`PHY-01`) | `v0.3.0` (`PHY-03`, `PHY-02`) | `v0.4.0` (`PAT-04`) | `v1.0.0` |
| `sescam-diagnostics` | — | `v0.2.0` (`PHY-05`, `PHY-04`) | `v0.3.0` (`PAT-02`) | — | `v1.0.0` |
| `sescam-communication` | — | — | `v0.2.0` (`PAT-03`, `PAT-05`) | `v0.3.0` (`PAT-06`) | `v1.0.0` |
| `sescam-analytics` | — | — | — | `v0.3.0` (`PHY-06`, `AAD-06`, `ADM-05`) | `v1.0.0` |

</details>

---

## 6. Software Configuration Management (SCM) Plan

### 6.1 Purpose & Scope
The SCM Plan defines how team ISO26-ISO2-A1.01 controls, baselines, and traces all project artifacts across the Unified Process lifecycle. It governs source code, root `pom.xml`, documentation, meeting minutes, `DECISIONS.md`, and GitHub Wiki pages.

### 6.2 Configuration Baselines
- **Requirements Baseline (Approved 13/11, End of Inception):** 77 Functional Requirements, 23 Use Cases, SCM and SQA plans.
- **Architectural Baseline (Approved 27/11, End of Elaboration):** Root `pom.xml`, `sescam-common` interfaces, 11 Elaboration use cases, and client-server communication contracts.
- **Product Baseline (Approved 14/12, Transition):** Complete integrated system release `v1.0.0`.

### 6.3 Governance Roles & Responsibilities
| Role | Assigned Member | Responsibilities |
| :--- | :--- | :--- |
| **Project Coordinator · Module Owner (common, apps)** | **Patricia Camacho Rivallo** | Planning maintenance, repository administration, milestone reviews, SCM & SQA oversight; owner of `sescam-common`, `sescam-server-app`, `sescam-client-app`. |
| **Secretary · Module Owner (C3, C6)** | **Åsta Emilie Bergum** | Meeting minutes, official decision logging, Maven skeleton; reviews PRs and tags releases of schedules and patients. |
| **Module Owner (C1, C2, C9)** | **Antonio Natán Fechete Carpea** | Reviews PRs and tags releases of security, catalogue, and integration. |
| **Module Owner (C8, C10)** | **Alba De La Mata Domínguez** | Reviews PRs and tags releases of communication and analytics. |
| **Wiki Lead · Module Owner (C4, C7)** | **Victoria Rodríguez Álamo** | Reviews PRs and tags releases of orders and diagnostics; GitHub Wiki governance. |
| **Module Owner (C5)** | **Rafael Camilo Rubio Quintero** | Reviews PRs and tags releases of admissions. |

<details>
<summary><b>[DEPRECATED] Subsystem Lead roles until 18/11</b></summary>

*Reason:* at the 18/11/2026 review the professor rejected organising the work by actor: one business entity is used by several actors, so per-actor ownership scatters it across people and modules. Work is now assigned by use case (full RADIT ownership) and each module has a module owner. See ADR-013.

| Role | Assigned Member | Responsibilities |
| :--- | :--- | :--- |
| **System Admin Lead** | **Antonio Natán Fechete Carpea** | Security, catalogue, integration modules, and mobile subsystem lead. |
| **Patient Subsystem Lead** | **Alba De La Mata Domínguez** | Patient portal workflows, communication module, and satisfaction surveys. |
| **Physician & Wiki Lead** | **Victoria Rodríguez Álamo** | Diagnostic prescription, execution, DICOM reporting, and GitHub Wiki governance. |
| **Administrative Subsystem Lead** | **Rafael Camilo Rubio Quintero** | Patient admission, scheduling calendars, waitlists, and daily clinical worklists. |

</details>

### 6.4 Git Flow Policies & SCM Procedures
- **Branching Model:** Strict Git Flow (`main`, `develop`, `feature/*`, `release/itN`, `hotfix/*`). One feature branch per use-case slice: `feature/<module>-<version>-<UC>-server|client`. Work is assigned by use case, not by actor; each member owns the full RADIT cycle of their use cases (see `PLAN18-11.md`). Direct commits to `main` and `develop` are prohibited.
- **Peer Review:** Every Pull Request requires at least one human review and approval from a non-authoring team member before merging into `develop`. AI agents are prohibited from approving PRs.
- **Traceability:** Every code commit and Pull Request must link explicitly to its parent GitHub Issue (`#19` to `#89`).

### 6.5 SCM Review Agenda
| Date | Milestone / Iteration | SCM Activity |
| :---: | :---: | :--- |
| **13/11** | End of Iteration 0 (Inception) | Requirements baseline approved (77 FRs, 23 UCs); SCM & SQA plans signed off. |
| **Weekly** | All Iterations | Change requests and merge requests evaluated in weekly team meetings. |
| **20/11** | End of Iteration 1 | Release audit for `security`, `catalogue`, `integration`, and ~~`admissions`~~ `patients` **[DEPRECATED 18/11: UC-AAD-01 moved to `sescam-patients`, ADR-014]**. Done on 25/11, see [Configuration-Audits](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Configuration-Audits). |
| **27/11** | End of Iteration 2 (Elaboration) | Architectural baseline sign-off (Root POM, `sescam-common`, 11 UCs). SCM audit. |
| **04/12** | End of Iteration 3 | Release audit for `admissions`, `orders`, `diagnostics`, and `communication`. |
| **11/12** | End of Iteration 4 (Construction) | Construction phase audit; verify line coverage and test reports across all modules. |
| **12–14/12** | Iteration N (Transition) | Final integration into `sescam-parent`. Final configuration audit. Final delivery on 14/12. |

---

## 7. Software Quality Assurance (SQA) Plan

### 7.1 Quality Philosophy: Quality by Design
Quality is engineered from the outset through non-functional requirement specification and continuous verification, following **ISO/IEC 25010:2023** (*Product Quality Model*) and evaluated under **ISO/IEC 25040**.

### 7.2 Critical Quality Characteristics & Weights
| Quality Characteristic | Justification | Traced Requirements | Model Weight |
| :--- | :--- | :--- | :---: |
| **Safety** | Radiodiagnostic errors (contraindications, incorrect contrast dosage) directly threaten human patient life. | `NFR-05` | **30%** |
| **Security** | Clinical records and diagnostic images represent highly protected medical data requiring strict RBAC and immutable audit trails. | `NFR-03`, `NFR-04`, `NFR-11`, `NFR-12` | **25%** |
| **Functional Suitability** | Complete clinical workflow adherence; all prescriptions, images, and reports must map unambiguously to the correct patient. | All 77 FRs | **20%** |
| **Compatibility (Interoperability)** | Seamless interoperability with external healthcare infrastructure using standard protocols (HL7/FHIR, DICOM, SSO). | `NFR-01`, `NFR-02` | **10%** |
| **Maintainability** | Highly modular, clean architecture adhering to SOLID principles with comprehensive automated test coverage. | `NFR-09`, `NFR-10`, `NFR-13` | **10%** |
| **Flexibility (Interaction)** | Heterogeneous client support (desktop, web viewer, and future mobile portals). | `NFR-06`, `NFR-07`, `NFR-08` | **5%** |

### 7.3 Quality Metrics & Target Thresholds
| Quality Characteristic | Quantitative Measure | Target Quality Value |
| :--- | :--- | :---: |
| **Security** | Percentage of clinical data accesses and report changes logged in audit trail | **100%** |
| **Security** | Role-Based Access Control (RBAC) enforcement across all API endpoints | **100%** |
| **Safety** | Verification of examination safety constraints and contrast contraindications | **100%** |
| **Functional Suitability** | Acceptance test pass rate across specified use cases | $\ge \mathbf{80\%}$ in-iteration; $\mathbf{100\%}$ at release |
| **Compatibility** | External adapter integration test success rate (HL7, FHIR, DICOM) | $\ge \mathbf{80\%}$ |
| **Maintainability** | Automated unit test line coverage (verified via JaCoCo / CI) | $\ge \mathbf{80\%}$ |
| **Flexibility** | Operational verification across client application platforms | **3 out of 3** (Desktop, Web, Mobile) |

### 7.4 Quality Procedures (PDCA Cycle)
- **Inspect:** Peer-review of every Pull Request by a human teammate; team review of all use cases prior to release.
- **Control:** Module owners verify that all acceptance criteria and automated tests pass before tagging releases. *[DEPRECATED: ~~module leads~~ — the per-actor lead role was replaced by module owners on 18/11, ADR-013.]*
- **Improve:** Apply the **PDCA cycle** (*Plan, Do, Check, Act*) supported by GitHub Copilot refactoring to eliminate technical debt.
- **Evaluation:** Formal quality evaluation according to **ISO/IEC 25040** executed at the conclusion of each Unified Process phase.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>
