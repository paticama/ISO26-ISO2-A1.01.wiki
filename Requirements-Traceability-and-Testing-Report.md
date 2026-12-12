# Requirements Traceability Matrix & Testing Report (v1.0.1)

**Project:** SESCAM Comprehensive Radiodiagnostics and Medical Imaging Management System (`ISO26-ISO2-A1.01`)  
**Baseline Verified:** `main` (`5ab5b5f`, Release `v1.0.1` — 12/12/2026)  
**Scope:** All **23 Use Cases** realizing all **77 Functional Requirements** across **10 domain modules (`C1`–`C10`)**, `sescam-common`, `sescam-server-app`, and `sescam-client-app`.

---

## 1. Requirements Traceability Matrix (FR → UC → Module → Code → Release)

| UC | Functional Requirements | It | Module & Released Version | Issue | Key Components Implemented (Server / Client) | Status |
| :--- | :--- | :-: | :--- | :-: | :--- | :---: |
| **`UC-ADM-01`** | `FR-ADM-01`..`06` | 1 | `sescam-catalogue` (`C2`, `v1.0.0` → `v1.1.0`) | `#44` | `CatalogueServiceImpl`, `PolicyServiceImpl`, `ConfigurationRestController`, `ConfigurationViewController` | Released |
| **`UC-ADM-02`** | `FR-ADM-07`..`10` | 1 | `sescam-security` (`C1`, `v1.0.0` → `v1.2.0`) | `#50` | `RoleAdministrationServiceImpl`, `RoleBasedAccessControlService` (`ADR-021`), `RoleAdministrationController`, `RoleAdminViewController` | Released |
| **`UC-ADM-03`** | `FR-ADM-11`..`15` | 1 | `sescam-security` (`C1`, `v1.1.0` → `v1.2.0`) | `#54` | `AuditServiceImpl`, `AuditQueryServiceImpl`, `AuditRestController`, `AuditViewController` | Released |
| **`UC-ADM-04`** | `FR-ADM-16`..`21` | 1 | `sescam-integration` (`C9`, `v1.0.0`) | `#59` | `IntegrationServiceImpl`, `IntegrationRestController`, `IntegrationViewController` | Released |
| **`UC-AAD-01`** | `FR-AAD-01`..`04` | 1 | `sescam-patients` (`C6`, `v1.0.0`) | `#84` | `PatientServiceImpl`, `PatientRestController`, `PatientViewController` | Released |
| **`UC-AAD-02`** | `FR-AAD-04`..`07` | 2 | `sescam-schedules` (`C3`, `v1.0.0` → `v1.1.0`) | `#85` | `ScheduleServiceImpl`, `ScheduleRestController`, `ScheduleViewController` (+ `#191` fixes in `#247`) | Released |
| **`UC-AAD-05`** | `FR-AAD-12` | 2 | `sescam-admissions` (`C5`, `v1.0.0` → `v1.4.1`) | `#88` | `BookingServiceImpl`, `ExecutionOutcomeListenerImpl`, `BookingRestController`, `BookingViewController` | Released |
| **`UC-PHY-01`** | `FR-PHY-01`..`03` | 2 | `sescam-orders` (`C4`, `v1.0.0` → `v1.3.0`) | `#19` | `OrderServiceImpl`, `SafetyRules`, `OrderRestController`, `OrderViewController` (+ `#225` C4→C5 wiring) | Released |
| **`UC-PHY-04`** | `FR-PHY-12`..`16` | 2 | `sescam-diagnostics` (`C7`, `v1.1.0` → `v1.2.0`) | `#22` | `DiagnosticReportingServiceImpl`, `DiagnosticReportRestController`, `DiagnosticReportViewController` | Released |
| **`UC-PHY-05`** | `FR-PHY-09`..`11`, `17` | 2 | `sescam-diagnostics` (`C7`, `v1.0.0` → `v1.2.0`) | `#23` | `ProcedureExecutionServiceImpl`, `ExecutionRules`, `ExecutionRestController`, `ExecutionViewController` (+ `#188` in `#233`/`#253`) | Released |
| **`UC-PAT-01`** | `FR-PAT-01`..`05`, `10` | 2 | `sescam-admissions` (`C5`, `v1.1.0` → `v1.4.1`) | `#102` | `PatientAppointmentServiceImpl`, `PatientAppointmentRestController`, `PatientAppointmentViewController` | Released |
| **`UC-AAD-03`** | `FR-AAD-10`, `11` | 3 | `sescam-admissions` (`C5`, `v1.4.0` → `v1.4.1`) | `#86` | `WaitlistServiceImpl`, `WaitlistOrdering`, `WaitlistRestController`, `WaitlistViewController` | Released |
| **`UC-AAD-04`** | `FR-AAD-08` | 3 | `sescam-admissions` (`C5`, `v1.3.0` → `v1.4.1`) | `#87` | `WorklistServiceImpl`, `WorklistRestController`, `WorklistViewController` (+ `#226` date fix) | Released |
| **`UC-PHY-02`** | `FR-PHY-04`, `05` | 3 | `sescam-orders` (`C4`, `v1.1.0` → `v1.3.0`) | `#20` | `SurveillanceServiceImpl`, `SurveillanceRestController`, `SurveillanceViewController` | Released |
| **`UC-PHY-03`** | `FR-PHY-06`..`08` | 3 | `sescam-orders` (`C4`, `v1.2.0` → `v1.3.0`) | `#21` | `OrderTrackingServiceImpl`, `OrderStatusEventBridge`, `BookingServiceOrderGateway`, `OrderTrackingRestController` | Released |
| **`UC-PAT-02`** | `FR-PAT-11`..`13` | 3 | `sescam-diagnostics` (`C7`, `v1.2.0`) | `#106` | `PatientHistoryServiceImpl`, `PatientHistoryRestController`, `PatientHistoryViewController` | Released |
| **`UC-PAT-03`** | `FR-PAT-06`..`09` | 3 | `sescam-communication` (`C8`, `v1.0.0` → `v1.2.0`) | `#105` | `NotificationServiceImpl`, `NotificationRestController`, `NotificationViewController` | Released |
| **`UC-PAT-05`** | `FR-PAT-14` | 3 | `sescam-communication` (`C8`, `v1.1.0` → `v1.2.0`) | `#103` | `PatientIncidentServiceImpl`, `PatientCareItemGatewayAdapter`, `PatientIncidentRestController`, `PatientIncidentViewController` | Released |
| **`UC-AAD-06`** | `FR-AAD-09` | 4 | `sescam-analytics` (`C10`, `v1.0.0` → `v1.2.0`) | `#89` | `OperationalReportServiceImpl`, `OperationalMetricsCalculator`, `OperationalReportingDataAdapter`, `OperationalReportRestController`, `OperationalReportViewController` | Released |
| **`UC-ADM-05`** | `FR-ADM-22`..`26` | 4 | `sescam-analytics` (`C10`, `v1.2.0`) | `#65` | `UsageStatisticsServiceImpl` (`ADR-020`), `AuditTrailUsageEventSource`, `UsageStatisticsRestController`, `UsageStatisticsViewController` | Released |
| **`UC-PHY-06`** | `FR-PHY-18`..`20` | 4 | `sescam-analytics` (`C10`, `v1.2.0`) | `#24` | `OperationalMetricsServiceImpl`, `OrderMetricsCalculator`, `OrderMetricsDataAdapter`, `OperationalMetricsRestController`, `OperationalMetricsViewController` | Released |
| **`UC-PAT-04`** | `FR-PAT-16`..`19` | 4 | `sescam-orders` (`C4`, `v1.3.0`) + `C2` (`v1.0.1`) | `#101` | `PatientFollowUpServiceImpl`, `ClinicalGuidelineService` (`C2`), `PatientFollowUpRestController`, `PatientFollowUpViewController` (+ `#249` C5 link) | Released |
| **`UC-PAT-06`** | `FR-PAT-15` | 4 | `sescam-communication` (`C8`, `v1.2.0`) | `#104` | `SatisfactionSurveyServiceImpl`, `SatisfactionSurveyRestController`, `SatisfactionSurveyViewController` | Released |

> **Summary:** **23 / 23 Use Cases (100%)** and **77 / 77 Functional Requirements (100%)** are implemented, verified with automated tests, and released on `main` (`v1.0.1`).  
> *Note on Authentication/Login:* Corporate SSO login is delegated to external actor `C9` (`UC-ADM-04`, `ADR-021`); no separate Login UC is part of the 23-UC scope. Unified RBAC against real C1 user accounts was completed in `PR #252` (`sescam-security v1.2.0`, `ADR-021`).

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

*(Additional RBAC and client-app tests were added in Transition PRs `#252` and `#253`, keeping 0 failures and ≥ 80% coverage across all 13 modules.)*

---

## 3. Module Dependency Map (Who Depends on Whom)

All domain modules depend **only** on `sescam-common` (`ADR-003`). Cross-module orchestration and event bridges live exclusively in `sescam-server-app` (`ADR-014`):

| Consumer Module | Depends On (via `sescam-common` ports) | Purpose |
| :--- | :--- | :--- |
| **All Modules (C2–C10)** | **C1 (`sescam-security`)** — Owner: Antonio | Unified RBAC (`AccessControlService`, `ADR-021`) and immutable audit logging (`AuditService`, `NFR-11`). |
| **C4 (`sescam-orders`)** — Owner: Victoria | **C2 (`catalogue`)**, **C5 (`admissions`)**, **C9 (`integration`)** | Exam catalogue & clinical guidelines (C2), booking release & status sync (C5, `PR #225`/`#249`), EHR safety port (C9). |
| **C5 (`sescam-admissions`)** — Owner: Rafa | **C2 (`catalogue`)**, **C3 (`schedules`)**, **C4 (`orders`)**, **C6 (`patients`)**, **C8 (`communication`)** | Preparation instructions (C2), atomic slot reservation (C3), pending orders (C4, `PR #225`), patient eligibility (C6), booking notifications (C8). |
| **C7 (`sescam-diagnostics`)** — Owner: Victoria | **C4 (`orders`)**, **C5 (`admissions`)**, **C8 (`communication`)**, **C9 (`integration`)** | Booked procedures enriched with C4 metadata (`BookingScheduledProcedureGateway`, `PR #225`), execution outcomes back to C4/C5 (`ExecutionOutcomeListener`), report notifications (C8), PACS/FHIR ports (C9). |
| **C8 (`sescam-communication`)** — Owner: Alba | **C5 (`admissions`)**, **C7 (`diagnostics`)** | Subscribes to booking & report availability events; links patient incidents to appointments/procedures (`PatientCareItemGatewayAdapter`). |
| **C10 (`sescam-analytics`)** — Owner: Alba | **C1 (`security`)**, **C3 (`schedules`)**, **C4 (`orders`)**, **C5 (`admissions`)** | Read-only operational reports (`UC-AAD-06`), audit-trail usage statistics (`UC-ADM-05`, `ADR-020`), and physician order metrics (`UC-PHY-06`). |

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>