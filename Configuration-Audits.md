# Configuration Audits

One configuration audit per iteration release, as the SCM plan says ([Planification](https://github.com/paticama/ISO26-ISO2-A1.01/wiki/Planification) §6.5). The newest audit is first.

---

## Iteration 4 (release of 11/12, audited 11/12)

> **Status: PENDING APPROVAL** by the team. The actions, owners and dates in §3 are proposals.

- **Planned date:** 11/12/2026 (end of Iteration 4, feature freeze)
- **Actual date:** 11/12/2026
- **Auditor:** Patricia Camacho Rivallo (coordinator)
- **Baseline audited:** `main` at commit `069867f` (merge of PR #250, `release/it4`)
- **Fixes after the release:** back-merge PR #251 (`main` → `develop`, shared modules to 1.0.0-SNAPSHOT), merged on 11/12 (`develop` commit `2641a1b`)
- **References:** `PLAN18-11.md` §4–§8, `DECISIONS18-11.md` (ADR-013 to ADR-019), Wiki Planification, Configuration Audits of Iterations 1 to 3

### 1. Scope

The audit checks that the Iteration 4 release matches the plan: module versions, tags, branches and PRs, build and tests, use-case specifications, issues and documentation. It also follows up the findings of Iteration 3.

Use cases of Iteration 4: UC-AAD-06, UC-ADM-05, UC-PHY-06, UC-PAT-04, UC-PAT-06. The release also includes the review follow-ups of UC-PHY-05 (#233) and UC-AAD-02 (#247), the clinical guidelines in catalogue (#243), ADR-019 (#246), the link between C4 follow-ups and C5 bookings (#249, closes #239), the It3 audit F8 criteria (#231) and the It3 hours (#232).

### 2. Results

| # | Check | Expected | Found | Result |
|---|-------|----------|-------|--------|
| 1 | Release date | Release on 11/12 | `release/it4` merged into `main` on 11/12 (PR #250, approved by Rafa) | ✓ |
| 2 | Domain module versions | analytics 1.2.0, orders 1.3.0, communication 1.2.0 | As planned. Also **catalogue 1.0.1**, not in the plan (see F1) | ✗ Differs from plan |
| 3 | Shared module versions | parent, common, server-app, client-app 0.4.0 | Were 0.4.0-SNAPSHOT; set to 0.4.0 in `release/it4` | ✓ |
| 4 | Tags on `main` | One tag per module version, format `<module>-vX.Y.Z` | 8 tags on `069867f` (see §5) | ✓ |
| 5 | Build | `mvn verify` passes | BUILD SUCCESS. The root POM lists all 13 modules (analytics added in It4) | ✓ |
| 6 | Tests and coverage | All tests pass; JaCoCo line coverage ≥ 80% per module | 1327 tests, 0 failures; coverage ≥ 80% in all 13 modules | ✓ |
| 7 | Branch names | `feature/<module>-<version>-<UC>-server\|client`, `release/itN`, `hotfix/*` | Use-case branches follow it. Exceptions: `docs/` (#232, #244, #246), `feature/it3-audit-F8-spec-criteria` (#231), `fix/server-239-…` (#249, new prefix), `chore/back-merge-it4` (#251). Wrong version in the name: `feature/diagnostics-1.0.2-…` (#233, C7 is 1.2.0), `feature/schedules-1.0.1-…` (#247, C3 stays 1.0.0, only client-app changed), `feature/analytics-1.1.0-ADM-05-…` (#234, #235, delivered in 1.2.0) | ✗ Partial |
| 8 | No direct commits | Only merged PRs on `develop` and `main` | Only PR merges since 04/12 | ✓ |
| 9 | Peer review | Every PR approved by another member | 20 PRs into `develop` or `main` (#229–#234, #236, #237, #241, #242, #244–#250): all approved by a member other than the author. #235 and #243 were merged into feature branches (#243 without approval) and reviewed later inside #234 and #236 | ✓ |
| 10 | RADIT boxes in specs | All 5 boxes ticked for each use case | 5 of 5 complete | ✓ |
| 11 | Acceptance criteria in specs | Ticked when done | 5 of 5 It4 use cases complete. From It2: PHY-01 and PAT-01 complete (#231); PHY-05 still 4/5 (see F13) | ✓ It4 / ✗ It2 |
| 12 | Analysis and design diagrams | Analysis, interaction and design diagrams (server and client) | AAD-06, ADM-05, PHY-06 and PAT-04 complete. **UC-PAT-06** only has the analysis class, server design class and server sequence diagrams, as `.puml` without `.png` (see F8). UC-PHY-04 (It2) still has no client design diagrams | ✗ Partial |
| 13 | Issues | Closed, with their boxes ticked | The 5 parent issues (#24, #65, #89, #101, #104) and their sub-issues (#151–#160) are closed. #104 was still open with 2 boxes unticked; ticked and closed on 11/12. #191 and #239 closed | ✓ Fixed during audit |
| 14 | Git Flow back-merge | `main` merged back into `develop` | Done (PR #251, approved by Rafa, merged 11/12); shared modules now 1.0.0-SNAPSHOT | ✓ |
| 15 | Actual hours | Logged per member | Iteration 3 hours logged on 07/12 (#232). Iteration 4 hours not logged yet | ✗ Pending |
| 16 | Wiki | Planification §5 matches the release | analytics, orders and communication matched. catalogue 1.0.1 was missing; added on 11/12 (footnote 5) | ✓ Fixed during audit |
| 17 | Approval of earlier records | It2 and It3 audits approved by the team | Both still "PENDING APPROVAL". Meeting #9 (08/12) did not cover them | ✗ Pending |

Tests per module: common 83, security 51, catalogue 12, schedules 44, orders 92, admissions 106, patients 17, diagnostics 48, communication 75, integration 45, analytics 132, server-app 177, client-app 445.

Line coverage: common 82.5%, security 99.6%, catalogue 100%, schedules 99.5%, orders 97.1%, admissions 93.8%, patients 93.3%, diagnostics 97.7%, communication 93.6%, integration 96.4%, analytics 97.4%, server-app 90.1%, client-app 93.3%.

### 3. Findings and actions

| Id | Finding | Action | Who | When |
|----|---------|--------|-----|------|
| F1 | **catalogue 1.0.1** is not in the plan: UC-PAT-04 moved the clinical guidelines into C2 (#243). **analytics** 1.0.0 (AAD-06) and 1.1.0 were never tagged; only 1.2.0 is. UC-ADM-05 was planned as 1.1.0 but was delivered inside 1.2.0 (#244). | **Wiki §5 updated 11/12** (footnote 5). | Patricia (wiki) | 11/12 |
| F2 | Branch names outside the model (`docs/`, `chore/`, a new `fix/` prefix) and three branches with a version that the module never had. Same as It2 F7 and It3 F2, still not decided. | Decide before the final release: allow `docs/`, `chore/` and `fix/` in the plan, or use only `feature/` and `hotfix/`. Name a branch after the module that really changes. | Team | Before 14/12 |
| F3 | The 8 tags were created by the coordinator again, not by the module owners (It1 F8, It2 F8, It3 F3). | Change the rule in the plan (the coordinator tags the release) or let owners tag the final release. | Team | Before 14/12 |
| F4 | The build was checked with JDK 27 and `-Dnet.bytebuddy.experimental=true`, not with Java 21 (It2 F9, It3 F4). The POM targets release 21. | Build with JDK 21 before the final release. | All | Before 14/12 |
| F5 | The old package root `es.uclm.esi.sescam` is down to 29 files (common 10, security 13, server-app 6); it was 36 in It3. client-app no longer uses it. | Move the rest to `com.sescam.radiodiagnostics`. | Antonio (owner of security) | Before 14/12 |
| F6 | Security bugs #181, #182, #184 and review follow-up #188 are still open after the feature freeze (It3 F6). #191 was closed (#247). | Fix them in Transition; they are fixes, not new use cases. **11/12:** fixes in review: #252 (#181, #182, #184; ADR-021 proposed) and #253 (#188). | Team | Before 14/12 |
| F7 | UC-PHY-04 still has no client design class or sequence diagrams (It2 F6, It3 F7). | Add them and link them in the spec. | Antonio | Before 14/12 |
| F8 | UC-PAT-06 lacks the activity and communication diagrams and the client design diagrams. The three diagrams it has are only `.puml`, with no exported `.png`. Its Analysis and Design boxes are ticked anyway. | Add the missing diagrams, export them as `.png` and link them in the spec. | Åsta | Before 14/12 |
| F9 | Actual hours of Iteration 4 not logged. | Each member logs them in `Project_Budget_v2.xlsx`. | All | Before 14/12 |
| F10 | The back-merge (PR #251) was still open when the audit was first written. | **Done 11/12:** merged (`2641a1b`). | Patricia | 11/12 |
| F11 | The It2 and It3 audits are still not approved by the team. | Each member reads and approves the It2, It3 and It4 audits. | All | Before 14/12 |
| F12 | No record of the Iteration 3 or Iteration 4 retrospective, or of actual vs estimated hours, in the minutes. Meeting #9 (08/12) was the last ordinary meeting. | Record them in the final minutes or in the wiki self-assessment. | Åsta (minutes) | Before 14/12 |
| F13 | UC-PHY-05 criterion "Incident report linked to patient clinical history" is still unticked: incidents are stored and audited, but no clinical history view shows them. | Implement it in Transition, or record it as not delivered in the final audit. | Rafa (PHY-05) | Before 14/12 |
| F14 | Issue #104 (UC-PAT-06) was still open at the release, with Implementation and Testing unticked, although both slices were merged. | **Done 11/12:** boxes ticked and issue closed. | Patricia | 11/12 |

### 4. Follow-up of Iteration 3 findings

| It3 | Subject | Status |
|-----|---------|--------|
| F1 | Module versions and wiki §5 | Done 04/12; check branch versions again (F2) |
| F2 | Branch prefixes | Open (F2) |
| F3 | Module owners create the tags | Not met (F3) |
| F4 | Build with JDK 21 | Open (F4) |
| F5 | One Java package root | Improved, 36 → 29 files; open (F5) |
| F6 | Security bugs and review follow-ups | #191 closed; #181, #182, #184, #188 open, fixes in review in #252 and #253 (F6) |
| F7 | UC-PHY-04 client design diagrams | Open (F7) |
| F8 | Unticked It2 criteria | PHY-01 and PAT-01 done 07/12 (#231); PHY-05 open (F13) |
| F9 | Actual hours of Iteration 3 | Done 07/12 (#232) |
| F10 | Back-merge of It3 | Done 04/12 (#228) |
| F11 | Team approval of audits and sign-off | Sign-off approved; It2 and It3 audits pending (F11) |
| F12 | Retrospective in the minutes | Not recorded (F12) |

### 5. Baseline: tags of Iteration 4

All on commit `069867f` of `main`:

- `sescam-parent-v0.4.0`
- `sescam-common-v0.4.0`
- `sescam-server-app-v0.4.0`
- `sescam-client-app-v0.4.0`
- `sescam-analytics-v1.2.0` (UC-AAD-06, UC-ADM-05, UC-PHY-06)
- `sescam-orders-v1.3.0` (UC-PAT-04, #249)
- `sescam-communication-v1.2.0` (UC-PAT-06)
- `sescam-catalogue-v1.0.1` (clinical guidelines for UC-PAT-04)

Modules without changes keep their earlier tags: security 1.1.0, schedules 1.0.0, admissions 1.4.1, patients 1.0.0, diagnostics 1.2.0, integration 1.0.0.

### 6. Conclusion

The Iteration 4 baseline is in `main` with its tags, on the planned date. All five use cases of the feature freeze are merged with their boxes ticked, the build passes and the coverage target is met in all 13 modules. Two diagram gaps remain (UC-PAT-06, F8, and UC-PHY-04, F7). The main open points before the final release of 14/12 are the security bugs (F6), the JDK 21 build (F4), the PHY-05 criterion (F13), the hours (F9) and the team approval of the audits (F11).

---

## Iteration 3 (release of 04/12, audited 04/12)

> **Status: PENDING APPROVAL** by the team. The actions, owners and dates in §3 are proposals.

- **Planned date:** 04/12/2026 (end of Iteration 3)
- **Actual date:** 04/12/2026
- **Auditor:** Patricia Camacho Rivallo (coordinator)
- **Baseline audited:** `main` at commit `dd0a83f` (merge of PR #227, `release/it3`)
- **Fixes after the release:** back-merge PR #228 (`main` → `develop`, shared modules to 0.4.0-SNAPSHOT), merged on 04/12 (`develop` commit `7353ac0`)
- **References:** `PLAN18-11.md` §4–§8, `DECISIONS18-11.md` (ADR-013 to ADR-018), Wiki Planification, Configuration Audits of Iterations 1 and 2

### 1. Scope

The audit checks that the Iteration 3 release matches the plan: module versions, tags, branches and PRs, build and tests, use-case specifications, issues and documentation. It also follows up the findings of Iteration 2.

Use cases of Iteration 3: UC-AAD-03, UC-AAD-04, UC-PHY-02, UC-PHY-03, UC-PAT-02, UC-PAT-03, UC-PAT-05. The release also includes It2 finding F5 (connection of C4, C5 and C7, PR #225) and a fix of the worklist redirect date (PR #226).

### 2. Results

| # | Check | Expected | Found | Result |
|---|-------|----------|-------|--------|
| 1 | Release date | Release on 04/12 | `release/it3` merged into `main` on 04/12 (PR #227) | ✓ |
| 2 | Domain module versions | orders 1.2.0, admissions 1.3.0, diagnostics 1.2.0, communication 1.1.0 | diagnostics and communication as planned; orders **1.2.1** and admissions **1.4.1** (see F1) | ✗ Differs from plan |
| 3 | Shared module versions | parent, common, server-app, client-app 0.3.0 | Were 0.3.0-SNAPSHOT; set to 0.3.0 in `release/it3` | ✓ |
| 4 | Tags on `main` | One tag per module version, format `<module>-vX.Y.Z` | 8 tags on `dd0a83f` (see §5) | ✓ |
| 5 | Build | `mvn verify` passes | BUILD SUCCESS. The root POM lists every existing module (communication added in It3; analytics not created yet) | ✓ |
| 6 | Tests and coverage | All tests pass; JaCoCo line coverage ≥ 80% per module | 993 tests, 0 failures; coverage ≥ 80% in all 12 modules | ✓ |
| 7 | Branch names | `feature/<module>-<version>-<UC>-server\|client`, `release/itN`, `hotfix/*` | Use-case branches follow it. Exceptions: `docs/budget-it2-rafa` (#208), `feature/integration-C4-C5-C7-wiring` (#225, no version or use case), `chore/back-merge-it3` (#228). `hotfix/worklist-redirect-date-format` (#226) started from `develop`, not from `main`. The AAD-03 branches say 1.2.0, but C5 was already 1.3.0 | ✗ Partial |
| 8 | No direct commits | Only merged PRs on `develop` and `main` | Only PR merges since 28/11 | ✓ |
| 9 | Peer review | Every PR approved by another member | 21 PRs into `develop` or `main` (#205–#208, #210–#213, #216–#228): all approved by a member other than the author. #209 and #214 only merged `develop` into a feature branch | ✓ |
| 10 | RADIT boxes in specs | All 5 boxes ticked for each use case | 7 of 7 complete | ✓ |
| 11 | Acceptance criteria in specs | Ticked when done | 7 of 7 It3 use cases complete. Still pending from It2: PHY-01 3/4, PHY-05 4/5, PAT-01 5/6 (see F8) | ✓ It3 / ✗ It2 |
| 12 | Analysis and design diagrams | Analysis, interaction and design diagrams (server and client) | 7 of 7 It3 use cases have them (AAD-04 in `docs/use-cases/diagrams/`, the rest in `docs/diagrams/`). UC-PHY-04 (It2) still has no client design diagrams | ✓ It3 / ✗ It2 |
| 13 | Issues | Closed, with their boxes ticked | The 7 parent issues (#20, #21, #86, #87, #103, #105, #106) and their server/client sub-issues are closed. #19 and #23 (It2) are closed too | ✓ |
| 14 | Git Flow back-merge | `main` merged back into `develop` | Done (PR #228, approved by Rafa, merged 04/12); shared modules now 0.4.0-SNAPSHOT | ✓ |
| 15 | Actual hours | Logged per member | Iteration 2 hours logged on 30/11 (#208). Iteration 3 hours not logged yet | ✗ Pending |
| 16 | Wiki | Planification §5 matches the release | Showed orders `v1.2.0` and admissions `v1.3.0`. Updated on 04/12 | ✓ Fixed during audit |
| 17 | Approval of earlier records | It2 audit and End of Elaboration sign-off approved by the team (Meeting #8) | It2 audit still "PENDING APPROVAL"; sign-off approved by 1 of 6 members | ✗ Pending |

Tests per module: common 68, security 51, catalogue 10, schedules 44, orders 84, admissions 106, patients 17, diagnostics 48, communication 58, integration 45, server-app 124, client-app 338.

Line coverage: common 82.7%, security 99.6%, catalogue 100%, schedules 99.5%, orders 98.6%, admissions 93.8%, patients 93.3%, diagnostics 97.7%, communication 94.1%, integration 96.4%, server-app 92.7%, client-app 93.9%.

### 3. Findings and actions

| Id | Finding | Action | Who | When |
|----|---------|--------|-----|------|
| F1 | Two modules end It3 with a different version from the plan. **admissions 1.4.1** (planned 1.3.0): AAD-04 took 1.3.0, the review of AAD-03 changed C5 interfaces (1.4.0), and #225 added a patch (1.4.1). **orders 1.2.1** (planned 1.2.0): #225 added `OrderRepository.findAll()`. Also, the AAD-03 branches were named 1.2.0 because the version was chosen before AAD-04 was merged. | **Wiki §5 updated 04/12.** Before naming a branch, check the current version of the module in `develop`. | Patricia (wiki), All | 04/12, from It4 |
| F2 | Branch names outside the model: `docs/`, `chore/`, `feature/integration-…` without version or use case, and a `hotfix/` started from `develop`. Same as It2 F7, still not decided. | Decide at the next meeting: use only `feature/` and `hotfix/`, or add `docs/` and `chore/` to the plan. | Team | Next meeting |
| F3 | The 8 tags were created by the coordinator again, not by the module owners (It1 F8, It2 F8). | Decide: owners tag their modules, or change the rule in the plan. | Team | Next meeting |
| F4 | The build was checked with JDK 27 and `-Dnet.bytebuddy.experimental=true`, not with Java 21 (It2 F9). | Build with JDK 21 before the final release. | All | It4 |
| F5 | Two Java package roots remain: `es.uclm.esi.sescam` is now in 36 files (common 10, security 15, server-app 7, client-app 4); it was 29 in It2 (It2 F10). | Move the code to `com.sescam.radiodiagnostics` and stop adding files to the old package. | Antonio (owner of security) | It4 |
| F6 | Security bugs #181, #182, #184 and review follow-ups #188, #191 are still open (It2 F11). | Fix them in It4, before the feature freeze (11/12), security first. | Team | It4 |
| F7 | UC-PHY-04 still has no client design class or sequence diagrams (It2 F6). | Add them and link them in the spec. | Antonio | It4 |
| F8 | Three It2 criteria are still unticked. **PHY-01:** "Specification approved in accordance with team template". **PHY-05:** incident linked to the clinical history (PAT-02 was delivered in It3). **PAT-01:** the patient is informed of a cancellation; since PAT-03, C8 receives the booking events, but the box was not reviewed. | Check each one: tick it if it is met, or write what is missing. | Spec authors | Next meeting |
| F9 | Actual hours of Iteration 3 not logged. | Each member logs them in `Project_Budget_v2.xlsx`. | All | Next meeting |
| F10 | The back-merge (PR #228) was still open when the audit was first written. | **Done 04/12:** merged (`7353ac0`). | Patricia | 04/12 |
| F11 | The It2 audit and the End of Elaboration sign-off are not approved by the whole team, as agreed in Meeting #8. | Each member reads and approves the It2 and It3 audits and the sign-off. | All | Next meeting |
| F12 | No record yet of the Iteration 3 retrospective or of actual vs estimated hours. | Record them in the minutes of the next meeting. | Åsta (minutes) | Next meeting |

### 4. Follow-up of Iteration 2 findings

| It2 | Subject | Status |
|-----|---------|--------|
| F1 | Record the 1-day delay in the minutes | Not found in the minutes |
| F2 | UC-PAT-01 boxes and patient notice | Boxes done 28/11; last criterion to review (F8) |
| F3 | UC-AAD-02 boxes and #85 | Done 28/11 |
| F4 | Issues open with code merged | Done: #19 and #23 closed |
| F5 | Connect C4, C5 and C7 | Done (PR #225, 04/12) |
| F6 | UC-PHY-04 client design diagrams | Open (F7) |
| F7 | Branch prefixes | Open (F2) |
| F8 | Module owners create the tags | Not met (F3) |
| F9 | Build with JDK 21 | Open (F4) |
| F10 | One Java package root | Open, worse (F5) |
| F11 | Security bugs and review follow-ups | Open (F6) |
| F12 | Actual hours of Iteration 2 | Done 30/11 (#208) |
| F13 | Wiki Planification §5 | Done 28/11 |
| F14 | Baseline sign-off, ISO 25040 evaluation, SCM plan review | Recorded in the wiki on 03/12; team approval pending (F11) |

### 5. Baseline: tags of Iteration 3

All on commit `dd0a83f` of `main`:

- `sescam-parent-v0.3.0`
- `sescam-common-v0.3.0`
- `sescam-server-app-v0.3.0`
- `sescam-client-app-v0.3.0`
- `sescam-orders-v1.2.1` (UC-PHY-02, UC-PHY-03, It2 F5)
- `sescam-admissions-v1.4.1` (UC-AAD-03, UC-AAD-04, It2 F5)
- `sescam-diagnostics-v1.2.0` (UC-PAT-02)
- `sescam-communication-v1.1.0` (UC-PAT-03, UC-PAT-05)

Modules without changes keep their earlier tags: security 1.1.0, catalogue 1.0.0, schedules 1.0.0, patients 1.0.0, integration 1.0.0.

### 6. Conclusion

The Iteration 3 baseline is in `main` with its tags, on the planned date. The seven use cases are merged with all their boxes and diagrams, the modules are now connected (It2 F5), the build passes and the coverage target is met. Two module versions differ from the plan (F1). The main open points come from earlier iterations: the security bugs (F6), the old Java package (F5), the PHY-04 client diagrams (F7) and the team approval of the audits (F11).

---

## Iteration 2 (release of 27/11, audited 28/11)

> **Status: PENDING APPROVAL** by the team. The actions, owners and dates in §3 are proposals.

- **Planned date:** 27/11/2026 (end of Iteration 2)
- **Actual date:** 28/11/2026
- **Auditor:** Patricia Camacho Rivallo (coordinator)
- **Baseline audited:** `main` at commit `4daa83b` (merge of PR #203, `release/it2`)
- **Fixes after the release:** up to `develop` commit `1d6169f` (PR #205), done on 28/11
- **References:** `PLAN.md`, `PLAN18-11.md` §4–§8, `DECISIONS18-11.md` (ADR-013 to ADR-018), Wiki Planification, Configuration Audit of Iteration 1

**Delay:** Iteration 2 could not be released on 27/11 due to an unavoidable personal reason. It was released on 28/11. All its use cases had been merged into `develop` by 27/11.

### 1. Scope

The audit checks that the Iteration 2 release matches the plan: module versions, tags, branches and PRs, build and tests, use-case specifications, issues and documentation.

Use cases of Iteration 2: UC-AAD-02, UC-PHY-01, UC-AAD-05, UC-PHY-05, UC-PAT-01, UC-PHY-04.

### 2. Results

| # | Check | Expected | Found | Result |
|---|-------|----------|-------|--------|
| 1 | Release date | Release on 27/11 | `release/it2` merged into `main` on 28/11 (PR #203), due to an unavoidable personal reason | ✗ Late (1 day) |
| 2 | Domain module versions | schedules 1.0.0, orders 1.0.0, admissions 1.1.0, diagnostics 1.1.0 | Same, except orders 1.0.3 (patches #185, #189, #197) | ✓ |
| 3 | Shared module versions | parent, common, server-app, client-app 0.2.0 | Were 0.1.0-SNAPSHOT; set to 0.2.0 in `release/it2` | ✓ Fixed during release |
| 4 | Tags on `main` | One tag per module version, format `<module>-vX.Y.Z` | 8 tags on `4daa83b` (see §5) | ✓ |
| 5 | Build | `mvn verify` passes | The root POM listed 2 modules without a folder (communication, analytics). Removed in `release/it2`; BUILD SUCCESS | ✓ Fixed during release |
| 6 | Tests and coverage | All tests pass; JaCoCo line coverage ≥ 80% per module | 598 tests, 0 failures; JaCoCo check met in all 11 modules | ✓ |
| 7 | Branch names | `feature/<module>-<version>-<UC>-server\|client`, `release/itN`, `hotfix/*` | Use-case branches follow it; #197 and #200 use `fix/`, #192 uses `docs/`, #204 uses `chore/` | ✗ Partial |
| 8 | No direct commits | Only merged PRs on `develop` and `main` | Only PR merges since 18/11 | ✓ |
| 9 | Peer review | Every PR approved by another member | 22 PRs checked (#172, #174–#179, #185, #189, #190, #192, #194–#198, #200–#205): all approved by a member other than the author before the merge | ✓ |
| 10 | RADIT boxes in specs | All 5 boxes ticked for each use case | At the release UC-PAT-01 only had Requirements ticked. Ticked on 28/11 (PR #205); 6 of 6 complete | ✓ Fixed during audit |
| 11 | Acceptance criteria in specs | Ticked when done | Complete in AAD-02, AAD-05, PHY-04. Pending: PHY-01 2/4, PHY-05 3/5, PAT-01 5/6 (PR #205) | ✗ Partial |
| 12 | Analysis and design diagrams | Analysis, interaction and design diagrams (server and client) | 5 of 6 complete; UC-PHY-04 has no client design diagrams | ✗ |
| 13 | Issues | Closed, with their boxes ticked | At the release, #19, #22, #23, #85, #135, #136 were open and some closed issues had no boxes ticked. Updated on 28/11; #19 and #23 remain open | ✗ Partial |
| 14 | Git Flow back-merge | `main` merged back into `develop` | Done (PR #204); shared modules now 0.3.0-SNAPSHOT | ✓ |
| 15 | Actual hours | Logged per member | `Project_Budget_v2.xlsx` in the repository unchanged since 24/11 (Iterations 0 and 1); only #19, #23 and #50 note 5 h of Rafa | ✗ |
| 16 | Wiki | Planification §5 matches the release | At the release it showed orders `v1.0.2` instead of `v1.0.3` and did not note the patch `v1.0.1` of admissions (#200). Updated on 28/11 | ✓ Fixed during audit |
| 17 | Iteration milestones | Architectural baseline sign-off, ISO 25040 evaluation, SCM plan review | No record found in the wiki | ✗ Pending |

Tests per module: common 50, security 51, catalogue 10, schedules 44, orders 30, admissions 60, patients 17, diagnostics 42, integration 45, server-app 55, client-app 194.

Line coverage: common 84.4%, security 99.6%, catalogue 100%, schedules 99.5%, orders 100%, admissions 94.5%, patients 93.3%, diagnostics 98.6%, integration 96.4%, server-app 94.2%, client-app 92.8%.

### 3. Findings and actions

| Id | Finding | Action | Who | When |
|----|---------|--------|-----|------|
| F1 | Release 1 day late due to an unavoidable personal reason. No use case moved to another iteration. | Record it in the minutes. | Patricia, Åsta (minutes) | Next meeting |
| F2 | UC-PAT-01: spec and issue boxes were not ticked at the release. One criterion is still pending: the patient is not informed of a cancellation (no-op until C8). | **Boxes done 28/11** (PR #205; issues #102, #133, #134). Send the notice when C8 exists (PAT-03). | Antonio (PAT-03) | It3 |
| F3 | UC-AAD-02: #85 open (1/5); #125 and #126 closed with no boxes ticked, although the spec is complete. | **Done 28/11:** boxes ticked, #85 closed. | Patricia | 28/11 |
| F4 | #22, #135, #136 (PHY-04) and #19, #23 (PHY-01, PHY-05) were open with the code merged. | **#22, #135, #136 closed 28/11** (#22 with F6 still pending). #19 and #23 stay open until their criteria are met (F5). | Rafa | It3 |
| F5 | Modules are not connected yet: booking uses in-memory pending orders instead of C4, diagnostics uses in-memory scheduled procedures instead of C5, and order, execution and booking events go to no-op publishers. Some criteria of PHY-01 and PHY-05 are pending. | Connect C4, C5 and C7. | Rafa, Victoria | It3 |
| F6 | UC-PHY-04 has no client design class or sequence diagrams (issue #22 is closed). | Add them and link them in the spec. | Antonio | It3 |
| F7 | Branch prefixes `fix/`, `docs/` and `chore/` are not in the branching model. | Use `feature/` or `hotfix/`, or add the new prefixes to the plan. | Team | Next meeting |
| F8 | The 8 tags were created by the coordinator again, not by the module owners (It1 F8 not met). | Decide: owners tag their modules, or change the rule in the plan. | Team | Next meeting |
| F9 | The build was checked with JDK 27 and `-Dnet.bytebuddy.experimental=true`, not with Java 21 (It1 F3). | Build with JDK 21. | All | Next release |
| F10 | Two Java package roots remain: `es.uclm.esi.sescam` in 29 files (common 10, security 13, server-app 6) (It1 F4 not done). | Move the code to `com.sescam.radiodiagnostics`. | Antonio (owner of security) | It3 |
| F11 | Open security bugs #181, #182, #184 and review follow-ups #188, #191. | Plan them in It3, security first. | Team | It3 |
| F12 | Actual hours of Iteration 2 not logged. | Each member logs them in `Project_Budget_v2.xlsx`. | All | It3 |
| F13 | Wiki Planification §5 did not show the final versions. | **Done 28/11:** updated, old values kept struck through. | Patricia | 28/11 |
| F14 | No record of the architectural baseline sign-off, the ISO 25040 evaluation at the end of Elaboration, or the SCM plan review. | Do them and record them. | Team | It3 |

### 4. Follow-up of Iteration 1 findings

| It1 | Subject | Status |
|-----|---------|--------|
| F1 | Time-box and decisions in the minutes | No use case moved in It2. The It1 retrospective is not in the minutes. |
| F2 | Check versions and module list before each release | Done |
| F3 | Build with JDK 21 | Open (F9) |
| F4 | One Java package in `sescam-security` | Open (F10) |
| F5, F6, F9 | Spec boxes and wiki | Done on 25/11 |
| F7 | Back-merge of `main` into `develop` | Done (PR #204) |
| F8 | Module owners create the tags | Not met (F8) |

### 5. Baseline: tags of Iteration 2

All on commit `4daa83b` of `main`:

- `sescam-parent-v0.2.0`
- `sescam-common-v0.2.0`
- `sescam-server-app-v0.2.0`
- `sescam-client-app-v0.2.0`
- `sescam-schedules-v1.0.0` (UC-AAD-02)
- `sescam-orders-v1.0.3` (UC-PHY-01)
- `sescam-admissions-v1.1.0` (UC-AAD-05, UC-PAT-01)
- `sescam-diagnostics-v1.1.0` (UC-PHY-05, UC-PHY-04)

Modules without changes keep their Iteration 1 tags: security 1.1.0, catalogue 1.0.0, patients 1.0.0, integration 1.0.0.

### 6. Conclusion

The Iteration 2 baseline is in `main` with its tags, the six use cases are merged, the build passes and the coverage target is met. The release was 1 day late due to an unavoidable personal reason. The main gaps are the connection between modules (F5), the client design diagrams of UC-PHY-04 (F6) and the pending milestones of the end of Elaboration (F14).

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

---

## End of Elaboration Phase Sign-Off (Iteration 2 — 27/11/2026)

*Recorded in Iteration 3 (03/12/2026) to close Configuration Audit It2 Finding **F14**.*

### 1. Architectural Baseline Sign-Off
- **Scope verified:** Root Maven reactor (`sescam-parent`), shared contracts (`sescam-common`), domain modules C1–C7 & C9 (`sescam-security`, `sescam-catalogue`, `sescam-schedules`, `sescam-orders`, `sescam-admissions`, `sescam-patients`, `sescam-diagnostics`, `sescam-integration`), and applications (`sescam-server-app`, `sescam-client-app`) covering the 11 Elaboration use cases (`UC-ADM-01..04`, `UC-AAD-01`, `UC-AAD-02`, `UC-AAD-05`, `UC-PHY-01`, `UC-PHY-04`, `UC-PHY-05`, `UC-PAT-01`).
- **Architecture compliance:** Interface-driven decoupling (ADR-003), strict modular boundaries via `sescam-common` DTOs/ports, REST client–server separation (ADR-011), and event-driven hand-offs (ADR-014).
- **Status:** `APPROVED` (tagged on `main` at Iteration 2 baseline; cross-module wiring completed in It3 via F5).

### 2. ISO/IEC 25040 Quality Evaluation — End of Elaboration
Evaluated against the **ISO/IEC 25010:2023** quality model and thresholds defined in `Planification §7.2–7.3`:

| Quality Characteristic (Weight) | Metric / Target | Elaboration Status | Result |
| :--- | :--- | :--- | :---: |
| **Safety (30%)** | 100% safety constraints & contrast consent verified | Implemented & unit-tested in `UC-PHY-01` (`SafetyRules`, 6a/6b override with explicit constraint IDs) and `UC-PHY-05` (contrast/dose/consent validation). EHR connector wired as port (`PatientSafetyGateway`). | **MET** (port ready for C9 live data) |
| **Security (25%)** | 100% RBAC enforcement & immutable audit trail | RBAC enforced before data validation across all endpoints; audit-before-persist pattern (`NFR-11`) applied. Open security bugs (`#181`, `#182`, `#184`) tracked in F11 for It3. | **PARTIALLY MET** (F11 tracked in It3) |
| **Functional Suitability (20%)** | ≥ 80% in-iteration; 100% at release | All 11 Elaboration UCs implemented and merged; pending cross-module criteria of `UC-PHY-01` / `UC-PHY-05` resolved in It3 (F5). | **MET** (with F5 in It3) |
| **Compatibility (10%)** | ≥ 80% external adapter tests | HL7/FHIR/DICOM/PACS contracts and adapters implemented and tested in `sescam-integration` (C9) and `sescam-diagnostics` (C7). | **MET** |
| **Maintainability (10%)** | ≥ 80% JaCoCo line coverage | Automated unit & MockMvc tests passing with ≥ 80% line coverage across all released modules. | **MET** |
| **Flexibility (5%)** | Multi-platform client readiness | Responsive web client (`sescam-client-app`) decoupled via REST API; ready for desktop/web/mobile viewport access. | **MET** |

- **Overall Phase Gate Decision:** **PASS WITH OBSERVATIONS** — Elaboration baseline approved to proceed into Construction (Iterations 3–4), tracking F5 (module wiring), F6 (UC-PHY-04 client diagrams), and F11 (security issues) in Iteration 3.

### 3. SCM Plan Review (End of Elaboration)
- **Reviewed policies:** Git Flow branching (`main`, `develop`, `feature/*`, `hotfix/*`, `release/itN`), mandatory human peer review on PRs, semantic module versioning, and issue traceability (`Planification §6.4`).
- **Observations & Adjustments:**
  - Enforced strict `feature/` and `hotfix/` branch prefixes (Audit It2 **F7**).
  - Module tagging ownership (coordinator vs. module owners, Audit It2 **F8**) raised for team alignment.
  - All PRs reviewed and approved by non-authoring human teammates; no direct commits to `main` or `develop`.
- **Team Approval:**
  - [ ] Patricia Camacho Rivallo
  - [ ] Åsta Emilie Bergum
  - [ ] Antonio Natán Fechete Carpea
  - [ ] Alba De La Mata Domínguez
  - [x] Victoria Rodríguez Álamo
  - [ ] Rafael Camilo Rubio Quintero

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>
