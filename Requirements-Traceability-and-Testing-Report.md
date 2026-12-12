# Requirements Traceability Matrix & Testing Report (v1.0.1)

**Project:** SESCAM Comprehensive Radiodiagnostics and Medical Imaging Management System (`ISO26-ISO2-A1.01`)   
**Scope:** All **23 Use Cases** realizing all **77 Functional Requirements** across **10 domain modules (`C1`–`C10`)**, `sescam-common`, `sescam-server-app`, and `sescam-client-app`.

---

## 1. Requirements Traceability Matrix (FR → UC → Module → Code → Release)

| UC | Functional Requirements | It | Module & Released Version | Issue | Key Components Implemented (Server / Client) | Status |
| :--- | :--- | :-: | :--- | :-: | :--- | :---: |
| **`UC-ADM-01`** | `FR-ADM-01`..`06` | 1 | `sescam-catalogue` (`C2`, `v1.0.0` → `v1.1.0`) | [#44](https://github.com/paticama/ISO26-ISO2-A1.01/issues/44) | `CatalogueServiceImpl`, `PolicyServiceImpl`, `ConfigurationRestController`, `ConfigurationViewController` | Released |
| **`UC-ADM-02`** | `FR-ADM-07`..`10` | 1 | `sescam-security` (`C1`, `v1.0.0` → `v1.2.0`) | [#50](https://github.com/paticama/ISO26-ISO2-A1.01/issues/50) | `RoleAdministrationServiceImpl`, `RoleBasedAccessControlService` (`ADR-021`, [#252](https://github.com/paticama/ISO26-ISO2-A1.01/pull/252)), `RoleAdministrationController`, `RoleAdminViewController` | Released |
| **`UC-ADM-03`** | `FR-ADM-11`..`15` | 1 | `sescam-security` (`C1`, `v1.1.0` → `v1.2.0`) | [#54](https://github.com/paticama/ISO26-ISO2-A1.01/issues/54) | `AuditServiceImpl`, `AuditQueryServiceImpl`, `AuditRestController`, `AuditViewController` | Released |
| **`UC-ADM-04`** | `FR-ADM-16`..`21` | 1 | `sescam-integration` (`C9`, `v1.0.0`) | [#59](https://github.com/paticama/ISO26-ISO2-A1.01/issues/59) | `IntegrationServiceImpl`, `IntegrationRestController`, `IntegrationViewController` | Released |
| **`UC-AAD-01`** | `FR-AAD-01`..`04` | 1 | `sescam-patients` (`C6`, `v1.0.0`) | [#84](https://github.com/paticama/ISO26-ISO2-A1.01/issues/84) | `PatientServiceImpl`, `PatientRestController`, `PatientViewController` | Released |
| **`UC-AAD-02`** | `FR-AAD-04`..`07` | 2 | `sescam-schedules` (`C3`, `v1.0.0` → `v1.1.0`) | [#85](https://github.com/paticama/ISO26-ISO2-A1.01/issues/85) | `ScheduleServiceImpl`, `ScheduleRestController`, `ScheduleViewController` (+ [#191](https://github.com/paticama/ISO26-ISO2-A1.01/issues/191) fixes in [#247](https://github.com/paticama/ISO26-ISO2-A1.01/pull/247)) | Released |
| **`UC-AAD-05`** | `FR-AAD-12` | 2 | `sescam-admissions` (`C5`, `v1.0.0` → `v1.4.1`) | [#88](https://github.com/paticama/ISO26-ISO2-A1.01/issues/88) | `BookingServiceImpl`, `ExecutionOutcomeListenerImpl`, `BookingRestController`, `BookingViewController` | Released |
| **`UC-PHY-01`** | `FR-PHY-01`..`03` | 2 | `sescam-orders` (`C4`, `v1.0.0` → `v1.3.0`) | [#19](https://github.com/paticama/ISO26-ISO2-A1.01/issues/19) | `OrderServiceImpl`, `SafetyRules`, `OrderRestController`, `OrderViewController` (+ [#225](https://github.com/paticama/ISO26-ISO2-A1.01/pull/225) C4→C5 wiring) | Released |
| **`UC-PHY-04`** | `FR-PHY-12`..`16` | 2 | `sescam-diagnostics` (`C7`, `v1.1.0` → `v1.2.0`) | [#22](https://github.com/paticama/ISO26-ISO2-A1.01/issues/22) | `DiagnosticReportingServiceImpl`, `DiagnosticReportRestController`, `DiagnosticReportViewController` | Released |
| **`UC-PHY-05`** | `FR-PHY-09`..`11`, `17` | 2 | `sescam-diagnostics` (`C7`, `v1.0.0` → `v1.2.0`) | [#23](https://github.com/paticama/ISO26-ISO2-A1.01/issues/23) | `ProcedureExecutionServiceImpl`, `ExecutionRules`, `ExecutionRestController`, `ExecutionViewController` (+ [#188](https://github.com/paticama/ISO26-ISO2-A1.01/issues/188) in [#233](https://github.com/paticama/ISO26-ISO2-A1.01/pull/233)/[#253](https://github.com/paticama/ISO26-ISO2-A1.01/pull/253)) | Released |
| **`UC-PAT-01`** | `FR-PAT-01`..`05`, `10` | 2 | `sescam-admissions` (`C5`, `v1.1.0` → `v1.4.1`) | [#102](https://github.com/paticama/ISO26-ISO2-A1.01/issues/102) | `PatientAppointmentServiceImpl`, `PatientAppointmentRestController`, `PatientAppointmentViewController` | Released |
| **`UC-AAD-03`** | `FR-AAD-10`, `11` | 3 | `sescam-admissions` (`C5`, `v1.4.0` → `v1.4.1`) | [#86](https://github.com/paticama/ISO26-ISO2-A1.01/issues/86) | `WaitlistServiceImpl`, `WaitlistOrdering`, `WaitlistRestController`, `WaitlistViewController` | Released |
| **`UC-AAD-04`** | `FR-AAD-08` | 3 | `sescam-admissions` (`C5`, `v1.3.0` → `v1.4.1`) | [#87](https://github.com/paticama/ISO26-ISO2-A1.01/issues/87) | `WorklistServiceImpl`, `WorklistRestController`, `WorklistViewController` (+ [#226](https://github.com/paticama/ISO26-ISO2-A1.01/pull/226) date fix) | Released |
| **`UC-PHY-02`** | `FR-PHY-04`, `05` | 3 | `sescam-orders` (`C4`, `v1.1.0` → `v1.3.0`) | [#20](https://github.com/paticama/ISO26-ISO2-A1.01/issues/20) | `SurveillanceServiceImpl`, `SurveillanceRestController`, `SurveillanceViewController` | Released |
| **`UC-PHY-03`** | `FR-PHY-06`..`08` | 3 | `sescam-orders` (`C4`, `v1.2.0` → `v1.3.0`) | [#21](https://github.com/paticama/ISO26-ISO2-A1.01/issues/21) | `OrderTrackingServiceImpl`, `OrderStatusEventBridge`, `BookingServiceOrderGateway`, `OrderTrackingRestController` | Released |
| **`UC-PAT-02`** | `FR-PAT-11`..`13` | 3 | `sescam-diagnostics` (`C7`, `v1.2.0`) | [#106](https://github.com/paticama/ISO26-ISO2-A1.01/issues/106) | `PatientHistoryServiceImpl`, `PatientHistoryRestController`, `PatientHistoryViewController` | Released |
| **`UC-PAT-03`** | `FR-PAT-06`..`09` | 3 | `sescam-communication` (`C8`, `v1.0.0` → `v1.2.0`) | [#105](https://github.com/paticama/ISO26-ISO2-A1.01/issues/105) | `NotificationServiceImpl`, `NotificationRestController`, `NotificationViewController` | Released |
| **`UC-PAT-05`** | `FR-PAT-14` | 3 | `sescam-communication` (`C8`, `v1.1.0` → `v1.2.0`) | [#103](https://github.com/paticama/ISO26-ISO2-A1.01/issues/103) | `PatientIncidentServiceImpl`, `PatientCareItemGatewayAdapter`, `PatientIncidentRestController`, `PatientIncidentViewController` | Released |
| **`UC-AAD-06`** | `FR-AAD-09` | 4 | `sescam-analytics` (`C10`, `v1.0.0` → `v1.2.0`) | [#89](https://github.com/paticama/ISO26-ISO2-A1.01/issues/89) | `OperationalReportServiceImpl`, `OperationalMetricsCalculator`, `OperationalReportingDataAdapter`, `OperationalReportRestController`, `OperationalReportViewController` | Released |
| **`UC-ADM-05`** | `FR-ADM-22`..`26` | 4 | `sescam-analytics` (`C10`, `v1.2.0`) | [#65](https://github.com/paticama/ISO26-ISO2-A1.01/issues/65) | `UsageStatisticsServiceImpl` (`ADR-020`), `AuditTrailUsageEventSource`, `UsageStatisticsRestController`, `UsageStatisticsViewController` | Released |
| **`UC-PHY-06`** | `FR-PHY-18`..`20` | 4 | `sescam-analytics` (`C10`, `v1.2.0`) | [#24](https://github.com/paticama/ISO26-ISO2-A1.01/issues/24) | `OperationalMetricsServiceImpl`, `OrderMetricsCalculator`, `OrderMetricsDataAdapter`, `OperationalMetricsRestController`, `OperationalMetricsViewController` | Released |
| **`UC-PAT-04`** | `FR-PAT-16`..`19` | 4 | `sescam-orders` (`C4`, `v1.3.0`) + `C2` (`v1.0.1`) | [#101](https://github.com/paticama/ISO26-ISO2-A1.01/issues/101) | `PatientFollowUpServiceImpl`, `ClinicalGuidelineService` (`C2`), `PatientFollowUpRestController`, `PatientFollowUpViewController` (+ [#249](https://github.com/paticama/ISO26-ISO2-A1.01/pull/249) C5 link) | Released |
| **`UC-PAT-06`** | `FR-PAT-15` | 4 | `sescam-communication` (`C8`, `v1.2.0`) | [#104](https://github.com/paticama/ISO26-ISO2-A1.01/issues/104) | `SatisfactionSurveyServiceImpl`, `SatisfactionSurveyRestController`, `SatisfactionSurveyViewController` | Released |

> **Summary:** **23 / 23 Use Cases (100%)** and **77 / 77 Functional Requirements (100%)** are implemented, verified with automated tests, and released on `main` (`v1.0.1`).  
> *Note on Authentication/Login:* Corporate SSO login is delegated to external actor `C9` (`UC-ADM-04`, `ADR-021`); no separate Login UC is part of the 23-UC scope. Unified RBAC against real C1 user accounts was completed in [PR #252](https://github.com/paticama/ISO26-ISO2-A1.01/pull/252) (`sescam-security v1.2.0`, `ADR-021`).

---

## 2. Automated Testing & Coverage Report (Maven Surefire + JaCoCo)

Verified at Iteration 4 feature freeze (`release/it4`, `069867f`) and maintained through Transition (`v1.0.0` / `v1.0.1`, `5ab5b5f`):

| Module | Component | Released Tag (`main`) | Automated Tests (Surefire) | JaCoCo Line Coverage | SQA Gate (≥ 80%) |
| :--- | :---: | :--- | :---: | :---: | :---: |
| `sescam-common` | Contracts | `sescam-common-v1.0.1` | 83 | **82.5%** | PASS |
| `sescam-security` | C1 | `sescam-security-v1.2.0` | 51 | **99.6%** | PASS |
| `sescam-catalogue` | C2 | `sescam-catalogue-v1.1.0` | 12 | **100.0%** | PASS |
| `sescam-schedules` | C3 | `sescam-schedules-v1.1.0` | 44 | **99.5%** | PASS |
| `sescam-orders` | C4 | `sescam-orders-v1.3.0` | 92 | **97.1%** | PASS |
| `sescam-admissions` | C5 | `sescam-admissions-v1.4.1` | 106 | **93.8%** | PASS |
| `sescam-patients` | C6 | `sescam-patients-v1.0.0` | 17 | **93.3%** | PASS |
| `sescam-diagnostics` | C7 | `sescam-diagnostics-v1.2.0` | 48 | **97.7%** | PASS |
| `sescam-communication` | C8 | `sescam-communication-v1.2.0` | 75 | **93.6%** | PASS |
| `sescam-integration` | C9 | `sescam-integration-v1.0.0` | 45 | **96.4%** | PASS |
| `sescam-analytics` | C10 | `sescam-analytics-v1.2.0` | 132 | **97.4%** | PASS |
| `sescam-server-app` | Server | `sescam-server-app-v1.0.1` | 177 | **90.1%** | PASS |
| `sescam-client-app` | Client | `sescam-client-app-v1.0.1` | 445 | **93.3%** | PASS |
| **TOTAL (13 modules)** | **Full Reactor** | **`sescam-parent-v1.0.1`** | **1,327+ (0 failures)** | **82.5% – 100.0%** | **13 / 13 PASS** |

*(Additional RBAC and client-app tests were added in Transition PRs [#252](https://github.com/paticama/ISO26-ISO2-A1.01/pull/252) and [#253](https://github.com/paticama/ISO26-ISO2-A1.01/pull/253), keeping 0 failures and ≥ 80% coverage across all 13 modules.)*

---

## 3. Complete Module Dependency Map (All 13 Modules)

All 10 domain modules (`C1`–`C10`) have **zero direct Maven dependencies on each other** — they depend strictly on `sescam-common` (`ADR-003`). Cross-module adapters, wiring, and event bridges live exclusively inside `sescam-server-app` (`ADR-014`).

| Module | Component | Owner | Depends On (Compile / Runtime Ports) | Used By (Consumers) | Purpose / Provided Capabilities |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **`sescam-common`** | Contracts | Patricia | None (pure Java contracts & DTOs) | **All 12 modules** (`C1`–`C10`, `server-app`, `client-app`) | Shared DTOs, domain events, error codes, `AccessControlService`, `AuditService`, and cross-module port interfaces (`ADR-003`, `ADR-014`). |
| **`sescam-security`** | **C1** | Antonio | `sescam-common` | **All modules (`C2`–`C10`)**, `sescam-server-app` | Unified RBAC (`RoleBasedAccessControlService`, `ADR-021`) and immutable audit logging/querying (`AuditService`, `NFR-11`). |
| **`sescam-catalogue`** | **C2** | Antonio | `sescam-common`, C1 (RBAC & Audit) | **C4**, **C5**, `sescam-server-app` | Exam catalogue, rooms, modalities, clinical policies, preparation instructions, and clinical guidelines (`UC-ADM-01`, `UC-PAT-04`). |
| **`sescam-schedules`** | **C3** | Åsta | `sescam-common`, C1 (RBAC & Audit) | **C5**, **C10**, `sescam-server-app` | Room schedules, calendar availability, atomic slot reservation & release (`UC-AAD-02`). |
| **`sescam-orders`** | **C4** | Victoria | `sescam-common`, C1, C2, C5, C9 | **C5**, **C7**, **C10**, `sescam-server-app` | Diagnostic procedure ordering, clinical safety rules, surveillance, order tracking, and patient follow-ups (`UC-PHY-01..03`, `UC-PAT-04`). |
| **`sescam-admissions`** | **C5** | Rafa | `sescam-common`, C1, C2, C3, C4, C6, C8 | **C4**, **C7**, **C8**, **C10**, `sescam-server-app` | Appointment booking, patient portal appointments, worklist, waitlist prioritization, and execution outcome sync (`UC-AAD-03..05`, `UC-PAT-01`). |
| **`sescam-patients`** | **C6** | Åsta | `sescam-common`, C1 (RBAC & Audit) | **C5**, `sescam-server-app` | Patient registry, demographic lookup, and scheduling eligibility verification (`UC-AAD-01`). |
| **`sescam-diagnostics`** | **C7** | Victoria | `sescam-common`, C1, C4, C5, C8, C9 | **C4**, **C5**, **C8**, `sescam-server-app` | Procedure execution & incident recording, diagnostic reporting, and patient diagnostic history (`UC-PHY-04`, `UC-PHY-05`, `UC-PAT-02`). |
| **`sescam-communication`** | **C8** | Alba | `sescam-common`, C1, C5, C7 | **C5**, **C7**, `sescam-server-app` | Patient notifications (booking/report events), patient incident reporting, and satisfaction surveys (`UC-PAT-03`, `UC-PAT-05`, `UC-PAT-06`). |
| **`sescam-integration`** | **C9** | Antonio | `sescam-common`, C1 (RBAC & Audit) | **C4**, **C7**, `sescam-server-app` | External system gateways and configuration (PACS/DICOM, HL7/FHIR EHR safety & external reports, Corporate SSO) (`UC-ADM-04`). |
| **`sescam-analytics`** | **C10** | Alba | `sescam-common`, C1, C3, C4, C5 | `sescam-server-app` | Read-only operational reports, audit-trail usage statistics (`ADR-020`), and physician order metrics (`UC-AAD-06`, `UC-ADM-05`, `UC-PHY-06`). |
| **`sescam-server-app`** | **Server** | Patricia | `sescam-common` + **all 10 domain modules (`C1`–`C10`)** | `sescam-client-app` (via HTTP/JSON REST API) | Spring Boot composition root: REST controllers, Spring `@Configuration` wiring, cross-module adapters, and event bridges (`ADR-002`, `ADR-014`). |
| **`sescam-client-app`** | **Client** | Patricia | `sescam-common` + HTTP REST (`sescam-server-app`) | End users (Admin, Admissions, Physician, Patient) | Thin Spring MVC + Thymeleaf web UI (`ADR-001`, `ADR-004`): zero domain logic; communicates exclusively with `sescam-server-app` over REST. |

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>
