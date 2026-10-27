## 🎯 Use Case Prioritization Criteria

In accordance with the Unified Software Development Process (UP), Use Cases are prioritized to govern their allocation across development iterations. Prioritization is established by evaluating each Use Case against three foundational engineering criteria:

---

### 1. Evaluation Criteria

#### 🏗️ Criterion 1: Architectural Significance & Technical Risk
- **High Priority:** Use cases that exercise core architectural boundaries, validate the Client–Server communication model, define foundational domain entities, or mitigate major technical unknowns. These must be addressed early (Elaboration phase) to stabilize the architectural baseline.
- **Lower Priority:** Use cases that replicate established architectural patterns or apply standard CRUD mechanics without introducing technical risk.

#### 💼 Criterion 2: Core Stakeholder Value
- **High Priority:** Use cases that deliver the primary, non-negotiable capabilities of the system (e.g., ordering a diagnostic procedure, booking an appointment slot, or viewing completed diagnostic records).
- **Lower Priority:** Use cases that provide administrative analytics, optional surveys, or secondary enhancements that do not block core operations.

#### 🔗 Criterion 3: Dependency & Precedence Hierarchy
- **Rule of Strict Precedence:** If Use Case $B$ requires domain data, state transitions, or interfaces produced by Use Case $A$, then Use Case $A$ **must be assigned a higher priority tier** and scheduled in an earlier iteration.
  - *Example:* An order cannot be executed or reported if the procedure prescription use case has not been implemented first.

---

### 2. Priority Levels

Based on the combined evaluation of the three criteria above, each Use Case is categorized into one of three priority tiers:

| Priority Level | Category | Criteria Definition | Iteration Target |
| :---: | :--- | :--- | :---: |
| **High** | **Architectural & Essential** | High architectural impact, high technical risk, or critical stakeholder value. Foundational for subsequent use cases. | **Early Iterations** (Elaboration Phase) |
| **Medium** | **Operational & Workflows** | High stakeholder value with low/moderate technical risk. Builds directly upon the stabilized architectural baseline. | **Intermediate Iterations** (Construction Phase) |
| **Low** | **Supplementary & Analytics** | Low technical risk, supplementary functionality, operational metrics, or enhancements. Can be deferred without impacting core system viability. | **Late Iterations** (Late Construction) |

---

### 3. Impact on Project Planning
Under the project's $1\text{ UC} : 1\text{ Iteration}$ baseline heuristic:
1. **Iterations 1 to $N-1$** are sorted strictly in descending order of priority, respecting technical dependencies.
2. No iteration may be planned without all its prerequisite use cases having been implemented and tested in prior iterations.