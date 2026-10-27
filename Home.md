<div align="center">
  <img width="1139" height="293" alt="Logo ESI Gris Titulo RGB@4x" src="https://github.com/user-attachments/assets/e8446fc2-3c12-49aa-aab8-77a756326522" />

  # 🏥 Comprehensive Management System for Radiodiagnostics & Medical Imaging
  ### Castilla-La Mancha Health Service (SESCAM)
  **Software Engineering II (Academic Year 2026/2027)**  
  *Superior School of Informatics (ESI) – University of Castilla-La Mancha (UCLM)*

  <p align="center">
    <a href="#wiki-navigation"><img src="https://img.shields.io/badge/Wiki-Navigation-orange?style=for-the-badge&logo=gitbook&logoColor=white" /></a>
    <a href="#meet-the-team"><img src="https://img.shields.io/badge/Team-Members-blue?style=for-the-badge&logo=github&logoColor=white" /></a>
    <a href="#tech-stack"><img src="https://img.shields.io/badge/Tech-Stack-green?style=for-the-badge&logo=java&logoColor=white" /></a>
    <a href="https://github.com/paticama/ISO26-ISO2-A1.01"><img src="https://img.shields.io/badge/Code-Repository-black?style=for-the-badge&logo=github" /></a>
  </p>
</div>

---

## 📌 Project Overview
Welcome to the official repository wiki of **Group A1.01**. We are a team of 3rd-year Computer Science and Engineering students at the Superior School of Informatics (ESI), Ciudad Real.

Our objective is to design, architect, and develop a **Comprehensive Management System for Radiodiagnostics and Medical Imaging** for **SESCAM**. The system streamlines clinical departmental workflows, centralizes radiological examination management, enables multi-modality procedure ordering, incorporates DICOM-compliant medical image visualization, and interfaces seamlessly with hospital EHR platforms using international healthcare interoperability standards.

---

## 📖 Purpose & Scope of this Wiki
In strict adherence to the course specification, this repository wiki serves as the **primary reading and evaluation guide** for our project. Here, you will find:
* **Engineering Traceability:** Rigorous mapping between Functional Requirements (FR), Use Cases (UC), GitHub Issues, and team commits.
* **Governance & Standards:** Formal minutes (*actas*) for every weekly meeting, internal code of conduct, and task delegations.
* **Unified Process (UP) Execution:** Detailed records of the iterative and incremental lifecycle across Inception, Elaboration, Construction, and Transition phases.
* **Architectural Decisions:** Binding architectural guardrails established in [`DECISIONS.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS.md) to steer AI-assisted development (GitHub Copilot).

---

<a id="meet-the-team"></a>
## 👥 Meet the Team

<div align="center">

| Member | Role / Primary Focus | Institutional Email | LinkedIn |
| :--- | :--- | :---: | :---: |
| **Patricia Camacho Rivallo** | Project Coordinator | `patricia.camacho@alu.uclm.es` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com) |
| **Åsta Emilie Bergum** | Secretary & Documentation | `AstaEmilie.Bergum@alu.uclm.es` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/åsta-emilie-bergum-485b4a3a8) |
| **Antonio Natán Fechete Carpea** | Administrator Subsystem & Mobile Lead | `antonio.fechete@alu.uclm.es` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com) |
| **Alba De La Mata Domínguez** | Patient Subsystem & Standards Lead | `alba.mata@alu.uclm.es` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com) |
| **Victoria Rodríguez Álamo** | Wiki Lead & Physician Subsystem | `victoria.rodriguez5@alu.uclm.es` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/victoriardal14/) |
| **Rafael Camilo Rubio Quintero** | Admissions Subsystem & System Vision | `Rafaelcamilo.rubio1@alu.uclm.es` | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/rafael-camilo-rubio-quintero-5b5b3b32a?utm_source=share_via&utm_content=profile&utm_medium=member_android) |

</div>

> 💡 *Note: To explore individual biographies, detailed responsibilities, and our team Code of Conduct, visit [Team-and-Roles](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Team-and-Roles).*

---

<a id="wiki-navigation"></a>
## 📂 Wiki Navigation

Navigate through the official pages of our project:

* 👥 **[Team-and-Roles](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Team-and-Roles):** Detailed team profiles, responsibilities, biographies, and internal code of conduct.
* 📅 **[Minutes-of-meetings](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Minutes-of-meetings):** Chronological log of weekly coordination sessions, ratified decisions, and task delegations.
* 📑 **[Templates](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Templates):** Reusable project templates (meeting minutes, use case specifications, and the Emotions Wheel).
* 📋 **[Requirements-and-Use-Cases](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Requirements-and-Use-Cases):** System functional requirements inventory, prioritization criteria, and formal use case specifications.
* 📈 **[Planification](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Planification):** RADIT effort estimation, project schedule, and milestone delivery calendar.
* 🏛️ **[Decisions](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Decisions):** Architectural decision records (ADRs) governing the client-server multi-module architecture.
* 🌟 **[Self-assesment-and-experience](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Self-assesment-and-experience):** Individual self-appraisals and critical reflections on engineering performance.

---

<a id="tech-stack"></a>
## 🛠️ Technologies & Toolchain

Our development ecosystem combines proven engineering technologies with modern AI-augmented developer tooling:

| Category | Technology / Tool | Version | Purpose |
| :--- | :--- | :---: | :--- |
| **Programming Language** | Java SE | OpenJDK 17 LTS / 21 LTS | Core business domain and application services |
| **Build Automation** | Apache Maven | 3.9+ | Multi-module build lifecycle and dependency management |
| **Development Environment** | Visual Studio Code | Latest stable | Primary IDE for development and agentic workflows |
| **AI Coding Assistant** | GitHub Copilot | Latest | Contract-compliant coding and boilerplate acceleration |
| **CASE Modeling** | Visual Paradigm | 18.0 | Formal UML modeling and project tracking |
| **Collaboration & Tracking** | GitHub | Cloud | Version control hosting, Issue tracking, Kanban board, and Wiki |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>