# 📑 Project Templates & Standards

This page provides the standardized templates for team **ISO26-ISO2-A1.01**. All team members must follow these templates when documenting meetings, capturing use cases, and conducting team check-ins.

---

## 📑 Index of Templates
1. [Template 1: Meeting Notes Structure](#-template-1-meeting-notes-structure)
2. [Template 2: Use Case Specification Structure (Word Format)](#-template-2-use-case-specification-structure-word-format)
3. [Template 3: Emotions Wheel ("How Do We Feel?")](#-template-3-emotions-wheel-team-check-in)

---

# 📝 Template 1: Meeting Notes Structure

> **Purpose:** Standard layout to record every weekly coordination session in `Minutes-of-meetings`.

## Meeting #[X] - [Title of Meeting]

### 📌 Overview
- **Date:** [DD.MM.2026]
- **Location:** DAI meeting room / [Teams / Discord]
- **Start time:** [HH:MM]
- **End time:** [HH:MM] (Duration: [X]h [Y]m)

### 👥 Attendance
- **Patricia Camacho Rivallo:** [Present / Absent]
- **Åsta Emilie Bergum:** [Present / Absent]
- **Antonio Natán Fechete Carpea:** [Present / Absent]
- **Alba De La Mata Domínguez:** [Present / Absent]
- **Victoria Rodríguez Álamo:** [Present / Absent]
- **Rafael Camilo Rubio Quintero:** [Present / Absent]

### 🎭 Team Check-in ("How Do We Feel?")
*Using the [Emotions Wheel](#-template-3-emotions-wheel-team-check-in):*
- **Patricia:** [Emotion from wheel]
- **Åsta:** [Emotion from wheel]
- **Antonio:** [Emotion from wheel]
- **Alba:** [Emotion from wheel]
- **Victoria:** [Emotion from wheel]
- **Rafael:** [Emotion from wheel]

### 🔄 Review of Previous Decisions & Tasks
- *Review of decisions and action items agreed upon in the previous meeting:*
- [Task 1 Status: Completed / In Progress / Blocked]
- [Task 2 Status: ...]

### 🎯 Agenda
1. Review of weekly tasks
2. [Point 2]
3. [Point 3]

### 💬 Topics Discussed
- [Topic 1]
- [Topic 2]
- [Topic 3]

### ⚖️ Decisions
- **Decision 1:** [Description and justification]
- **Decision 2:** [...]

### 🚀 Delegation of Tasks (Action Items)
| Member | Assigned Task / Deliverable | Target Date | Related Issue |
| :--- | :--- | :---: | :---: |
| **Patricia Camacho Rivallo** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Åsta Emilie Bergum** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Antonio Natán Fechete Carpea** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Alba De La Mata Domínguez** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Victoria Rodríguez Álamo** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |
| **Rafael Camilo Rubio Quintero** | [Specific deliverable] | [DD.MM.2026] | #[Issue] |

### 💡 Acknowledgment of Errors & Lessons Learned
- *Record any mistakes, misunderstandings, or scope deviations identified during the week, along with corrective actions taken.*

### 🔮 Agenda of Next Meeting
1. [Point 1 for next session]
2. [Point 2 for next session]

---

# 📋 Template 2: Use Case Specification Structure (Word Format)

> **Purpose:** Formal template for specifying use cases, following the standard Word structure adapted to the **Client-Server architecture**.

## Use Case Specification: [UC-CODE-XX] – [Use Case Name]

### 1. Identification and Categorization
| Attribute | Specification |
| :--- | :--- |
| **Use Case ID** | `UC-[ROLE]-[NUMBER]` (e.g., `UC-PHY-01`, `UC-PAT-01`) |
| **Use Case Name** | [Action Verb + Subject] |
| **Iteration & Phase** | Iteration [X] ([Inception / Elaboration / Construction / Transition]) |
| **Architectural Scope** | [Client / Server / Full-Stack] |
| **Primary Actor** | [e.g., Physician User / Patient User] |
| **Secondary Actors** | [e.g., EHR (HCE), RIS/PACS, Admissions System] |
| **Generalization / Inheritance** | [Inherits from Base Actor, or N/A] |
| **Mapped Requirements** | `FR-XX-01`, `FR-XX-02`, ... |

### 2. Description
[A concise summary explaining what the use case achieves from the actor's perspective and its clinical purpose.]

### 3. Preconditions
1. The user is authenticated in the system via corporate Single Sign-On (SSO).
2. [Precondition 2: e.g., Target patient is selected from EHR].
3. [Precondition 3: e.g., Required technical resources are active].

### 4. Postconditions
- **Success End Condition:** [State of the system when the goal is achieved, e.g., order persisted in database, routed to Admissions worklist].
- **Minimal Guarantee:** [State if the operation fails or is cancelled, e.g., no data persisted, audit log registered].

### 5. Main Success Scenario (Client–Server Interaction Flow)
| Step | Initiator | Subsystem | Action Description |
| :-: | :---: | :---: | :--- |
| **1** | Actor | **Client** | Actor requests the action from the UI interface. |
| **2** | System | **Server** | Server processes request, queries data from domain/catalogue, and returns DTO to Client. |
| **3** | Actor | **Client** | Client renders form/view; Actor enters input data and triggers submission. |
| **4** | System | **Client** | Client executes local input validation (required fields, formats) and builds request payload. |
| **5** | System | **Server** | Server receives DTO, validates clinical business rules & safety constraints against EHR. |
| **6** | System | **Server** | Server persists entities to database, emits integration events (HL7/FHIR/DICOM), and generates audit record. |
| **7** | System | **Client** | Client receives confirmation response and displays success notification with tracking ID. |

### 6. Alternative & Exception Flows

#### [Step #]a. [Alternative Scenario Name]
- **Condition:** [What triggers this branch?]
- **Flow:**
  1. [Subsystem] [Action taken]
  2. [Subsystem] [How execution recovers or terminates]

#### [Step #]b. [Exception / Error Condition]
- **Condition:** [e.g., Incompatible safety constraint detected, network timeout]
- **Flow:**
  1. **Server:** Detects error, halts transaction, and returns standardized error response code.
  2. **Client:** Displays explicit error alert to the Actor and allows correction without loss of entered data.

### 7. Non-Functional & Quality Constraints (ISO/IEC 25010)
- **Security & Privacy:** Authentication token validation, role-based access control (RBAC), and immutable audit logging.
- **Usability & Client Performance:** Client-side form validation response time $< 200$ ms; clear clinical error messages.
- **Interoperability:** Data exchange conforming to DICOM, HL7 v2/v3, and FHIR standard payloads.

### 8. Contracts, Interfaces & Traceability
- **Java API Interfaces:** `es.uclm.esi.sescam.[module].api.[ServiceName]`
- **DTOs Involved:** `[Action]RequestDTO`, `[Action]ResponseDTO`
- **GitHub Issue:** `#[Issue_Number]`
- **Visual Paradigm Diagram:** `[Diagram_Name.puml]`

---

# 🎭 Template 3: Emotions Wheel (Team Check-in)

> **Purpose:** At the beginning of every meeting, each team member identifies their current emotional state on the wheel. This fosters open communication, detects early signs of burnout or workload stress, and ensures team well-being.

### How to Use the Wheel in Meetings:
1. **Inner Circle (Core Emotion):** Start by identifying the primary feeling (*Happy, Sad, Disgusted, Angry, Fearful, Bad, Surprised*).
2. **Middle Circle (Nuance):** Narrow down the general feeling (*e.g., Tired, Stressed, Overwhelmed, Optimistic, Confident*).
3. **Outer Circle (Specific State):** Select the exact word that describes how you feel right now regarding the project workload (*e.g., Pressured, Eager, Hopeful, Confused*).
4. Record your chosen word in the **Team Check-in** section of the meeting notes.

### Emotions Wheel Reference Chart

<div align="center">
  <img width="505" height="501" alt="EmotionsWheel" src="https://github.com/user-attachments/assets/77c42f7c-f2a4-456d-881a-a120440be3fb" />
</div>