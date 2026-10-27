## 🎯 Prioritization Criteria & Guidelines (Unified Process & Project Specification)

In accordance with the course project specification (Sections *Topic 1 – Project Planning* and *Key Lessons Learned*), prioritization governs both the **clinical execution** of the hospital domain and the **iterative software development lifecycle**.

---

### 1. Clinical Priority Tiers (Domain Level)
When physician users prescribe radiological examinations and administrative staff manage appointment schedules, procedures are triaged according to three official priority levels:

| Priority Level | Category | Clinical Definition & Operational Impact | Target Execution SLA |
| :---: | :--- | :--- | :--- |
| **P-STAT** | **Urgent / Stat** | Critical clinical indication requiring immediate radiological intervention to prevent life-threatening complications. Direct slot allocation bypassing standard waitlists. | Immediate / Same day |
| **P-PREF** | **Preferential** | Clinically justified urgency where delayed diagnosis could worsen patient prognosis (e.g., suspected oncology, acute pain). Prioritized in slot openings. | Within 7 calendar days |
| **P-ROUT** | **Routine** | Standard diagnostic procedures and periodic follow-up surveillance (e.g., screening, annual checkups). Allocated via standard waitlists. | Standard waitlist queue |

---

### 2. Use Case & Iteration Prioritization Criteria (Engineering Level)
To allocate use cases across UP iterations under the baseline $1\text{ FR} : 1\text{ UC} : 1\text{ Iteration}$ rule, each use case is prioritized according to three foundational criteria:

#### Criterion A: Architectural Risk & Significance
- **Highest Priority (Elaboration Phase):** Use cases that exercise critical architectural boundaries, validate client-server communication, or mitigate major technical risks (e.g., core examination catalogue, basic procedure ordering, and SSO authentication).
- **Secondary Priority (Construction Phase):** Use cases that rely on established architectural patterns without introducing new technical risks (e.g., incident reporting, operational metrics).

#### Criterion B: Core Stakeholder Value
- Priority is granted to workflows that satisfy the primary mission of SESCAM (physician prescription and patient appointment visibility) before secondary tracking or analytical reporting capabilities.

#### Criterion C: Precedence & Dependency Hierarchy
- **Strict Precedence Rule:** If Use Case $B$ consumes data or services produced by Use Case $A$, then Use Case $A$ **must be scheduled in an earlier or concurrent iteration**.
  - *Example:* `UC-PHY-01 (Order Procedure)` depends on `Catalogue Management`; therefore, the Catalogue must be established before order entry can be realized.
  - *Example:* `UC-PHY-04 (Diagnostic Reporting)` depends on `UC-PHY-05 (Procedure Execution)`; reporting cannot be scheduled prior to execution.

---

### 3. Iteration Lifecycle Allocation Framework
Following the course project guidelines:
* **Iteration 0 (Inception Phase):** Architectural baseline, SCM plan (Git Flow, SemVer), toolchain setup, requirements inventory, and baseline budgeting (€1,000 fixed human cost).
* **Iterations 1 to $N-1$ (Elaboration & Construction Phases):** Realization of individual, prioritized use cases as independent Maven submodules adhering to SOLID design principles and interface contracts.
* **Iteration $N$ (Transition Phase):** Multi-module integration, end-to-end regression testing, deployment packaging, user manual authoring, and post-mortem analysis (€2,000 fixed human cost).