# Minutes of Meetings

This section contains the formal minutes for all collaborative sessions conducted by team **ISO26-ISO2-A1.01** for the SESCAM Radiodiagnostics and Medical Imaging project.

---

## Meetings Index

| # | Title / Focus | Date | Time | Location | Status |
| :-: | :--- | :---: | :---: | :---: | :---: |
| [**1**](#meeting-1-introductory--project-kick-off) | **Introductory & Project Kick-off** | 13/10/2026 | 18:30 – 19:50 | DAI Meeting Room | Closed |
| [**2**](#meeting-2-iterations-outline-and-development-plan) | **Iterations Outline & Development Plan** | 21/10/2026 | 11:30 – 12:50 | DAI Meeting Room | Closed |
| [**3**](#meeting-3-planning-of-use-cases-and-experimental-planning) | **Planning of Use Cases and Experimental Planning** | 28/10/2026 | 13:20 – 14:50 | DAI Meeting Room | Closed |
| [**4**](#meeting-4-extraordinary-meeting--requisites-and-use-cases-restructuring) | **Extraordinary Meeting: Requisites and Use Cases Restructuring** | 09/11/2026 | 09:06 – 09:50 | DAI Meeting Room | Closed |
| [**5**](#meeting-5-diagrams-and-planning) | **Diagrams and Planning** | 11/11/2026 | 10:12 – 11:00 | University (ESI) | Closed |
| **6** | *Feedback Review & Diagram Consolidation* | 18/11/2026 | 10:00 – 11:30 | DAI Meeting Room | Scheduled |

---

# Meeting #1: Introductory & Project Kick-off

### Overview
- **Date:** October 13, 2026
- **Time:** 18:30 – 19:50 (Duration: 1h 20m)
- **Location:** DAI Meeting Room
- **Objective:** General project overview, methodology definition, toolchain selection, and initial delegation of responsibilities.

---

### Attendance
| Member | Status | Initial Task Focus |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Decisions documentation (`DECISIONS.md`) |
| **Åsta Emilie Bergum** | Present | Project planning & general analysis |
| **Antonio Natán Fechete Carpea** | Present | Administrator features & Mobile subsystem lead |
| **Alba De La Mata Domínguez** | Present | Patient features, Use Case diagrams & Wiki |
| **Victoria Rodríguez Álamo** | Present | Physician features, Use Case diagrams & Wiki |
| **Rafael Camilo Rubio Quintero** | Present | Administrative / Admissions features |

- **Absences:** None.

---

### Topics Discussed
1. **Course Project Scope:** Walkthrough of the project specifications for the SESCAM Comprehensive Management System for Radiodiagnostics and Medical Imaging.
2. **Toolchain & Tech Stack Selection:** Evaluation of development environments, programming languages, and AI agent platforms.
3. **System Roles & Feature Breakdown:** Initial division of user categories (Patient, Physician, Administrative/Admissions, and System Administrator).
4. **Git Flow & Repository Governance:** Structuring branches, pull request workflow, and tracking effort/hours.
5. **Next Milestones:** Preparing the foundation for Iteration 0 (Inception phase).

---

### Ratified Decisions
* **AI Tooling:** Selected Google Gemini with Antigravity as the initial exploratory framework.
* **Core IDE:** Visual Studio Code chosen as the primary development environment.
* **Programming Language:** Java for core system development, adhering to course requirements and Maven modularization.
* **Effort & Time Tracking:** All members agreed to record all individual hours dedicated to the project for accurate RADIT effort accounting.
* **Recurring Meeting Cadence:** Fixed weekly coordination meetings established for Wednesdays at DAI.
* **Subsystem Specialization:** Antonio will lead the mobile client application module once that phase is reached.
* **Repository Architecture:** The architectural baseline and technological decisions will be tracked in `DECISIONS.md` on the `develop` branch.

---

### Action Items & Commitments (Due by 21/10/2026)
| # | Task / Deliverable | Assignee(s) | Deadline |
| :-: | :--- | :--- | :---: |
| 1 | Define Patient user features and draft functional requirements | Alba | 21/10/2026 |
| 2 | Define Physician user features and draft functional requirements | Victoria | 21/10/2026 |
| 3 | Define Administrative / Admissions personnel features | Rafa | 21/10/2026 |
| 4 | Define System Administrator features & system parameter guidelines | Antonio | 21/10/2026 |
| 5 | Author and merge initial `DECISIONS.md` into `develop` | Patricia | 21/10/2026 |
| 6 | Structure and publish the GitHub Wiki framework and Meeting #1 log | Victoria & Alba | 21/10/2026 |

---

# Meeting #2: Iterations Outline and Development Plan

### Overview
- **Date:** October 21, 2026
- **Time:** 11:30 – 12:50 (Duration: 1h 20m)
- **Location:** DAI Meeting Room
- **Objective:** Review initial requirements elicitation, define iteration outlines, establish team code of conduct, and adjust development tooling.

---

### Attendance
| Member | Status | Role / Responsibility |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Project Coordinator / Issue Management |
| **Åsta Emilie Bergum** | Present | Meeting Documentation & Agenda Lead |
| **Antonio Natán Fechete Carpea** | Present | System Administrator Requirements |
| **Alba De La Mata Domínguez** | Present | Patient Requirements & Standards Lead |
| **Victoria Rodríguez Álamo** | Present | Physician Requirements & Wiki Lead |
| **Rafael Camilo Rubio Quintero** | Present | Administrative Requirements & System Vision |

- **Absences:** None.

---

### Topics Discussed
1. **Class Feedback Review & Tooling Migration:** Reviewed feedback from the recent class. Decided to transition the team's official AI assistant from Antigravity to **GitHub Copilot**.
2. **Team Code of Conduct:** Established foundational rules for internal communication: zero tolerance for insults, speaking respectfully to each other at all times, and maintaining professional collaboration.
3. **Wiki Presentation:** Agreed to complete the team presentation on the Wiki, including professional photos and LinkedIn profile links for all members.
4. **Git Branching Conventions:** Reached agreement on the creation and naming conventions for existing and future feature branches under Git Flow.
5. **Requirements & Dependencies Structuring:** Alba presented an organized tabular layout for functional requirements, dependencies, and priority tiers. The team unanimously agreed to adopt this uniform standard across all user roles.
6. **Postponement of Iterations Outline:** Due to pending use cases for the Administrator role and the need for a unified system overview, the formal outline of iterations was postponed to next week.

---

### Ratified Decisions
* **AI Tooling Transition:** Official adoption of **GitHub Copilot** as the primary AI coding assistant for the project.
* **Weekly Emotional Monitoring:** Implementation of a weekly emotional check-in using the **Emotions Wheel** (starting session 3).
* **Requirements & Use Case Standard:** All team members must adhere to the standardized structure presented by Alba (tabular requirements with dependencies and priority levels).
* **Issue Tracking Governance:** Patricia will create and formalize GitHub Issues for all team deliverables and task allocations.
* **Updated Meeting Cadence:** Starting next week, regular meetings are rescheduled to **Wednesdays from 13:00 to 14:30** in the DAI meeting room.

---

### Acknowledgment of Errors & Corrective Actions
- **Heterogeneous Formats:** Initial use cases were drafted with different structures across members. *Corrective action:* Ratified Alba's format as the team-wide template.
- **Schedule Slippage on Admin Requirements:** Lack of Administrator use cases prevented completing the iteration plan on time. *Corrective action:* Realigned individual commitments with the coordinator and postponed iteration mapping to Meeting #3.

---

# Meeting #3: Planning of Use Cases and Experimental Planning

### Overview
- **Date:** October 28, 2026
- **Time:** 13:20 – 14:50 (Duration: 1h 30m)
- **Location:** DAI Meeting Room
- **Objective:** Review completed functional requirements, align priority conventions, plan development iterations, and delegate use case specifications.

---

### Attendance
| Member | Status | Role / Responsibility |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Project Coordinator / Non-Functional Requisites |
| **Åsta Emilie Bergum** | Present | Meeting Notes & Emotional Check-in |
| **Antonio Natán Fechete Carpea** | Present | System Administrator Subsystem |
| **Victoria Rodríguez Álamo** | Present | Physician Subsystem & Wiki Lead |
| **Rafael Camilo Rubio Quintero** | Present | Administrative Subsystem |
| **Alba De La Mata Domínguez** | Excused (Medical) | Patient Subsystem (Submitted medical note) |

---

### Agenda
1. Review of decisions and action items from prior meeting.
2. Review and feedback of completed tasks (all 4 user roles finalized).
3. Outline of development iterations and milestone calendar.
4. Discussion and delegation of the root `pom.xml` multi-module setup.
5. Q&A and team reflection.
6. Emotional report using the Emotions Wheel.

---

### Topics Discussed
1. **Feedback from Lecturer & Communication Channels:**
   - Feedback from the lecturer emphasized using official communication channels.
   - Decided to transition official written communication to Microsoft Teams.
   - Patricia will create the official Microsoft Teams group.
2. **Upcoming Calendar & Next Meeting:**
   - Due to the *Santa Tecla* festivities, no meeting will occur next week unless an emergency arises.
   - Next regular meeting scheduled for **11.11.2026 at 13:00 – 14:30** in the DAI meeting room.
3. **Estimated Workload:**
   - Theoretical project dedication is established at approximately **7 hours/week per member**.
4. **Functional Requirements Review:**
   - All members finished their requirement elicitation.
   - Evaluated the importance of including both client and server perspectives in requirements.
   - Total of 75 requirements identified across the system to be mapped to use cases.
   - Inconsistencies detected: some members did not follow the standard priority tiers (`High`, `Medium`, `Low`). Members who did not comply (Alba, Antonio, Rafa) must fix this immediately (deadline: tonight, 28.10.2026 at 23:59).
   - Patricia will author the non-functional requirements (deadline: 28.10.2026 at 23:59).
5. **Use Cases & Implementation Scope:**
   - Agreement on delegating use cases following the Wiki template.
   - Discussed realistic implementation scope: a rough initial estimate suggested around 120 use cases total (~30 use cases/week across team, ~5 per person/week).
   - Each use case will be tracked as an individual GitHub Issue.
   - Patricia and Åsta will review and verify all drafted use cases.
6. **Branch Structure & Git Flow:**
   - Individual branches for each member, branching strictly off `features`.
   - Reminder: close issues when tasks are finished and merged via Pull Request.
   - Patricia must create the corresponding issues delegated from this meeting.
7. **Emotional Report (Emotions Wheel):**
   - Conducted the weekly emotional check-in.
   - Åsta logged: *"Fearful / anxious / overwhelmed — Feeling very stressed in regards to the project as I do feel like we are very behind. It is a big project and I am already overthinking the amount of work we have to do going forward."*

---

### Ratified Decisions
* **Official Channel:** All official communications transitioned to Microsoft Teams.
* **Next Meeting:** Postponed due to Santa Tecla; next meeting on **11.11.2026 at DAI**.
* **Template Standardization:** All documentation templates must be uploaded to GitHub.
* **Branching Strategy:** Every member must create a personal branch off `features` (Deadline: 04.11.2026).
* **Priority Alignment:** Mandatory standard tiers (`High`, `Medium`, `Low`) across all requirements by 28.10.2026 at 23:59.

---

### Delegation of Tasks
| Member | Deliverable / Task | Deadline |
| :--- | :--- | :---: |
| **Patricia Camacho Rivallo** | Non-functional requirements, issue creation, personal branch | 28.10.2026 |
| **Åsta Emilie Bergum** | Meeting notes, emotional log, personal branch | 28.10.2026 |
| **Antonio Natán Fechete Carpea** | Administrator use cases & priority alignment, personal branch | 04.11.2026 |
| **Alba De La Mata Domínguez** | Patient use cases & priority alignment, personal branch | 04.11.2026 |
| **Victoria Rodríguez Álamo** | Physician use cases & Wiki updates, personal branch | 04.11.2026 |
| **Rafael Camilo Rubio Quintero** | Administrative use cases & priority alignment, personal branch | 04.11.2026 |

---

# Meeting #4: Extraordinary Meeting – Requisites and Use Cases Restructuring

### Overview
- **Date:** November 09, 2026
- **Time:** 09:06 – 09:50 (Duration: 44m)
- **Location:** DAI Meeting Room
- **Objective:** Clarify fundamental distinction between requirements and use cases, resolve scope disparities across roles, establish semantic versioning, and update meeting schedules.

---

### Attendance
| Member | Status | Role / Subsystem |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Project Coordinator |
| **Åsta Emilie Bergum** | Present | Secretary |
| **Antonio Natán Fechete Carpea** | Present | System Administrator Subsystem |
| **Alba De La Mata Domínguez** | Present | Patient Subsystem |
| **Victoria Rodríguez Álamo** | Present | Physician Subsystem & Wiki Lead |
| **Rafael Camilo Rubio Quintero** | Present | Administrative Subsystem |

- **Absences:** None (Full attendance).

---

### Agenda
1. Clarification of concepts: Functional Requirements vs. Use Cases.
2. Analysis of the scope imbalance across roles (4 use cases vs. 26 use cases).
3. Strategy for grouping functional requirements into macro use cases.
4. Semantic versioning conventions (`M.m.p` / `0.x.0`).
5. Revision of meeting schedule and Wiki member profiles.

---

### Topics Discussed
1. **Definition of Requisites vs. Use Cases:**
   - Patricia observed significant conceptual divergence among team members.
   - Clarified fundamental definitions:
     - A **Functional Requirement** defines *what* the system must do.
     - A **Use Case** captures a *continual flow of user-system events and interactions* to achieve a specific clinical or operational goal.
     - Crucial rule: **One requirement $\neq$ one use case**. A single use case normally realizes multiple requirements.
2. **Discrepancy Analysis Across Roles:**
   - Antonio had 4 macro use cases while Alba had 26 granular use cases.
   - Example discussed: Rafa has 12 requirements and can group them into ~5-6 logical macro use cases.
   - Evaluated whether to change requirements: **Requirements will stay as they are; we are not changing requirements**.
3. **Consensus on Restructuring Use Cases:**
   - Unanimous agreement to redesign use cases so there is a logical, balanced workload across all roles.
   - Target scope: **5 to 7 macro use cases per role**.
   - Deadline for completing use case revisions: **Tonight (09.11.2026) at 23:59**.
4. **Git Branching & Traceability Reminder:**
   - All use case work must be done on branches originating strictly from `features`.
   - Traceability must be maintained via GitHub Issues and PR links.
5. **Semantic Versioning Standard:**
   - Standard semantic versioning format adopted: `M.m.p` (*Major.minor.patch*).
   - For pre-release use case design and initial implementations, use minor versions: `0.x.0` (e.g., `v0.1.0`, `v0.2.0`, `v0.3.0`).
6. **Documentation & Wiki Presentation:**
   - Every team member must publish their profile on the Wiki with photo, short biography, institutional email, and LinkedIn profile.
   - Meeting notes must explicitly incorporate a dedicated section recording errors and problems discussed and fixed.
7. **Schedule Optimization:**
   - Regular weekly meeting time changed to **Wednesdays at 10:00 – 11:30** in the DAI room.
   - Next meeting confirmed for **11.11.2026 at 10:00** in DAI.

---

### Ratified Decisions
* **Requirements Frozen:** Functional requirements remain unchanged.
* **Balanced Use Case Scope:** All members will restructure their use cases into 5–7 macro use cases following the natural workflow of the actor.
* **Meeting Schedule Updated:** Regular sessions shifted to **Wednesdays, 10:00 – 11:30** in DAI. Next meeting: **11.11.2026 at 10:00**.
* **Mandatory Meeting Section:** All future meeting minutes must document *"Errors/problems discussed and fixed"*.
* **Wiki Introductions:** All 6 members must upload biography, photo, email, and LinkedIn to the Wiki.
* **Semantic Versioning:** Formatted as `M.m.p`; use case milestones tagged with minor version increments (`0.x.0`).

---

### Errors / Problems Discussed & Fixed
- **1-to-1 Mapping Fallacy (FR = UC):**
  - *Problem:* Some roles created a 1-to-1 mapping between requirements and use cases, generating an unmanageable explosion of 26 use cases in one subsystem while another role had only 4.
  - *Fix:* Clarified standard UML / IEEE software engineering methodology: use cases represent end-to-end user goals. Standardized target to 5–7 macro use cases per actor.
- **Inconsistent Versioning:**
  - *Problem:* Arbitrary version tags (`v1`, `v1.2`, `draft`, etc.) were being used across branches and issues.
  - *Fix:* Formally adopted `M.m.p` semantic versioning, mandating `0.x.0` for all use case development iterations.
- **Meeting Note Deficiencies:**
  - *Problem:* Prior meeting minutes lacked explicit tracking of retrospectives and corrective problem solving.
  - *Fix:* Added mandatory section *"Errors / problems discussed & fixed"* to all official minutes.
- **Incomplete Team Introductions:**
  - *Problem:* Member profiles on the Wiki were missing photos, contact details, and career objectives.
  - *Fix:* Established required profile template (photo, bio, institutional email, LinkedIn) to be finalized on the Wiki immediately.

---

# Meeting #5: Diagrams and Planning

### Overview
- **Date:** November 11, 2026
- **Time:** 10:12 – 11:00 (Duration: 48m)
- **Location:** University (ESI)
- **Objective:** Review prior decisions, transition from actor-named modules to domain-driven architectural modules, establish system actor model (including Time as actor), coordinate use case diagrams, and structure Plan.md and Decisions.md.

---

### Attendance
| Member | Status | Role / Subsystem |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Project Coordinator |
| **Åsta Emilie Bergum** | Present | Secretary & Meeting Documentation Lead |
| **Antonio Natán Fechete Carpea** | Present | System Administrator Subsystem |
| **Alba De La Mata Domínguez** | Present | Patient Subsystem |
| **Victoria Rodríguez Álamo** | Present | Physician Subsystem & Wiki Lead |
| **Rafael Camilo Rubio Quintero** | Present | Administrative Subsystem |

- **Absences:** None (Full attendance).

---

### Agenda
1. Review of decisions and action items from prior meeting.
2. Review and feedback of completed tasks.
3. Discussion of the system modular architecture.
4. Outline and development plan regarding use cases.
5. Design and modeling plan for project diagrams.
6. Initial discussion and analysis of system concurrencies.
7. Structure and rework of `Plan.md`.
8. Q&A and team reflection (including team building).
9. Emotional report using the Geneva Emotions Wheel.

---

### Topics Discussed
1. **Review of Work & Collaboration Etiquette:**
   - Evaluated the work and deliverables completed by all team members since the two prior sessions.
   - **PR & Merge Request Policy:** Group members were formally requested to refrain from submitting late-night merge requests and pushes (e.g., at 01:00 AM) to avoid overloading the project leader, who is responsible for verifying and approving PR integrations into `develop`.
2. **Quality Audit & Inconsistencies Fixed:**
   - All members fulfilled their assigned tasks, but minor errors and inconsistencies were identified, primarily regarding issue and branch naming conventions.
   - Corrective actions were implemented directly by the group leader and unanimously ratified by the team.
   - Priority assignments across some use cases remain pending completion.
3. **Actor Identification & Time Actor:**
   - Formalized the complete catalog of primary and secondary system actors.
   - Clarified that **Time** acts as a first-class system actor triggering scheduled tasks, periodic surveillance checks, automated reminders, and calendar timeouts.
   - Required traceability: mapping functional requirements, actor dependencies, and maintaining a consolidated change log connecting requirements with realizing use cases.
4. **Project Planification (`Plan.md`):**
   - Reviewed the structured project schedule and planning, established with AI assistance by Patricia, targeting the final delivery date of December 14, 2026.
   - `Plan.md` will be updated by Patricia to reflect current use cases and ratified sprint milestones.
5. **Architectural Rework: Domain Modules vs. Actor Modules:**
   - *Problem Identified:* The project currently names modules after actors (e.g., `sescam-patient-portal`, `sescam-administrative`), which is an architectural anti-pattern violating high cohesion.
   - *Solution Adopted:* All use cases must belong to business and domain modules. The team agreed on the following **8 official system modules**:
     1. **Audit module**
     2. **Catalog module**
     3. **Patient module**
     4. **Schedules and appointments module**
     5. **Diagnostics module**
     6. **Communication with patient module**
     7. **Analytics module**
     8. **Server and client module**
6. **Use Case Modeling & Diagramming Standards:**
   - The standardized use case specification template is being adhered to successfully.
   - Clarified UML standards and visual structure for Use Case diagrams.
   - Diagrams must be completed by all subsystem leads by **Thursday, 12.11.2026 at 12:00 (noon)**.
7. **Repository Governance & Documentation Responsibilities:**
   - `Decisions.md` will be updated by Patricia to document all approved architectural changes and meeting agreements.
   - Åsta is designated responsible for creating the official Maven documentation once the modular architecture is stabilized.
8. **Team Reflection & Team Building:**
   - Reflection and Q&A session conducted.
   - Planned an end-of-term Christmas dinner once university exams are completed.

---

### Ratified Decisions
* **Update `Plan.md`:** Patricia will update `Plan.md` with revised use case mappings and milestone deadlines.
* **Update `Decisions.md`:** Patricia will document all architectural agreements in `Decisions.md`.
* **Use Case Diagrams Deadline:** All use case diagrams must be completed by **Thursday, 12.11.2026 at 12:00**.
* **8 Domain Modules Adopted:** Formal transition from actor-based modules to 8 domain modules (Audit, Catalog, Patient, Schedules and Appointments, Diagnostics, Communication with Patient, Analytics, Server and Client).
* **PR Submission Guidelines:** No late-night pull requests; reasonable daytime review cycles mandated.

---

### Action Items & Task Delegation
| # | Task / Deliverable | Assignee(s) | Deadline |
| :-: | :--- | :--- | :---: |
| 1 | Author Use Case Diagrams for respective subsystems | Patricia, Antonio, Alba, Victoria, Rafa | 12.11.2026 (12:00) |
| 2 | Update `Decisions.md` on repository | Patricia | 12.11.2026 |
| 3 | Update and restructure `Plan.md` | Patricia | 12.11.2026 |
| 4 | Draft official Maven modularization document | Åsta | Post-modularization |

---

### Errors / Problems Discussed & Fixed
- **Inconsistent Naming Conventions:**
  - *Problem:* Subsystem branches and issue titles exhibited formatting inconsistencies (mixed prefixes, irregular casing).
  - *Fix:* Group leader normalized issue titles and branch naming conventions, which were ratified by the team.
- **Actor-Centric Module Anti-Pattern:**
  - *Problem:* System modules were named directly after actors (`patient-portal`, `physicians-module`), leading to fragmented logic and coupling.
  - *Fix:* Restructured the application architecture into 8 clean, domain-driven modules (Audit, Catalog, Patient, Schedules & Appointments, Diagnostics, Communication with Patient, Analytics, Server & Client).
- **Review Bottleneck from Late-Night PRs:**
  - *Problem:* Commits and merge requests submitted at late hours (e.g. 01:00 AM) overloaded the project leader during nocturnal hours.
  - *Fix:* Established a mutual working agreement to submit merge requests during regular daytime working hours.

---

### Agenda for Next Meeting
1. Review of feedback received in class.
2. Review of decisions and action items from Meeting #5.
3. Review and feedback of completed tasks.
4. Review of updated `Plan.md` and `Decisions.md`.
5. Review and verification of subsystem Use Case diagrams.
6. Q&A and team reflection.
7. Emotional report using the Geneva Emotions Wheel.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>