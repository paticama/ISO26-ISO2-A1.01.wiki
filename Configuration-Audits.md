# Configuration Audits

One configuration audit per iteration release, as the SCM plan says ([Planification](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Planification) §6.5). The newest audit is first.

---

## Iteration 1 (release of 20/11, audited 25/11)

> **Status: APPROVED** at the team meeting of 25/11/2026.

- **Planned date:** 20/11/2026 (end of Iteration 1)
- **Actual date:** 25/11/2026
- **Auditor:** Patricia Camacho Rivallo (coordinator)
- **Baseline audited:** `main` at commit `2b824df` (merge of PR #186, `release/it1`)
- **References:** `PLAN.md`, `PLAN18-11.md` §5–§8, `DECISIONS18-11.md` (ADR-013 to ADR-018)

### 1. Scope

The audit checks that the Iteration 1 release matches the plan: module versions, tags, branches and PRs, build and tests, use-case specifications, and documentation.

Use cases of Iteration 1: UC-ADM-01, UC-ADM-02, UC-ADM-03, UC-ADM-04, UC-AAD-01, and the Maven skeleton.

### 2. Results

| # | Check | Expected | Found | Result |
|---|-------|----------|-------|--------|
| 1 | Release date | Release on 20/11 | `release/it1` merged into `main` on 25/11 (PR #186) | ✗ Late |
| 2 | Domain module versions | security 1.1.0, catalogue 1.0.0, patients 1.0.0, integration 1.0.0 | Same | ✓ |
| 3 | Shared module versions | parent, common, server-app, client-app 0.1.0 | Were 0.1.0-SNAPSHOT; set to 0.1.0 in `release/it1` | ✓ Fixed during audit |
| 4 | Tags on `main` | One tag per module version, format `<module>-vX.Y.Z` | 8 tags on `2b824df` (see §4) | ✓ |
| 5 | Build | `mvn verify` passes | Failed: root POM listed 6 modules without a folder. Fixed in `release/it1`; now BUILD SUCCESS | ✓ Fixed during audit |
| 6 | Tests and coverage | All tests pass; JaCoCo line coverage ≥ 80% per module | 277 tests, 0 failures; JaCoCo check (LINE ≥ 0.80) met in all 7 modules | ✓ |
| 7 | Branch names | `feature/<module>-<version>-<UC>-server\|client` (ADR-017) | All It1 use-case branches follow it (the skeleton used `feature/parent-0.1.0-maven-skeleton`) | ✓ |
| 8 | No direct commits | Only merged PRs on `develop` and `main` | Only PR merges since 18/11 | ✓ |
| 9 | Peer review | Every PR approved by another member | Checked on GitHub: every It1 PR approved by a member other than its author, including #163 and #165 | ✓ |
| 10 | RADIT boxes in specs | All 5 boxes ticked for each It1 use case | 4 of 5 use cases complete; UC-ADM-01 only has Requirements and Analysis ticked | ✗ |
| 11 | Acceptance criteria in specs | Ticked when done | Not ticked in UC-ADM-02, UC-ADM-03, UC-ADM-04 | ✗ |
| 12 | Git Flow back-merge | `main` merged back into `develop` | Not done (postponed, see F7) | ✗ Pending |
| 13 | Wiki | Planification §6.5 matches `PLAN18-11.md` | §6.5 says "admissions" for 20/11; since 18/11 it is "patients" | ✗ |

Tests per module: common 23, security 51, catalogue 10, patients 17, integration 45, server-app 31, client-app 100.

### 3. Findings and actions

| Id | Finding | Action | Who | When |
|----|---------|--------|-----|------|
| F1 | Iteration 1 work was merged until 24/11 (UC-AAD-01 on 23/11, UC-ADM-02 client on 24/11), mixed with Iteration 2 work. The fixed time-box was not kept and no decision was recorded in the minutes. | Discuss in the retrospective. From now on, record in the minutes any use case that moves to the next iteration. | All, Åsta (minutes) | 26/11 |
| F2 | Shared modules were still 0.1.0-SNAPSHOT and the root POM listed modules that did not exist, so the build failed. | Fixed in `release/it1`. Check versions and module list before each release. | Patricia | Each release |
| F3 | With JDK 27, 15 tests of `sescam-security` fail because the Mockito version of Spring Boot 3.4.0 does not support Java 27. The project targets Java 21. | Build with JDK 21 (or add `-Dnet.bytebuddy.experimental=true`). | All | – |
| F4 | `sescam-security` uses two Java packages: `com.sescam.radiodiagnostics.security` (UC-ADM-03) and `es.uclm.esi.sescam.security` (UC-ADM-02). | Choose one package and move the other code. | Antonio (owner of security) | It2 |
| F5 | UC-ADM-01 spec: Design, Implementation and Testing not ticked, although the code and tests are in the release. | Tick the boxes and link the diagrams. **Done 25/11** (PR #192, merged into `develop`; ADM-01 acceptance criteria ticked too). | Victoria | 27/11 |
| F6 | Acceptance criteria not ticked in UC-ADM-02, UC-ADM-03 and UC-ADM-04. | Tick each criterion that has a passing test. **Done 25/11:** ticked after the team accepted the It1 issues (PR #192, merged into `develop`). | Rafa, Alba, Patricia | 27/11 |
| F7 | `main` has not been merged back into `develop`. A plain merge would remove `sescam-orders` and `sescam-schedules` from the root POM. | Team decides when. When done: keep orders and schedules in the module list and set shared modules to 0.2.0-SNAPSHOT. | Patricia | Decide 26/11 |
| F8 | The 8 tags were created by the coordinator, not by the module owners (Antonio for security, catalogue and integration; Åsta for patients), as `PLAN18-11.md` §1 says. | Accepted for It1 to close the release. Module owners tag their modules from It2. | – | – |
| F9 | Wiki Planification §6.5 still says "admissions" for the 20/11 release. | Change it to "patients" (ADR-014). **Done 25/11** (old text kept as [DEPRECATED]). | Victoria (wiki) | 27/11 |

### 4. Baseline: tags of Iteration 1

All on commit `2b824df` of `main`:

- `sescam-parent-v0.1.0`
- `sescam-common-v0.1.0`
- `sescam-server-app-v0.1.0`
- `sescam-client-app-v0.1.0`
- `sescam-security-v1.1.0` (UC-ADM-02, UC-ADM-03)
- `sescam-catalogue-v1.0.0` (UC-ADM-01)
- `sescam-patients-v1.0.0` (UC-AAD-01)
- `sescam-integration-v1.0.0` (UC-ADM-04)

### 5. Other checks

- **Actual hours:** logged per member for Iterations 0 and 1 in `Project_Budget_v2.xlsx` (PR #180). ✓
- **Issues:** all It1 issues are closed and marked as done on the Kanban board (confirmed by the coordinator on 25/11). ✓
- **Minutes:** the last minutes are from 18/11 (Meeting #6). There is no record of the end of Iteration 1 (retrospective, actual vs estimated hours). To add in the minutes of 26/11.

### 6. Conclusion

The Iteration 1 baseline is in `main` with its tags, the build passes and the coverage target is met. The release was 5 days late, and there are documentation gaps (F5, F6, F9) and one pending Git Flow step (F7). None of them blocks Iteration 2.
