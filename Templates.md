# Project Templates and Standards

This page provides the standardized templates for **ISO26-ISO2-A1.01 team**. All team members must adhere to these templates when documenting meetings, capturing use cases, and conducting team check-ins.

---

## Index of Templates
1. [Template 1: Meeting Notes Structure](#template-1-meeting-notes-structure)
2. [Template 2: Use Case Specification Structure](#template-2-use-case-specification-structure)
3. [Template 3: Emotions Wheel](#template-3-emotions-wheel-team-check-in)
4. [[DEPRECATED] Previous Template Replaced on 18/11/2026](#deprecated-previous-template-replaced-on-18112026)

---

# Template 1: Meeting Notes Structure

> **Purpose:** Standard layout to record every weekly coordination session in `Minutes-of-meetings`.

## Meeting #[X] - [Title of Meeting]

### Overview
- **Date:** [DD.MM.2026]
- **Location:** DAI meeting room / [Teams / Discord]
- **Start time:** [HH:MM]
- **End time:** [HH:MM] (Duration: [X]h [Y]m)

### Attendance
- **Patricia Camacho Rivallo:** [Present / Absent]
- **Åsta Emilie Bergum:** [Present / Absent]
- **Antonio Natán Fechete Carpea:** [Present / Absent]
- **Alba De La Mata Domínguez:** [Present / Absent]
- **Victoria Rodríguez Álamo:** [Present / Absent]
- **Rafael Camilo Rubio Quintero:** [Present / Absent]

### Team Check-in ("How Do We Feel?")
*Using the Emotions Wheel:*
- **Patricia:** [Emotion from wheel]
- **Åsta:** [Emotion from wheel]
- **Antonio:** [Emotion from wheel]
- **Alba:** [Emotion from wheel]
- **Victoria:** [Emotion from wheel]
- **Rafael:** [Emotion from wheel]

### Review of Previous Decisions & Tasks
- *Review of decisions and action items agreed upon in the previous meeting:*
- [Task 1 Status: Completed / In Progress / Blocked]
- [Task 2 Status: ...]

### Acknowledgement of errors

### Agenda
1. Review of weekly tasks
2. [Point 2]
3. [Point 3]

### Topics Discussed
- [Topic 1]
- [Topic 2]
- [Topic 3]

### Decisions
- **Decision 1:** [Description and justification]
- **Decision 2:** [...]

### Delegation of Tasks (Action Items)
| Member | Assigned Task / Deliverable | Target Date | Related Issue |
| :--- | :--- | :---: | :---: |
| **Patricia Camacho Rivallo** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Åsta Emilie Bergum** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Antonio Natán Fechete Carpea** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Alba De La Mata Domínguez** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Victoria Rodríguez Álamo** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Rafael Camilo Rubio Quintero** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |

### Acknowledgment of Errors & Lessons Learned
- *Record any mistakes, misunderstandings, or scope deviations identified during the week, along with corrective actions taken.*

### Agenda of Next Meeting
1. [Point 1 for next session]
2. [Point 2 for next session]

---

# Template 2: Use Case Specification Structure

> **Purpose:** Standard specification template for each use case, aligned with `PLAN18-11.md`, `DECISIONS18-11.md`, and the repository's GitHub Issue template (`.github/ISSUE_TEMPLATE/use-case.md`).

```markdown
# UC-XXX-NN – [Use Case Name] (Cn vX.Y.Z)

<!--
Parent Issue: UC-XXX-NN – [Use Case Name] (Cn vX.Y.Z)
Sub-issues:
  - UC-XXX-NN – server (Cn vX.Y.Z): domain entity, service in sescam-<module>, REST controller in sescam-server-app, JUnit 5 + Mockito tests
  - UC-XXX-NN – client (Cn vX.Y.Z): view in sescam-client-app, REST client, form validations
Branches: feature/<module>-<version>-<XXX-NN>-server and feature/<module>-<version>-<XXX-NN>-client -> PR into develop (or module branch).
-->

## Use Case
- **UC:** `UC-XXX-NN` (e.g., `UC-PHY-01`)
- **FR:** `FR-XXX-NN`, `FR-XXX-MM`
- **Phase / Iteration:** [Elaboration / Construction] / Iteration [N]
- **Titular Module:** `sescam-[module]` (`Cn`, `vX.Y.Z`)
- **Assigned to:** [Team member owning the full RADIT cycle]
- **Minutes:** [Meeting #N Minutes](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Minutes-of-meetings)
- **GitHub Issues:** Parent `#[Parent]` | Server `#[Server]` | Client `#[Client]`
- **Actor:** [Primary Actor Name]
- **Secondary Actors:** [External systems, e.g., EHR/HCE, RIS/PACS]
- **UML Relationships:** `<<include>>` / `<<extend>>` [Related Use Case] (or: None)
- **Description:** [Concise description of what the primary actor achieves and why it matters]
- **Preconditions:**
  1. [Precondition 1, e.g., User authenticated via corporate SSO]
  2. [Precondition 2]
- **Postconditions:**
  1. [Postcondition 1, e.g., Entity persisted in database with status X]
  2. [Postcondition 2, e.g., Audit record written and event published]
- **Main Success Scenario (Client–Server Interaction Flow):**
  1. **[Client]** Actor requests the action from the UI view (`sescam-client-app`).
  2. **[Server]** System retrieves required data/catalogue and returns DTO to client (`sescam-server-app` / `sescam-common`).
  3. **[Client]** Renders form/view; actor enters input data.
  4. **[Client]** Performs local form validation and builds request DTO.
  5. **[Client -> Server]** Submits request DTO via REST API.
  6. **[Server]** Validates business rules, constraints, and RBAC security permissions (`C1 sescam-security`).
  7. **[Server]** Persists entity in titular module (`Cn`), logs immutable audit record, and triggers integration/domain events.
  8. **[Client]** Receives HTTP response and displays confirmation.
- **Alternative / Exception Flows:**
  - **[Step #]a. [Client-side validation / special condition]:** [Description]
  - **[Step #]b. [Server-side rule / exception]:** [Error handling and HTTP status returned]

## Components Involved
- **Titular module:** `sescam-[module]` (`Cn`) — version increments to `vX.Y.Z`
- **Collaborating modules (only via `sescam-common` interfaces):** [e.g., `sescam-security` (C1), `sescam-catalogue` (C2)]
- **Shared / Apps:** `sescam-common` (interfaces/DTOs), `sescam-server-app` (REST endpoint), `sescam-client-app` (role view)

## RADIT Disciplines
- [x] **Requirements:** Elicit, specify, and prioritize functional requirements and use case flows.
- [ ] **Analysis:** Model interaction flows, communication/sequence diagrams, and analysis classes in PlantUML.
- [ ] **Design:** Define Java service interfaces and DTO contracts in `sescam-common`, plus design class diagrams (PlantUML).
- [ ] **Implementation:** Implement server slice (`Cn` + `sescam-server-app`) and client slice (`sescam-client-app`) in OpenJDK 17/21.
- [ ] **Testing:** Automated unit and integration test suites (JUnit 5 + Mockito) with JaCoCo ≥ 80%.

## Contracts and Interfaces
- `es.uclm.esi.sescam.[module].api.[ServiceName]`
- `[Action]RequestDTO`, `[Action]ResponseDTO`

## Acceptance Criteria & Definition of Done
- [ ] **Analysis:** Interaction flows and behavioural diagrams committed; entities placed in their titular module.
- [ ] **Design:** Interfaces and DTOs in `sescam-common`; design diagrams committed.
- [ ] **Implementation:** Server and client sub-issues closed; module passes `mvn verify`; unbuilt collaborating modules mocked via no-op implementations.
- [ ] **Testing:** One test per acceptance criterion, at least one per alternative flow, unit and integration tests (JUnit 5 + Mockito), JaCoCo ≥ 80% for the module.
- [ ] **Security and safety:** Role check and audit entry on every clinical-data access; examination safety constraints verified.
- [ ] **Close:** RADIT boxes ticked here and in the issue, actual hours logged, PR approved by another teammate, module version bumped.

## Decisions (DECISIONS.md & DECISIONS18-11.md)
- Complies with **ADR-001**, **ADR-003**, **ADR-013** (Full RADIT Ownership), **ADR-014** (10 Domain Modules), **ADR-015** (Definition of Done), **ADR-016** (Versioning), and **ADR-017** (Slice Branches).

## Effort Estimation
- **Estimated effort without AI:** [X] hours
- **Estimated effort with AI (Copilot):** [Y] hours
- **Estimated effort with AI + 25% safety margin:** [Z] hours
- **Actual effort:** [W] hours *(fill in when closing)*
```

---

# Template 3: Emotions Wheel (Team Check-in)

> **Purpose:** At the beginning of every meeting, each team member identifies their current emotional state on the wheel. This fosters open communication, detects early signs of burnout or workload stress, and ensures team well-being.

### How to Use the Wheel in Meetings:
1. **Inner Circle (Core Emotion):** Identify the primary feeling (*Happy, Sad, Disgusted, Angry, Fearful, Bad, Surprised*).
2. **Middle Circle (Nuance):** Narrow down the general feeling (*e.g., Tired, Stressed, Overwhelmed, Optimistic, Confident*).
3. **Outer Circle (Specific State):** Select the exact word describing current project workload feeling (*e.g., Pressured, Eager, Hopeful, Confused*).
4. Record your chosen word in the **Team Check-in** section of the meeting notes.

### Emotions Wheel Reference Chart

<div align="center">
  <img width="420" alt="Emotions Wheel" src="https://github.com/user-attachments/assets/77c42f7c-f2a4-456d-881a-a120440be3fb" />
</div>

---

## [DEPRECATED] Previous Template Replaced on 18/11/2026

> **Why this section is deprecated:** Following the professor's feedback on 17/11/2026 and the restructuring approved at Meeting #6 (18/11/2026), the use-case template was updated in `.github/ISSUE_TEMPLATE/use-case.md` (`PLAN18-11.md`, ADR-013 to ADR-017). The earlier template below is preserved for historical traceability.

<details>
<summary><b>[DEPRECATED] Template 2: Use Case Specification Structure (until 18/11/2026) — Replaced by ADR-013, ADR-015, ADR-016, ADR-017</b></summary>

* **Reasons for deprecation:**
  1. Used role-based identifiers and old `0.x.0` module versions instead of titular component codes and `1.0.0`-based versioning (`Cn vX.Y.Z`, ADR-016).
  2. Listed `Architecture` instead of `Analysis` under RADIT disciplines and still referenced `Visual Paradigm` instead of PlantUML (`PLAN18-11.md` §2, §10).
  3. Lacked explicit **Components involved**, **Assigned to** (Full RADIT Ownership, ADR-013/ADR-015), **server/client sub-issues** (ADR-017), **Definition of Done** (JaCoCo ≥ 80%, ADR-015), and **Actual effort / +25% margin** tracking.

```markdown
# CUxx – [Use Case Name] (module vX.Y.Z)

## Use Case
- **UC:** `UC-[ROLE]-[NUMBER]` (e.g., `UC-PHY-01`)
- **RF:** `FR-[ROLE]-[XX]`, `FR-[ROLE]-[YY]`, ...
- **Phase:** [Inception / Elaboration / Construction / Transition]
- **Module:** `sescam-[module-name]` (vX.Y.Z)
- **Minutes:** [Link to Meeting Minutes](Minutes-of-meetings)
- **Actor:** [Primary Actor Name] (Generalization: [Inheritance or N/A])
- **Secondary Actors:** [External systems, e.g., EHR, RIS/PACS, Admissions]
- **Description:** [Concise description of what the use case achieves]
- **Preconditions:**
  1. [Precondition 1, e.g., User authenticated via corporate SSO]
  2. [Precondition 2]
- **Postconditions:**
  1. [Postcondition 1, e.g., Entity persisted in database with status X]
  2. [Postcondition 2, e.g., Event notification triggered]
- **Main Success Scenario (Client–Server Interaction Flow):**
  1. **[Client]** Actor requests the action from the UI interface.
  2. **[Server]** System retrieves required data/catalogue and returns DTO to client.
  3. **[Client]** Renders form/view; actor enters input data.
  4. **[Client]** Performs local form validation and builds request payload.
  5. **[Client -> Server]** Submits request DTO to the server.
  6. **[Server]** Validates business rules, constraints, and security permissions.
  7. **[Server]** Persists entity, logs audit record, and triggers integration events.
  8. **[Client]** Receives response and displays success confirmation with ID.
- **Alternative / Exception Flows:**
  - **[Step #]a. [Alternative / Special condition]:** [Alternative flow description]
  - **[Step #]b. [Exception / Error condition]:** [Error handling and recovery description]

## RADIT Disciplines
- [x] Requirements: Elicit, specify, and prioritize functional requirements and use case flows.
- [ ] Architecture: Model domain class diagrams and sequence diagrams in Visual Paradigm / PlantUML.
- [ ] Design: Define Java service interfaces (`api` package) and DTO contracts.
- [ ] Implementation: Implement service classes and REST controllers in OpenJDK 17/21.
- [ ] Testing: Automated unit and integration test suites (JUnit 5 + Mockito).

## Contracts and Interfaces
- `es.uclm.esi.sescam.[module].api.[ServiceName]`
- `[Action]RequestDTO`, `[Action]ResponseDTO`

## Acceptance Criteria
- [ ] Specification approved in accordance with team template.
- [ ] Business rules and safety constraints verified.
- [ ] 100% passage of automated unit tests.

## Decisions (DECISIONS.md)
- Complies with **ADR-001** (Unified Process), **ADR-003** (Interface-Driven Decoupling), etc.

## Effort Estimation
- **Estimated effort without AI:** [X] hours
- **Estimated effort with AI (Copilot):** [Y] hours
```

</details>

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>