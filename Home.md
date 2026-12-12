<div align="center">
  <img src="https://github.com/user-attachments/assets/e8446fc2-3c12-49aa-aab8-77a756326522" width="480" alt="ESI UCLM Logo" />

  # Comprehensive Management System for Radiodiagnostics and Medical Imaging
  ### Castilla-La Mancha Health Service (SESCAM)
  **Software Engineering II — Academic Year 2026/2027**  
  *Superior School of Informatics (ESI) — University of Castilla-La Mancha (UCLM)*

  <p align="center">
    <a href="#wiki-navigation"><img src="https://img.shields.io/badge/Wiki-Navigation-24292e?style=flat-square" /></a>
    <a href="#meet-the-team"><img src="https://img.shields.io/badge/Team-Members-24292e?style=flat-square" /></a>
    <a href="#testing-part"><img src="https://img.shields.io/badge/Testing-Part-24292e?style=flat-square" /></a>
    <a href="#tech-stack"><img src="https://img.shields.io/badge/Tech-Stack-24292e?style=flat-square" /></a>
    <a href="https://github.com/paticama/ISO26-ISO2-A1.01"><img src="https://img.shields.io/badge/Code-Repository-0366d6?style=flat-square&logo=github" /></a>
  </p>
</div>

---

## Project Overview
Welcome to the official repository wiki of **ISO26-ISO2-A1.01 team**. We are a team of 3rd-year Computer Science and Engineering students at the Superior School of Informatics (ESI), Ciudad Real.

Our objective is to design, architect, and develop a **Comprehensive Management System for Radiodiagnostics and Medical Imaging** for **SESCAM**. The system streamlines clinical departmental workflows, centralizes radiological examination management, enables multi-modality procedure ordering, incorporates DICOM-compliant medical image visualization, and interfaces seamlessly with hospital EHR platforms using international healthcare interoperability standards.

---

## Purpose and Scope of this Wiki
In strict adherence to the course specification, this repository wiki serves as the **primary reading and evaluation guide** for our project. It provides:
* **Engineering Traceability:** Rigorous mapping between Functional Requirements (FR), Use Cases (UC), GitHub Issues, and team commits.
* **Governance and Standards:** Formal minutes for weekly coordination sessions, internal code of conduct, and task delegations.
* **Unified Process (UP) Lifecycle:** Documentation across Inception, Elaboration, Construction, and Transition phases.
* **Architectural Decisions:** Binding architectural guardrails established in [`DECISIONS.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS.md) governing implementation and AI-assisted tooling (GitHub Copilot).

---

<a id="meet-the-team"></a>
## Meet the Team

<div align="center">

| Member | Role | Institutional Email | LinkedIn |
| :--- | :---: | :---: | :---: |
| **Patricia Camacho Rivallo** | Project Coordinator · Module owner: common, server-app, client-app | `patricia.camacho4@alu.uclm.es` | [Profile](https://www.linkedin.com/in/patricia-camacho-rivallo-7985b227a) |
| **Åsta Emilie Bergum** | Secretary · Module owner: schedules, patients | `AstaEmilie.Bergum@alu.uclm.es` | [Profile](https://www.linkedin.com/in/åsta-emilie-bergum-485b4a3a8) |
| **Antonio Natán Fechete Carpea** | Module owner: security, catalogue, integration<br><sub>~~System Administrator Subsystem Lead~~ [DEPRECATED]</sub> | `antonionatan.fechete1@alu.uclm.es` | [Profile](https://www.linkedin.com/in/antonio-natan-fechete-carpea-95b862445/) |
| **Alba de la Mata Domínguez** | Module owner: communication, analytics<br><sub>~~Patient Subsystem Lead~~ [DEPRECATED]</sub> | `alba.mata2@alu.uclm.es` | [Profile](https://www.linkedin.com/in/alba-de-la-mata-domínguez-734b592a9?utm_source=share_via&utm_content=profile&utm_medium=member_android) |
| **Victoria Rodríguez Álamo** | Wiki Lead · Module owner: orders, diagnostics<br><sub>~~Physician Subsystem Lead~~ [DEPRECATED]</sub> | `victoria.rodriguez5@alu.uclm.es` | [Profile](https://www.linkedin.com/in/victoriardal14/) |
| **Rafael Camilo Rubio Quintero** | Module owner: admissions<br><sub>~~Administrative Subsystem Lead~~ [DEPRECATED]</sub> | `Rafaelcamilo.rubio1@alu.uclm.es` | [Profile](https://www.linkedin.com/in/rafael-camilo-rubio-quintero-5b5b3b32a) |

</div>

> **[DEPRECATED] Subsystem Lead roles (struck through above).** *Reason:* at the 18/11/2026 review the professor rejected organising the work by actor. Since then work is assigned by use case (each member owns the full RADIT cycle of their use cases) and each module has a module owner. See [Team and Roles](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Team-and-Roles) and [ADR-013](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS18-11.md).

> *Note: For individual biographies, skill profiles, and our team Code of Conduct, visit [Team-and-Roles](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Team-and-Roles).*

---

<a id="wiki-navigation"></a>
## Wiki Navigation

Navigate through the official pages of our project:

* **[Team-and-Roles](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Team-and-Roles):** Team profiles, role distributions, biographies, and internal code of conduct.
* **[Minutes-of-meetings](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Minutes-of-meetings):** Chronological log of weekly coordination sessions, ratified decisions, and task delegations.
* **[Templates](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Templates):** Standardized project templates for meeting minutes, use cases, and team check-ins.
* **[Requirements-and-Use-Cases](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Requirements-and-Use-Cases):** Functional requirements inventory, prioritization criteria, and formal use case specifications.
* **[Requirements-Traceability-and-Testing-Report](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Requirements-Traceability-and-Testing-Report):** Full 23-UC / 77-FR traceability matrix (with Issue links), 13-module Surefire & JaCoCo coverage report, and complete module dependency map.
* **[Planification](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Planification):** RADIT effort estimation, project schedule, and milestone delivery calendar.
* **[Decisions](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Decisions):** Architectural decision records (ADRs) governing the client-server multi-module architecture.
* **[Configuration-Audits](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Configuration-Audits):** Configuration audit of each iteration release: versions, tags, build, findings and actions.
* **[Self-assesment-and-experience](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Self-assesment-and-experience):** Project diary, group & individual self-assessments, course evaluation, tips for future students, and weekly emotional reports.

---

<a id="testing-part"></a>
## Testing Part

In accordance with the **2nd Theoretical & Laboratory Exercise (`ET.02.00`)**, the team has developed three collaborative testing exercises in separate Maven repositories following a three-pair rotation workflow (**Step 1:** SOLID Maven implementation · **Step 2:** Test case design using Equivalence Classes, Boundary Value Analysis, Error Guessing, Pairwise/PICT, Decision & MC/DC coverage · **Step 3:** JUnit test implementation with Surefire and JaCoCo ≥ 80% coverage):

| Problem | Repository | Problem Description |
| :--- | :--- | :--- |
| **Problem 1 (`ET.02.02`)** | [**ISO2-2026-GrupoA.01-Testing-1**](https://github.com/paticama/ISO2-2026-GrupoA.01-Testing-1) | **Parking Stay Cost Calculator:** Calculates parking stay cost from entry/exit timestamps (first 30 min free, €0.05/min thereafter, €20 daily cap) with constructor validations and decoupled CLI UI. |
| **Problem 2 (`ET.02.03`)** | [**ISO2-2026-GrupoA.01-Testing-2**](https://github.com/paticama/ISO2-2026-GrupoA.01-Testing-2) | **University Scholarship Classifier:** Determines student scholarship category (*Excellence, Residence, Large Family, Inclusion*) based on GPA, family income, distance, disability degree, and siblings. |
| **Problem 3 (`ET.02.04`)** | [**ISO2-2026-GrupoA.01-Testing-3**](https://github.com/paticama/ISO2-2026-GrupoA.01-Testing-3) | **Smart Greenhouse Irrigation System:** Determines irrigation actions (*Heavy/Light/Critical Watering, Do Not Water, Emergency Drainage, Postponed*) from soil moisture, temperature, rain forecast, and time of day. |

---

<a id="tech-stack"></a>
## Technologies and Toolchain

Our development ecosystem combines enterprise engineering technologies with modern AI-augmented developer tooling:

| Category | Technology / Tool | Version | Purpose |
| :--- | :--- | :---: | :--- |
| **Programming Language** | Java SE | OpenJDK 17 LTS / 21 LTS | Core business domain and application services |
| **Build Automation** | Apache Maven | 3.9+ | Multi-module build lifecycle and dependency management |
| **Development Environment** | Visual Studio Code | Latest stable | Primary IDE for development and agentic workflows |
| **AI Coding Assistant** | GitHub Copilot | Latest | Contract-compliant coding and boilerplate acceleration |
| **CASE & UML Modeling** | PlantUML & Visual Paradigm | 2024+ / 18.0 | Diagrams-as-Code in Git via PlantUML; importable/aligned with Visual Paradigm |
| **Collaboration & Tracking** | GitHub | Cloud | Version control hosting, Issue tracking, Kanban board, and Wiki |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>