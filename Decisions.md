# Architectural Decisions (ADRs)

In accordance with the software engineering principles of the project, all binding technical, architectural, and governance decisions are documented and version-controlled directly in the code repository to guarantee immediate visibility to all developers and enforce automated CI/CD checks.

---

## Central Decision Log

The official log of Architectural Decision Records is available in the root file of the repository:

👉 **[DECISIONS.md in Repository (develop branch)](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS.md)**

👉 **[DECISIONS18-11.md – update approved on 18/11/2026 (ADR-013 to ADR-018)](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS18-11.md)**: work assigned by use case instead of by actor, module owners, ten domain modules, new versions and branches. It prevails over DECISIONS.md where the two disagree.

> [!IMPORTANT]
> **Ratification Notice (Meeting #6 — 18/11/2026):** `DECISIONS.md` (`DECISIONS18-11.md`) has been updated in accordance with the decisions made and discussed during the project restructuring meeting, and **ADR-013 through ADR-018 have been formally approved by the group**:
> - **ADR-013:** Work is assigned by use case, not by actor (Full RADIT ownership; module owner support role).
> - **ADR-014:** Ten domain modules (`C1`–`C10`), separating `sescam-patients` and `sescam-schedules` from `sescam-admissions`.
> - **ADR-015:** Full RADIT ownership, server/client slices, mandatory peer review, and formal Definition of Done.
> - **ADR-016:** Module versioning (`1.0.0` with first use case; shared modules increment once per iteration).
> - **ADR-017:** Parent issue + server/client sub-issues, and slice-based branches (`feature/<module>-<version>-<UC>-server|client`).
> - **ADR-018:** Delivery schedule, weekly cadence, fixed time-box, and feature freeze (`11/12/2026`).

---

## Key Governed Domains
The ADR log establishes binding guardrails on:
1. **Component Architecture:** A root multi-module Maven project with shared contracts, ten domain components (C1–C10), and `sescam-server-app` and `sescam-client-app` applications, as detailed below.
2. **Clinical Standards Interoperability:** Adoption of HL7 FHIR for clinical order transactions and DICOM / DICOMweb protocols for radiological image retrieval and display.
3. **AI-Assisted Engineering Policy (GitHub Copilot):** Strict adherence to human verification, contract-first development, and prohibition of blind code generation.
4. **Git Flow & Branching Model:** One parent issue per use case with a server and a client sub-issue, one branch per slice (`feature/<module>-<version>-<UC>-server|client`), Pull Requests into `develop` approved by another teammate, `release/itN` branches merged into `main` at each iteration, and protection of `main` and `develop`.
5. **Work organisation:** work is assigned by use case, not by actor; each member owns the full RADIT cycle of their use cases, and each module has a module owner (support role).

## Approved Component Architecture

The approved structure is a root multi-module Maven project:

### Root and Shared Contracts

- **`sescam-parent`:** Root aggregator POM; its version is the overall build version.
- **`sescam-common`:** Contracts shared by client and server: interfaces, DTOs, and exceptions.

### Domain Components (Server)

| Id | Component | Responsibilities | Module owner |
| :--- | :--- | :--- | :--- |
| C1 | **`sescam-security`** | SSO login, users, roles and permissions (RBAC), audit log. | Antonio |
| C2 | **`sescam-catalogue`** | Examination types, protocols and clinical guidelines, durations, scheduling policies, triage tiers, system parameters. | Antonio |
| C3 | **`sescam-schedules`** | Room agendas and slots, technician shifts, equipment availability, room and modality operating hours (to be confirmed). | Åsta |
| C4 | **`sescam-orders`** | Diagnostic procedure prescription, periodic follow-ups, order status. | Victoria |
| C5 | **`sescam-admissions`** | Bookings (patient appointments), slot allocation, waitlist and priority, daily worklist. | Rafa |
| C6 | **`sescam-patients`** | Patient registration, modification and discharge; demographic data; clinical history records. | Åsta |
| C7 | **`sescam-diagnostics`** | Procedure execution, clinical incidents, diagnostic reports and medical images (DICOM), radiation dose. | Victoria |
| C8 | **`sescam-communication`** | Notifications and reminders (SMS/email), patient incident reports, satisfaction surveys. | Alba |
| C9 | **`sescam-integration`** | Adapters to external systems: EHR/HCE (HL7/FHIR), RIS/PACS (DICOM), messaging gateway, corporate SSO. | Antonio |
| C10 | **`sescam-analytics`** | Statistics, dashboards and operational metrics (read-only). | Alba |

`sescam-common`, `sescam-server-app` and `sescam-client-app`: Patricia.

### Entities & Interfaces per Domain Module (Analysis Workshop)

In accordance with **ADR-014**, every domain entity belongs exclusively to one module. Cross-module collaboration occurs strictly through the public interfaces and DTOs exposed in `sescam-common`.

| Id | Module | Entities Owned | Interfaces Offered (in `sescam-common`) | Module Owner |
| :---: | :--- | :--- | :--- | :--- |
| **C1** | `sescam-security` | `User`, `Role`, `Permission`, `AuditEvent` | `AuthService`, `AccessControlService`, `AuditService` | Antonio |
| **C2** | `sescam-catalogue` | `ExamType`, `Protocol`, `Guideline`, `BookingPolicy`, `TriageTier`, `Parameter` | `CatalogueService`, `PolicyService` | Antonio |
| **C3** | `sescam-schedules` | `TimeSlot`, `Schedule`, `Room`, `Equipment`, `EquipmentAvailability`, `OperatingHours`, `Modality`, `TechnicianShift` | `ScheduleService`, `RoomService`, `EquipmentService`, `TechnicianShiftService` | Åsta |
| **C4** | `sescam-orders` | `DiagnosticOrder`, `SurveillancePlan`, `OrderStatus`, `PriorityLevel`, `SafetyCheckResult`, `SafetyOverride` | `OrderService`, `SurveillanceService` | Victoria |
| **C5** | `sescam-admissions` | `Booking`, `WaitlistEntry`, `Worklist` | `BookingService`, `WaitlistService`, `WorklistService` | Rafa |
| **C6** | `sescam-patients` | `Patient`, `PatientDemographic`, `ClinicalHistoryRecord`, `HistoryRecord`, `ContactInfo`, `Address`, `EmergencyContact` | `PatientService`, `ClinicalHistoryService`, `ContactService` | Åsta |
| **C7** | `sescam-diagnostics` | `ProcedureExecution`, `DiagnosticReport`, `ReportAddendum`, `DicomStudyRef`, `ClinicalIncident`, `RadiationDoseLog`, `ContrastAdministration` | `ExecutionService`, `ReportService` | Victoria |
| **C8** | `sescam-communication` | `Notification`, `PatientIncident`, `Survey` | `NotificationService`, `IncidentService`, `SurveyService` | Alba |
| **C9** | `sescam-integration` | `IntegrationEndpoint` | `SsoGateway`, `EhrGateway`, `PacsGateway`, `MessagingGateway` | Antonio |
| **C10** | `sescam-analytics` | *None (read-only aggregations)* | `AnalyticsService` | Alba |

### Applications

- **`sescam-server-app`:** Server assembly: API, configuration, and database.
- **`sescam-client-app`:** A single client application with role-based views for patients, physicians, admissions, and administrators.

### Rationale

The domain components follow the core processes named in the course specification: order entry, appointment scheduling, procedure execution and diagnostic reporting, plus analytics. They are supported by catalogue, security, communication, and integration components. Patients (`sescam-patients`) and schedules (`sescam-schedules`) have their own modules since 18/11: this removes the dependency cycle between orders and admissions and stops admissions from carrying a third of the hours; bookings, waitlist and worklist stay in `sescam-admissions`. `sescam-integration` isolates the highest-risk external protocols (DICOM, HL7, FHIR) and lets the rest of the system be tested against simulated external systems. `sescam-common` holds all interfaces in one place: “The Engineer designs the Interfaces; the AI implements the Contracts.”

### Architecture Rules

1. Domain components depend only on `sescam-common`, never on each other. They collaborate through interfaces in `sescam-common`, and `sescam-server-app` wires the implementations.
2. **Dependency inversion for external systems:** Interfaces to external systems are defined in `sescam-common`, implemented by `sescam-integration`, and used by domain components only through those interfaces.
3. **Versioning (SemVer 2.0.0):**
   - Every use case raises the version of one domain component (its titular module): `1.0.0` with its first use case, then one minor version per use case.
   - `sescam-parent`, `sescam-common`, `sescam-server-app`, and `sescam-client-app` go up once per iteration: `0.1.0`, `0.2.0`, `0.3.0`, and `0.4.0` after Iterations 1 to 4, and `1.0.0` in Iteration N.
4. A component is created with its first use case, not before (for example, `sescam-communication` in Iteration 3 and `sescam-analytics` in Iteration 4). Until then, other components call its interface in `sescam-common` with a no-op implementation.
5. The clinical hand-offs (order → booking → execution → notification) may use events, e.g. orders publishes "order created" instead of calling admissions.

---

## [DEPRECATED] Decisions replaced on 18/11/2026

The items below were valid until the team meeting of 18/11/2026. They are kept for traceability; do not apply them. Each one says why it was deprecated and what replaces it ([DECISIONS18-11.md](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS18-11.md)).

<details>
<summary><b>[DEPRECATED] Eight domain components (structure of 13/11)</b></summary>

*Reason:* patient records and schedules lived inside `sescam-admissions`, which then carried about a third of all hours and created a dependency cycle (orders needs patients, admissions needs orders). On 18/11 they were split into `sescam-patients` (C6) and `sescam-schedules` (C3), and room and modality operating hours moved from catalogue to schedules (still to be confirmed). Replaced by ADR-014.

| Component | Responsibilities |
| :--- | :--- |
| **`sescam-security`** | SSO login, users, roles and permissions, audit log. |
| **`sescam-catalogue`** | Examination types, protocols and clinical guidelines, scheduling policies, triage tiers, system parameters, room and modality operating hours. |
| **`sescam-admissions`** | Patient registration, modification and discharge; physician and staff schedules and slots; waitlist and priority; bookings; daily worklist; patient appointment self-service. |
| **`sescam-orders`** | Diagnostic procedure prescription, periodic follow-ups, order status. |
| **`sescam-diagnostics`** | Procedure execution, clinical incidents, diagnostic reports and medical images. |
| **`sescam-communication`** | Notifications and reminders, patient incident reports, satisfaction surveys. |
| **`sescam-integration`** | Adapters to external systems: EHR/HCE (HL7/FHIR), RIS/PACS (DICOM), patient admission system, corporate SSO. |
| **`sescam-analytics`** | Statistics and operational reports (read-only). |

Old rationale: "Patient management belongs to `sescam-admissions` because hospital Admission, Discharge, Transfer owns patient registration and discharge; schedules, waitlist, bookings, and worklist are part of the same workflow."

</details>

<details>
<summary><b>[DEPRECATED] Versioning rules until 18/11</b></summary>

*Reason:* domain modules now get `1.0.0` with their first use case (a use case delivered with its tests is a complete, usable piece of the module), and `sescam-common` goes up once per iteration together with the applications, so its version can be planned in advance. Replaced by ADR-016.

   - Each component has its own version; its minor version increases when it delivers a use case.
   - `sescam-common`'s minor version increases when its interfaces change, at most once per iteration.
   - `sescam-parent`, `sescam-server-app`, and `sescam-client-app` carry the overall build version: `0.1.0`, `0.2.0`, `0.3.0`, and `0.4.0` after Iterations 1 to 4, and `1.0.0` in Iteration N.

</details>

<details>
<summary><b>[DEPRECATED] Branching model until 18/11</b></summary>

*Reason:* the intermediate `features` branch and the personal branches were deleted on 18/11 to clean up the repository. Feature branches now go straight into `develop`, one per use-case slice (`feature/<module>-<version>-<UC>-server|client`), and each iteration ends with a `release/itN` branch merged into `main`. Replaced by ADR-017.

- **Git Flow & Branching Model:** Single-issue traceability, peer-reviewed Pull Requests into `features` / `develop`, and protection of the `main` branch.

</details>


---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>
