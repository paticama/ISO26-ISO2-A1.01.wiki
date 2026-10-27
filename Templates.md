# Project Templates and Standards

This page provides the standardized templates for team **ISO26-ISO2-A1.01**. All team members must adhere to these templates when documenting meetings, capturing use cases, and conducting team check-ins.

---

## Index of Templates
1. [Template 1: Meeting Notes Structure](#template-1-meeting-notes-structure)
2. [Template 2: Use Case Specification Structure](#template-2-use-case-specification-structure)
3. [Template 3: Emotions Wheel](#template-3-emotions-wheel-team-check-in)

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

> **Purpose:** Formal template for specifying use cases, matching the team standard.

### System Functional Requirements for [Actor]
| ID | Description | Dependencies | Priority |
| :--- | :--- | :---: | :---: |
| **FR-01** | The system must [action/behavior] | - | [High / Medium / Low] |
| **FR-02** | The system must [action/behavior] | FR-01 | [High / Medium / Low] |
| **FR-03** | The system must [action/behavior] | FR-01 | [High / Medium / Low] |

---

### Actor Definition
- **Actor Role:** [e.g., Physician User / Patient User]
- **Generalization (Inheritance):** [e.g., Inherits all functional capabilities from Base User role, or None]

---

### [UC-ID]: [Use Case Name]
- **ID:** `[UC-ID]` (e.g., `UC-PHY-01`)
- **Primary Actor:** [Primary Actor Name]
- **Secondary Actors:** [External systems or other roles, e.g., EHR / RIS/PACS]
- **Description:** [Brief description of the action and goal]

#### Preconditions:
1. [Precondition 1: e.g., User is authenticated via corporate SSO]
2. [Precondition 2: e.g., Target record/patient is selected]

#### Postconditions:
1. [Postcondition 1: e.g., Action registered and persisted in system]
2. [Postcondition 2: e.g., Next workflow/notification triggered]

#### Main Success Scenario:
1. The [Actor] selects the option to [action].
2. The system displays [information / catalogue / form].
3. The [Actor] inputs or selects [data].
4. The system validates [rules / constraints].
5. The [Actor] confirms and submits [request].
6. The system records [data] and updates the status to [Status].

#### Alternative / Exception Flows:
- **[Step #]a. [Condition / Special requirement]:** The system [alternative action].
- **[Step #]b. [Exception / Error detected]:** The system warns the [Actor] of [issue] and [action required to recover or cancel].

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

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>