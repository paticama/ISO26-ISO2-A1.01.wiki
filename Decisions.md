# Architectural Decisions (ADRs)

In accordance with the software engineering principles of the project, all binding technical, architectural, and governance decisions are documented and version-controlled directly in the code repository to guarantee immediate visibility to all developers and enforce automated CI/CD checks.

---

## Central Decision Log

The official log of Architectural Decision Records is available in the root file of the repository:

👉 **[DECISIONS.md in Repository (develop branch)](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS.md)**

---

## Key Governed Domains
The ADR log establishes binding guardrails on:
1. **Client–Server Multi-Module Maven Architecture:** Separation between presentation modules (`sescam-order-entry-client`, `sescam-reporting-client`, etc.) and backend enterprise domain services (`sescam-core-backend`).
2. **Clinical Standards Interoperability:** Adoption of HL7 FHIR for clinical order transactions and DICOM / DICOMweb protocols for radiological image retrieval and display.
3. **AI-Assisted Engineering Policy (GitHub Copilot):** Strict adherence to human verification, contract-first development, and prohibition of blind code generation.
4. **Git Flow & Branching Model:** Single-issue traceability, peer-reviewed Pull Requests into `features` / `develop`, and protection of the `main` branch.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>