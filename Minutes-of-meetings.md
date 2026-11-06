# Minutes of Meetings

This section contains the formal minutes (*actas de reunión*) for all collaborative sessions conducted by team **ISO26-ISO2-A1.01** for the SESCAM Radiodiagnostics and Medical Imaging project.

---

## Meetings Index

| # | Title / Focus | Date | Time | Location | Status |
| :-: | :--- | :-: | :-: | :-: | :-: |
| [**1**](#meeting-1-introductory--project-kick-off) | **Introductory & Project Kick-off** | 13/10/2026 | 18:30 – 19:50 | DAI Meeting Room | Closed |
| [**2**](#meeting-2-iterations-outline-and-development-plan) | **Iterations Outline & Development Plan** | 21/10/2026 | 11:30 – 12:50 | DAI Meeting Room | Closed |
| [**3**](#meeting-3-planning-of-use-cases-and-experimental-planning) | **Planning of Use Cases & Experimental Planning** | 28/10/2026 | 13:20 – 14:50 | DAI Meeting Room | Closed |
| **4** | *Use Cases Review & Iteration Backlog* | 11/11/2026 | 13:00 – 14:30 | DAI Meeting Room | Scheduled |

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

### Review of Previous Commitments
* *N/A — First coordination meeting.*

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

### Agenda for Next Meeting
1. Consolidate functional requirements from all 4 user roles.
2. Outline development iterations (Iteration 0 to Iteration N).
3. Draft the initial development schedule and milestone calendar.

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

### Review of Previous Tasks & Commitments
| Task / Deliverable | Assignee(s) | Status | Related Issue |
| :--- | :--- | :---: | :---: |
| **Write introduction and presentation for the wiki** | All Members | Closed | [#14](https://github.com/paticama/ISO26-ISO2-A1.01/issues/14) |
| **Review Excel timesheet with task timings and hours** | All Members | Closed | [#8](https://github.com/paticama/ISO26-ISO2-A1.01/issues/8) |
| **Define Patient requirements (18 FRs & initial UCs)** | Alba | Completed | — |
| **Define Physician use cases (6 core UCs)** | Victoria | Completed | — |
| **Create architectural decision log (`DECISIONS.md`)** | Patricia | Completed | — |
| **Define System Administrator requirements** | Antonio | Incomplete | — |
| **Define Administrative / Admissions use cases** | Rafa | In Progress | — |

#### Detailed Member Follow-up:
- **Alba:** Completed — Successfully identified and specified 18 functional requirements and associated use cases for the Patient role.
- **Victoria:** Completed — Successfully defined 6 comprehensive use cases for the Physician role.
- **Antonio:** Incomplete / Delayed — Task not finished on schedule. Team leader held a motivational talk to reinforce collective responsibility, and team expectations were clarified to ensure this does not repeat.
- **Rafa:** In progress — No use cases identified for the Administrator role yet; assigned the task of drafting the illustrative vision of the system.
- **Patricia:** Completed — Initial `DECISIONS.md` created and integrated into the `develop` branch.
- **All Members:** Finalized individual Wiki presentations with photos/LinkedIn ([#14](https://github.com/paticama/ISO26-ISO2-A1.01/issues/14)) and verified imputed project hours in the Excel tracker ([#8](https://github.com/paticama/ISO26-ISO2-A1.01/issues/8)).

---

### Agenda
1. Review of tasks set to be finished by this meeting.
2. Outline of development iterations.
3. Draft of initial development schedule and milestone calendar.

---

### Topics Discussed
1. **Class Feedback Review & Tooling Migration:** Reviewed feedback from the recent class. Decided to transition the team's official AI assistant from Antigravity to **GitHub Copilot**.
2. **Team Code of Conduct:** Established foundational rules for internal communication: zero tolerance for insults, speaking respectfully to each other at all times, and maintaining professional collaboration.
3. **Wiki Presentation:** Agreed to complete the team presentation on the Wiki, including professional photos and LinkedIn profile links for all members.
4. **Git Branching Conventions:** Reached agreement on the creation and naming conventions for existing and future feature branches under Git Flow.
5. **Requirements & Dependencies Structuring:** Alba presented an organized tabular layout for functional requirements, dependencies, and priority tiers. The team unanimously agreed to adopt this uniform standard across all user roles.
6. **Postponement of Iterations Outline:** Due to pending use cases for the Administrator role and the need for a unified system overview, the formal outline of iterations was postponed to next week.
7. **Schedule Optimization:** Decided to adjust the weekly meeting time for future sessions to better fit member availability.

---

### Ratified Decisions
* **AI Tooling Transition:** Official adoption of **GitHub Copilot** as the primary AI coding assistant for the project.
* **Weekly Emotional Monitoring:** Implementation of a weekly emotional check-in using the **Emotions Wheel** (to be conducted at the end of every meeting, starting next session).
* **Requirements & Use Case Standard:** All team members must adhere to the standardized structure presented by Alba (tabular requirements with dependencies and priority levels).
* **Issue Tracking Governance:** Patricia will create and formalize GitHub Issues for all team deliverables and task allocations.
* **Maven Architecture:** Detailed delegation and structuring of the root `pom.xml` deferred to the next meeting.
* **Updated Meeting Cadence:** Starting next week, regular meetings are rescheduled to **Wednesdays from 13:00 to 14:30** in the DAI meeting room.

---

### Delegation of Tasks (Action Items)
| Member | Assigned Task / Deliverable | Target Date | Related Issue |
| :--- | :--- | :---: | :---: |
| **Patricia Camacho Rivallo** | Coordinate, review and track issue assignments across modules | 28/10/2026 | — |
| **Alba De La Mata Domínguez** | Provide blank standardized template on Wiki & restructure Patient requirements | 28/10/2026 | [#16](https://github.com/paticama/ISO26-ISO2-A1.01/issues/16), [#7](https://github.com/paticama/ISO26-ISO2-A1.01/issues/7) |
| **Antonio Natán Fechete Carpea** | Complete System Administrator functional requirements and use cases | 28/10/2026 | [#5](https://github.com/paticama/ISO26-ISO2-A1.01/issues/5) |
| **Rafael Camilo Rubio Quintero** | Define Administrative / Admissions use cases & draft illustrative system vision | 28/10/2026 | [#4](https://github.com/paticama/ISO26-ISO2-A1.01/issues/4) |
| **Victoria Rodríguez Álamo** | Adapt Physician functional requirements and use cases to the standardized template | 28/10/2026 | [#6](https://github.com/paticama/ISO26-ISO2-A1.01/issues/6), [#17](https://github.com/paticama/ISO26-ISO2-A1.01/issues/17) |
| **Åsta Emilie Bergum** | Take meeting minutes, structure agendas & upload weekly feelings report | 28/10/2026 | [#15](https://github.com/paticama/ISO26-ISO2-A1.01/issues/15) |

---

### Acknowledgment of Errors & Corrective Actions
- **Heterogeneous Formats:** Initial use cases were drafted with different structures across members. *Corrective action:* Ratified Alba's format as the team-wide template.
- **Schedule Slippage on Admin Requirements:** Lack of Administrator use cases prevented completing the iteration plan on time. *Corrective action:* Realigned individual commitments with the coordinator and postponed iteration mapping to Meeting #3.

---

### Agenda for Next Meeting (28/10/2026, 13:00 – 14:30 at DAI)
1. Review of decisions and action items from prior meeting.
2. Review and feedback of completed tasks (all 4 user roles finalized).
3. Outline of development iterations and milestone calendar.
4. Discussion and delegation of the root `pom.xml` multi-module setup.
5. Q&A and team reflection.
6. Emotional report using the Emotions Wheel.

---

# Meeting #3: Planning of Use Cases and Experimental Planning

### Overview
- **Date:** October 28, 2026
- **Time:** 13:20 – 14:50 (Duration: 1h 30m)
- **Location:** DAI Meeting Room
- **Objective:** Plan use case breakdown, enforce standard ISO/IEC/IEEE 29148 prioritization, establish Git branching strategy, and structure official communication channels.

---

### Attendance
| Member | Status | Role / Responsibility |
| :--- | :---: | :--- |
| **Patricia Camacho Rivallo** | Present | Project Coordinator / Non-functional Requirements |
| **Åsta Emilie Bergum** | Present | Meeting Documentation & Agenda Lead |
| **Antonio Natán Fechete Carpea** | Present | System Administrator Requirements |
| **Alba De La Mata Domínguez** | Absent (Medical note) | Patient Requirements Lead |
| **Victoria Rodríguez Álamo** | Present | Physician Requirements & Wiki Lead |
| **Rafael Camilo Rubio Quintero** | Present | Administrative Requirements Lead |

---

### Review of Previous Decisions & Tasks
- **Alba:** Finished initial requirements. Format requires restructuring to High/Medium/Low standard.
- **Victoria:** Completed Physician requirements and initial 6 use cases.
- **Antonio:** Requirements captured; format requires standardization to High/Medium/Low.
- **Rafa:** Administrative requirements captured; format requires standardization to High/Medium/Low.
- **Patricia:** Coordinating issue allocation and Non-Functional Requirements.

---

### Agenda
1. Review of decisions and action items from prior meeting.
2. Review and feedback of completed tasks (all 4 user roles finalized).
3. Outline of development iterations and milestone calendar.
4. Discussion and delegation of root `pom.xml` multi-module setup.
5. Q&A and team reflection.
6. Emotional report using the Emotions Wheel.

---

### Topics Discussed
1. **Lecturer Feedback & Official Communication Channels:** Shifted all official team communications to Microsoft Teams. Patricia created the official Teams workspace.
2. **Meeting Schedule Adjustment:** Due to the Santa Tecla festivities, no formal meeting will take place the following week unless an emergency arises. The next regular meeting is set for November 11, 2026, at 13:00–14:30 in the DAI room.
3. **Estimated Weekly Workload:** Baseline expected project workload established at approximately 7 billable/study hours per member per week.
4. **Functional Requirements Review:** Currently, 75 total requirements have been identified across the four user roles. Emphasized the necessity of documenting both Client and Server views for each requirement.
5. **Prioritization Consistency (ISO/IEC/IEEE 29148):** Addressed inconsistencies in priority labeling. Mandated that all members use strict `High`, `Medium`, `Low` categories in compliance with ISO/IEC/IEEE 29148. Members with non-compliant tables (Alba, Antonio, Rafa) must correct them immediately (deadline: 28.10.2026 at 00:00).
6. **Non-Functional Requirements:** Patricia assigned to elicit and structure the Non-Functional Requirements inventory by 00:00 tonight.
7. **Use Case Delegation & Workload Estimation:** Moving from requirements to use cases. Preliminary estimate of ~120 use cases in total for the complete system. In full development, this implies ~30 use cases per week (~5 per person per week). Each use case will correspond to a GitHub Issue and will be verified by Patricia and Åsta.
8. **Branching Workflow:** Ratified individual personal branches branched off `features` (`CU00-[Name]`). Reminded team to close issues with explanatory comments once deliverables are merged.

---

### Ratified Decisions
* **Communication Channel:** All official project communication is consolidated in Microsoft Teams.
* **Next Coordination Meeting:** November 11, 2026, 13:00–14:30 at DAI (emergency meetings only if strictly necessary).
* **Prioritization Standard:** Adoption of ISO/IEC/IEEE 29148 priority categories: `High`, `Medium`, and `Low`.
* **Templates & SCM Standards:** All use cases must strictly follow the repository template.
* **Branching Model:** Each member must create their personal branch from `features` by November 4, 2026.

---

### Delegation of Tasks (Action Items)
| Member | Assigned Task / Deliverable | Deadline | Related Issue |
| :--- | :--- | :---: | :---: |
| **Patricia Camacho Rivallo** | Elicit Non-Functional Requirements & create issue tickets | 28/10/2026 | — |
| **Åsta Emilie Bergum** | Record and structure Meeting #3 minutes | 04/11/2026 | — |
| **Antonio Natán Fechete Carpea** | Standardize requirements & specify Administrator use cases | 04/11/2026 | — |
| **Alba De La Mata Domínguez** | Standardize requirements & specify Patient use cases | 04/11/2026 | — |
| **Victoria Rodríguez Álamo** | Specify Physician use cases in repository and link to issues | 04/11/2026 | — |
| **Rafael Camilo Rubio Quintero** | Standardize requirements & specify Administrative use cases | 04/11/2026 | — |

---

### Team Check-in (Emotional Report)
- **Åsta:** Fearful, anxious, overwhelmed.
- **Patricia:** Stressed-out yet collaborative and lucky with team dynamics.
- **Rafael:** Stressed with multi-course workload, managing through hobbies/videogames.
- **Antonio:**
- **Alba:**
- **Victoria:** Insecure, stressed.

---

### Agenda for Next Meeting (11/11/2026, 13:00 – 14:30 at DAI)
1. Review of decisions and action items from prior meeting.
2. Review and feedback of completed use case specifications across all 4 roles.
3. Outline and plan of development regarding use cases and iteration milestones.
4. Q&A and team reflection.
5. Emotional report using the Emotions Wheel.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>