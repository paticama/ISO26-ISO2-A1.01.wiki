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
| [**5**](#meeting-5-diagrams-and-planning) | **Diagrams and Planning** | 11/11/2026 | 10:12 – 11:00 | Sala Colegio Universitario (ESI) | Closed |
| [**6**](#meeting-6-restructuring-of-the-project) | **Restructuring of the Project** | 18/11/2026 | 08:50 – 09:45 | Sala Colegio Universitario (ESI) | Closed |
| [**7**](#meeting-7-iteration-2-and-testing-assignment) | **Iteration 2 and Testing Assignment** | 25/11/2026 | 08:50 – 09:20 | Sala Colegio Universitario (ESI) | Closed |
| [**8**](#meeting-8-overview-of-progress) | **Overview of Progress** | 02/12/2026 | 09:10 – 09:26 | Sala Colegio Universitario (ESI) | Closed |
| [**9**](#meeting-9-final-ordinary-meeting) | **Final Ordinary Meeting** | 08/12/2026 | 09:45 – 10:00 | Dulce Tentación | Closed |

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
9. Emotional report using the Emotions Wheel.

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
7. Emotional report using the Emotions Wheel.

---

# Meeting #6: Restructuring of the Project

### Overview
- **Date:** November 18, 2026
- **Time:** 08:50 – 09:45 (Duration: 55m)
- **Location:** University (ESI)
- **Objective:** Review the professor's feedback from class, address the team's emotional well-being, restructure the project into 13 domain-driven Maven modules under full RADIT ownership, and establish the updated plan (`PLAN18-11.md`) and decisions (`DECISIONS18-11.md`).

---

### Attendance
| Member | Status | Assigned Focus / Module Ownership |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | `sescam-common`, `sescam-server-app`, `sescam-client-app`, branch rework & naming conventions |
| **Åsta Emilie Bergum** | Present | Meeting notes, `sescam-schedules` (C3) & `sescam-patients` (C6) |
| **Antonio Natán Fechete Carpea** | Present | `sescam-security` (C1), `sescam-catalogue` (C2) & `sescam-integration` (C9) |
| **Alba De La Mata Domínguez** | Present | `sescam-communication` (C8) & `sescam-analytics` (C10) |
| **Victoria Rodríguez Álamo** | Present | Updating the Wiki, `sescam-orders` (C4) & `sescam-diagnostics` (C7) |
| **Rafael Camilo Rubio Quintero** | Present | `sescam-admissions` (C5) |

- **Absences:** None.

---

### Agenda
1. Clear explanation of feedback from teacher that was made in Spanish.
2. Emotional check-in.
3. Review of feedback from class.
4. Restructuring of the project.
5. Review of decisions and action items from prior meeting.
6. Review and feedback of completed tasks.
7. `PLAN.md` and `DECISIONS.md` updates.
8. Diagrams for use cases.
9. Planning and discussion of Block 2 task.
10. Q&A and team reflection.
11. Emotional report using the Emotions Wheel.

---

### Topics Discussed
1. **Clear Explanation of Teacher Feedback (Given in Spanish):**
   - The feedback received from the professor the previous day (17/11) highlighted a grave structural error in how the project was organized (structuring components by actors rather than domain modules), rendering much of the actor-based structuring ineffective or in need of major rework.
2. **Emotional Check-in & Team Health:**
   - All team members reported feeling very dysregulated and still recovering from the shock of the previous day's feedback.
   - The current emotional health of the group is at an all-time low; several members are dealing with lack of sleep, high stress, and intense self-imposed pressure to achieve.
3. **Review of Feedback from Class:**
   - Evaluated which parts of the existing structure and work can be retained (77 FRs, 23 use case specifications, priorities, and estimations) and what must be restructured.
4. **Restructuring of the Project (13 Maven Modules & Iteration 1):**
   - The project has been restructured into **13 Maven modules**: `sescam-parent`, `sescam-common`, 10 domain modules (`C1`–`C10`), `sescam-server-app`, and `sescam-client-app`.
   - The team is currently in **Iteration 1**.
   - **Expanded Developer Roles:** Both the Coordinator (Patricia) and Secretary (Åsta) will also act as active developers due to the need for additional engineering capacity.
   - **Weekly Workload & Diagrams:** Reviewed the expected weekly workload per member. Existing use case diagrams will double or triple in number due to sub-use cases, analysis/design class diagrams, and client-server interaction diagrams.
   - **API & Definition of Done:** Agreed on the necessity of a clean REST API to maintain client-server connectivity and simplify the overall structure, alongside a formal **Definition of Done** copied into every issue.
   - **Issue & Branch Governance:**
     - Each use case is tracked as **1 parent issue with 2 sub-issues** (`client` and `server`).
     - Revised branch naming conventions (`feature/<module>-<version>-<UC>-server|client`) and creation of branches for Patricia and Åsta.
     - Protected `develop` branch: no direct commits to `develop`; all integrations must go through peer-reviewed Pull Requests. Patricia was unanimously approved by the team to rework the branches and naming conventions.
   - **Module Ownership Delegation:**
     - **Antonio:** `sescam-security` (C1), `sescam-catalogue` (C2), and `sescam-integration` (C9).
     - **Åsta:** `sescam-schedules` (C3) and `sescam-patients` (C6).
     - **Victoria:** `sescam-orders` (C4) and `sescam-diagnostics` (C7).
     - **Rafa:** `sescam-admissions` (C5).
     - **Alba:** `sescam-communication` (C8) and `sescam-analytics` (C10).
     - **Patricia:** `sescam-common`, `sescam-server-app`, and `sescam-client-app`.
   - **Wiki, Plan & Documentation:**
     - Restructure the Wiki and re-map use cases according to the new Maven domain modules.
     - A provisional plan (`PLAN18-11.md`) was drafted by Patricia; every member must complete their assigned weekly tasks by Sunday (**22.11.2026**).
     - `DECISIONS.md` (`DECISIONS18-11.md`) has been updated in accordance with the decisions made and discussed in this meeting.
     - Emphasized the importance of every member reading through task specifications thoroughly rather than skimming documents.
5. **Planning and Discussion of Block 2 Task:**
   - Discussed the Block 2 deliverables and timeline (target submission deadline: **15.12.2026**; noted as 15.11.2026 in raw meeting notes, corresponding to the 15.12.2026 final course deadline).

---

### Ratified Decisions
* **Module Ownership & Weekend Target:** Every member now has formal responsibilities aligned with the SESCAM Maven modules; this week's required work must be finished by the end of the weekend (**22.11.2026**).
* **Updated Project Plan (`PLAN18-11.md`):** A new and updated plan has been established and must be followed accordingly by all members.
* **Updated Decisions (`DECISIONS18-11.md`):** `DECISIONS.md` has been updated via `DECISIONS18-11.md`, and **ADR-013 through ADR-018** have been formally approved by the group.
* **Emergency Weekend Meeting:** An emergency meeting will be held if needed during the weekend (**20.11.2026 – 22.11.2026**).

---

### Action Items & Task Delegation
| # | Task / Deliverable | Assignee(s) | Deadline |
| :-: | :--- | :--- | :---: |
| 1 | `sescam-common` & app modules (`server-app`, `client-app`); rework branch naming & conventions | Patricia Camacho Rivallo | 22.11.2026 |
| 2 | Meeting notes; `sescam-schedules` & `sescam-patients` modules | Åsta Emilie Bergum | 22.11.2026 |
| 3 | `sescam-security`, `sescam-catalogue` & `sescam-integration` modules | Antonio Natán Fechete Carpea | 22.11.2026 |
| 4 | `sescam-communication` & `sescam-analytics` modules | Alba De La Mata Domínguez | 22.11.2026 |
| 5 | Updating the Wiki; `sescam-orders` & `sescam-diagnostics` modules | Victoria Rodríguez Álamo | 22.11.2026 |
| 6 | `sescam-admissions` module | Rafael Camilo Rubio Quintero | 22.11.2026 |

---

### Errors / Problems Discussed & Fixed
- **Branch Naming Convention:**
  - *Problem:* Earlier actor-based branch names (`feature/UC-<ACTOR>-<NN>`) did not reflect domain modules, SemVer versions, or client/server slices.
  - *Fix:* Standardized slice-based branch naming (`feature/<module>-<version>-<UC>-server|client`) and `release/itN` branches, with Patricia unanimously authorized to rework existing branches.
- **Work Structure Violating RADIT and Unified Process (UP):**
  - *Problem:* Splitting components by actors and separating disciplines across different people violated the iterative, use-case-driven principles of RADIT and UP.
  - *Fix:* Adopted 10 domain-driven Maven modules (`C1`–`C10`) and **Full RADIT Ownership** per use case (every member executes R, A, D, I, and T across server and client slices for their assigned use cases).

---

### Agenda for Next Meeting
1. Reflection and discussion of feedback from class.
2. Current state of the project and progress so far.
3. Feedback on the tasks and work done so far.
4. Q&A and team reflection.
5. Emotional report using the Emotions Wheel.

---

---

# Meeting #7: Iteration 2 and Testing Assignment

### Overview
* **Date:** 25/11/2026
* **Time:** 08:50 – 09:20 (30 minutes)
* **Location:** Sala Colegio Universitario (ESI)
* **Objective:** Review class feedback, assess Iteration 2 progress and blocking dependencies, coordinate the Testing Assignment (T2) teams and deadlines, and complete the team's emotional check-in.

---

### Attendance

| Member | Status | Assigned Focus / Notes |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Task 2 (Team 1) & Iteration 2/3 delegated issues; release branch merged to `main` |
| **Åsta Emilie Bergum** | Present | Meeting notes, Task 2 (Team 2) & Iteration 2/3 delegated issues |
| **Antonio Natán Fechete Carpea** | Present | Task 2 (Team 1) & Iteration 2/3 delegated issues |
| **Alba De La Mata Domínguez** | Present | Task 2 (Team 3) & Iteration 2/3 delegated issues; pending PR fixes & emotional report |
| **Victoria Rodríguez Álamo** | Present | Task 2 (Team 2) & Iteration 2/3 delegated issues |
| **Rafael Camilo Rubio Quintero** | Present | Task 2 (Team 3) & Iteration 2/3 delegated issues; code rework pending |

* **Absences:** None (100% attendance).

---

### Agenda
1. Reflection and discussion of feedback from class.
2. Current state of the project and progress so far.
3. Feedback on the tasks and work done so far.
4. Q&A and team reflection.
5. Emotional report using the Emotions Wheel.

---

### Topics Discussed
1. **Tasks Finished & Current Project State:**
   * Patricia created the release branch and merged it into `main`.
   * One open pull request from Alba was overlooked and has not yet been approved because it requires fixes.
   * Parts of Rafa's code require rework due to missing parts or weak structure.
   * Several issues depend on other teammates' work; everyone must complete their tasks promptly to avoid slowing down the team.
   * An issue was opened regarding the fact that three different user checks were implemented in three different ways.
   * All use cases planned for Iteration 2 must be completed by **Friday, 27/11/2026**.
2. **Testing Assignment (T2):**
   * Coordinated the three testing teams and established the submission deadlines.
   * **Task 2 deadline:** **29/11/2026**.
   * **Task 3 deadline:** **06/12/2026**.
3. **Questions & Confusions About the Project:**
   * Discussed how to structure the test units.
   * Clarified that even though code already exists, every team must still write the pseudocode before implementing the test units.
4. **Q&A and Team Reflection:**
   * One emotional report from Alba is still missing.
   * The team reflected on the difficulty of identifying and reporting emotions using the Emotions Wheel.

---

### Ratified Decisions
* **Iteration 2 Completion Target:** All planned Iteration 2 use cases must be finished by **Friday, 27/11/2026**.
* **Task 2 Deadline:** **29/11/2026**.
* **Task 3 Deadline:** **06/12/2026**.
* **Pseudocode First:** Every team must write pseudocode prior to developing the test units, even when implementation code already exists.

---

### Action Items & Task Delegation

| # | Task / Deliverable | Assignee(s) | Deadline |
| :-: | :--- | :--- | :---: |
| 1 | Testing Task 2 (Team 1) & delegated Iteration 2 and 3 issues | Patricia Camacho Rivallo, Antonio Natán Fechete Carpea | 27/11/2026 (It. 2) / 29/11/2026 (Task 2) |
| 2 | Meeting notes, Testing Task 2 (Team 2) & delegated Iteration 2 and 3 issues | Åsta Emilie Bergum | 27/11/2026 (It. 2) / 29/11/2026 (Task 2) |
| 3 | Testing Task 2 (Team 2) & delegated Iteration 2 and 3 issues | Victoria Rodríguez Álamo | 27/11/2026 (It. 2) / 29/11/2026 (Task 2) |
| 4 | Testing Task 2 (Team 3), PR fixes, missing emotional report & delegated Iteration 2 and 3 issues | Alba De La Mata Domínguez | 27/11/2026 (It. 2) / 29/11/2026 (Task 2) |
| 5 | Testing Task 2 (Team 3), code rework & delegated Iteration 2 and 3 issues | Rafael Camilo Rubio Quintero | 27/11/2026 (It. 2) / 29/11/2026 (Task 2) |
| 6 | Testing Task 3 | All team members | 06/12/2026 |

---

### Errors / Problems Discussed & Fixed
* **Dependent Issues in the Repository:**
  * *Problem:* Several issues are blocked by dependencies on other team members' tasks.
  * *Fix:* All members committed to completing their assigned Iteration 2 tasks by 27/11/2026 so dependent issues are not delayed.
* **Incomplete / Weakly Structured Code & Pending PR:**
  * *Problem:* Certain code has missing parts or weak structure needing rework, and Alba's open PR requires fixes before approval.
  * *Fix:* Rework the affected code and apply the required fixes to Alba's PR for review and approval.
* **Inconsistent User-Check Implementations:**
  * *Problem:* Multiple methods check for the user in three different ways.
  * *Fix:* Opened a dedicated issue in the repository to track and standardize the user-check logic.

---

### Agenda for Next Meeting
1. Reflection and discussion of feedback from class.
2. Current state of the project and progress so far.
3. Feedback on the tasks and work done so far.
4. The T2 task and current state of it.
5. Q&A and team reflection.
6. Emotional report using the Emotions Wheel.

---

# Meeting #8: Overview of Progress

### Overview
* **Date:** 02/12/2026
* **Time:** 09:10 – 09:26 (16 minutes)
* **Location:** Sala Colegio Universitario (ESI)
* **Objective:** Review current Iteration 3 progress and pending pull requests, align on configuration audits in the Wiki, coordinate deadlines and templates for the Testing Assignment (T2), and plan next week's meeting around the holiday.

---

### Attendance

| Member | Status | Assigned Focus / Notes |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Iteration 3 delegated issues, Iteration 3 configuration audits, and Iteration 3 release publication |
| **Åsta Emilie Bergum** | Present | Iteration 3 delegated issues and meeting notes |
| **Antonio Natán Fechete Carpea** | Present | Iteration 3 delegated issues |
| **Alba De La Mata Domínguez** | Present | Iteration 3 delegated issues |
| **Victoria Rodríguez Álamo** | Present | Iteration 3 delegated issues and Wiki maintenance |
| **Rafael Camilo Rubio Quintero** | Present | Iteration 3 delegated issues |

* **Absences:** None (100% attendance).

---

### Agenda
1. Reflection and discussion of feedback from class.
2. Current state of the project and progress so far.
3. Feedback on the tasks and work done so far.
4. The T2 task and current state of it.
5. Q&A and team reflection.
6. Emotional report using the Emotions Wheel.

---

### Topics Discussed
1. **Current Project Status & Configuration Management:**
   * Reviewed the current status of the project and pending Pull Request approvals.
   * Confirmed that a Configuration Audits is posted in the Wiki for each iteration, and every team member must read and approve it.
   * Reviewed remaining work for Iteration 3 and branch documentation.
2. **Testing Assignment (T2):**
   * Agreed on using a common template for Task 2 so all sub-teams follow a similar structure.
   * Emphasized that **Task 2** must be finished as soon as possible, preferably by the end of the day (`02/12/2026`).
   * Reaffirmed that **Task 3** must be finished by **Sunday, 06/12/2026**.
3. **Q&A and Planning:**
   * Discussed bugs identified in the program and delegated bug-fixing work.
   * Discussed holding next week's meeting on **Tuesday, 08/12/2026** due to the holiday schedule.

---

### Ratified Decisions
* **Testing Task 3 Deadline:** Task 3 of the theoretical/testing assignment must be completed by **Sunday, 06/12/2026**.
* **Testing Task 2 Completion:** Task 2 should be finished as soon as possible (target: end of day `02/12/2026`) using a shared template for consistent structure.
* **Configuration Audits Approval:** Every team member must read and approve the Configuration Audits posted in the Wiki for each iteration.
* **Next Meeting Date:** Adjusted for next week around the **08/12/2026** holiday.

---

### Action Items & Task Delegation

| # | Task / Deliverable | Assignee(s) | Deadline |
| :-: | :--- | :--- | :---: |
| 1 | Finish delegated Iteration 3 issues, create Configuration Audits for Iteration 3, and publish Iteration 3 release | Patricia Camacho Rivallo | 04/12/2026 |
| 2 | Finish delegated Iteration 3 issues and write meeting notes | Åsta Emilie Bergum | 04/12/2026 |
| 3 | Finish delegated Iteration 3 issues | Antonio Natán Fechete Carpea | 04/12/2026 |
| 4 | Finish delegated Iteration 3 issues | Alba De La Mata Domínguez | 04/12/2026 |
| 5 | Finish delegated Iteration 3 issues and update the Wiki | Victoria Rodríguez Álamo | 04/12/2026 |
| 6 | Finish delegated Iteration 3 issues | Rafael Camilo Rubio Quintero | 04/12/2026 |
| 7 | Complete Testing Task 2 (using shared template) and Task 3 | All team members | 02/12/2026 (Task 2) / 06/12/2026 (Task 3) |

---

### Errors / Problems Discussed & Fixed
* No specific errors were closed during the meeting; bugs detected in the program and their delegation were discussed during the Q&A.

---

### Agenda for Next Meeting
1. Reflection and discussion of feedback from class.
2. Current state of the project and progress so far.
3. Feedback on the tasks and work done so far.
4. Overview of the theoretical task.
5. Q&A and team reflection.
6. Emotional report using the Emotions Wheel.

---

# Meeting #9: Final Ordinary Meeting

### Overview
- **Date:** December 8, 2026
- **Time:** 09:45 – 10:00 (Duration: 15m)
- **Location:** Dulce Tentación
- **Status:** Closed
- **Minute Taker:** Åsta Emilie Bergum (Secretary)

### Attendees (6 / 6 Present)
- Patricia Camacho Rivallo (Coordinator)
- Åsta Emilie Bergum (Secretary)
- Antonio Natán Fechete Carpea
- Alba De La Mata Domínguez
- Victoria Rodríguez Álamo
- Rafael Camilo Rubio Quintero

<div align="center">
  <img src="<img width="3840" height="2160" alt="PXL_20261208_092140494" src="https://github.com/user-attachments/assets/2b0b2568-2839-43d7-b4b9-505315536e00" />" alt="Final ordinary meeting at Dulce Tentación (08/12/2026)" width="600" />
  <br/>
  <sub><i>Final ordinary meeting — Dulce Tentación (08/12/2026)</i></sub>
</div>

---

### Agenda
1. Reflection and discussion of feedback from class.
2. Current state of the project and progress so far.
3. Feedback on the tasks and work done so far.
4. Overview of the theoretical task.
5. Preparation for the hand-in and expected timeline for the last implementations.
6. Q&A and team reflection.
7. Emotional report using the Emotions Wheel.

---

### Topics Discussed
1. **Final Ordinary Meeting:**
   * Confirmed this is the final ordinary meeting before submission; no additional meeting will be scheduled unless strongly needed.
2. **Current State of the Project:**
   * Reviewed current progress and confirmed everything is going according to plan, with very effective progress over the last week.
3. **Theoretical Task:**
   * Reviewed the status of the theoretical/testing assignment and confirmed that **Task 3** must be finished by the end of the week.

---

### Ratified Decisions
* **No Further Ordinary Meetings:** No additional ordinary meetings before the final hand-in unless strictly necessary.
* **Theoretical Task 3 Deadline:** Theoretical Task 3 must be completed by the end of the week.

---

### Action Items & Task Delegation

| # | Task / Deliverable | Assignee(s) | Deadline |
| :-: | :--- | :--- | :---: |
| 1 | Implement delegated issues and publish the iteration | Patricia Camacho Rivallo | 11/12/2026 |
| 2 | Implement delegated issues and write meeting notes | Åsta Emilie Bergum | 11/12/2026 |
| 3 | Implement delegated issues | Antonio Natán Fechete Carpea | 11/12/2026 |
| 4 | Implement delegated issues | Alba De La Mata Domínguez | 11/12/2026 |
| 5 | Implement delegated issues and update the Wiki | Victoria Rodríguez Álamo | 11/12/2026 |
| 6 | Implement delegated issues | Rafael Camilo Rubio Quintero | 11/12/2026 |
| 7 | Finish Theoretical Task 3 | All team members | End of week |

---

### Errors / Problems Discussed & Fixed
* None reported during this meeting.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>