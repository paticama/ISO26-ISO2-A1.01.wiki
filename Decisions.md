# Architectural Decisions (ADRs)

In accordance with the software engineering principles of the project, all binding technical, architectural, and governance decisions are documented and version-controlled directly in the code repository to guarantee immediate visibility to all developers and enforce automated CI/CD checks.

---

## Central Decision Log

The official log of Architectural Decision Records is available in the root file of the repository:

👉 **[DECISIONS.md in Repository (develop branch)](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS.md)**

---

## Key Governed Domains
The ADR log establishes binding guardrails on:
1. **Component Architecture:** A root multi-module Maven project with shared contracts, eight domain components, and `sescam-server-app` and `sescam-client-app` applications, as detailed below.
2. **Clinical Standards Interoperability:** Adoption of HL7 FHIR for clinical order transactions and DICOM / DICOMweb protocols for radiological image retrieval and display.
3. **AI-Assisted Engineering Policy (GitHub Copilot):** Strict adherence to human verification, contract-first development, and prohibition of blind code generation.
4. **Git Flow & Branching Model:** Single-issue traceability, peer-reviewed Pull Requests into `features` / `develop`, and protection of the `main` branch.

## Approved Component Architecture

The approved structure is a root multi-module Maven project:

### Root and Shared Contracts

- **`sescam-parent`:** Root aggregator POM; its version is the overall build version.
- **`sescam-common`:** Contracts shared by client and server: interfaces, DTOs, and exceptions.

### Domain Components (Server)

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

### Applications

- **`sescam-server-app`:** Server assembly: API, configuration, and database.
- **`sescam-client-app`:** A single client application with role-based views for patients, physicians, admissions, and administrators.

### Rationale

The domain components follow the core processes named in the course specification: order entry, appointment scheduling, procedure execution and diagnostic reporting, plus analytics. They are supported by catalogue, security, communication, and integration components. Patient management belongs to `sescam-admissions` because hospital Admission, Discharge, Transfer owns patient registration and discharge; schedules, waitlist, bookings, and worklist are part of the same workflow. `sescam-integration` isolates the highest-risk external protocols (DICOM, HL7, FHIR) and lets the rest of the system be tested against simulated external systems. `sescam-common` holds all interfaces in one place: “The Engineer designs the Interfaces; the AI implements the Contracts.”

### Architecture Rules

1. Domain components depend only on `sescam-common`, never on each other. They collaborate through interfaces in `sescam-common`, and `sescam-server-app` wires the implementations.
2. **Dependency inversion for external systems:** Interfaces to external systems are defined in `sescam-common`, implemented by `sescam-integration`, and used by domain components only through those interfaces.
3. **Versioning (SemVer 2.0.0):**
   - Each component has its own version; its minor version increases when it delivers a use case.
   - `sescam-common`'s minor version increases when its interfaces change, at most once per iteration.
   - `sescam-parent`, `sescam-server-app`, and `sescam-client-app` carry the overall build version: `0.1.0` after Iteration 1, then `0.2.0`, `0.3.0`, `0.4.0`, and `0.5.0` after Iterations 2 to 5, and `1.0.0` in Iteration N.
4. A component is created with its first use case, not before (for example, `sescam-communication` in Iteration 4 and `sescam-analytics` in Iteration 5). Until then, other components call its interface in `sescam-common` with a no-op implementation.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>