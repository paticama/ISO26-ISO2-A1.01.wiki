# Team and Roles

Welcome to the team presentation page of **ISO26-ISO2-A1.01** for Software Engineering II (Academic Year 2026/2027) at the Superior School of Informatics (ESI), University of Castilla-La Mancha (UCLM).

---

## Roles & Contact Directory

<div align="center">

| Photo | Member | Role | Institutional Email | LinkedIn |
| :---: | :--- | :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/98b424db-6efe-46b0-9f8e-babb72232f94" alt="Patricia Camacho Rivallo" width="80" height="80" style="object-fit: cover; border-radius: 50%;" /> | **Patricia Camacho Rivallo** | **Project Coordinator** · Module owner: common, server-app, client-app | `patricia.camacho4@alu.uclm.es` | [Profile](https://www.linkedin.com/in/patricia-camacho-rivallo-7985b227a) |
| <img src="https://github.com/user-attachments/assets/cb626063-4556-401a-acd5-86f8087c60f3" alt="Åsta Emilie Bergum" width="80" height="80" style="object-fit: cover; border-radius: 50%;" /> | **Åsta Emilie Bergum** | **Secretary** · Module owner: schedules (C3), patients (C6) | `AstaEmilie.Bergum@alu.uclm.es` | [Profile](https://www.linkedin.com/in/åsta-emilie-bergum-485b4a3a8) |
| <img src="https://github.com/user-attachments/assets/b490b11e-a32e-4584-b5d2-f4bf2b02005a" alt="Antonio Natán Fechete Carpea" width="80" height="80" style="object-fit: cover; border-radius: 50%;" /> | **Antonio Natán Fechete Carpea** | **Module owner:** security (C1), catalogue (C2), integration (C9)<br><sub>~~System Administrator Subsystem Lead~~ [DEPRECATED]</sub> | `antonionatan.fechete1@alu.uclm.es` | [Profile](https://www.linkedin.com/in/antonio-natan-fechete-carpea-95b862445/) |
| <img src="https://github.com/user-attachments/assets/310e02f0-2c56-4107-9f94-fca365fbaebe" alt="Alba de la Mata Domínguez" width="80" height="80" style="object-fit: cover; border-radius: 50%;" /> | **Alba de la Mata Domínguez** | **Module owner:** communication (C8), analytics (C10)<br><sub>~~Patient Subsystem Lead~~ [DEPRECATED]</sub> | `alba.mata2@alu.uclm.es` | [Profile](https://www.linkedin.com/in/alba-de-la-mata-domínguez-734b592a9?utm_source=share_via&utm_content=profile&utm_medium=member_android) |
| <img src="https://github.com/user-attachments/assets/9040ed84-262a-4915-949f-26bdc58973b1" alt="Victoria Rodríguez Álamo" width="80" height="80" style="object-fit: cover; border-radius: 50%;" /> | **Victoria Rodríguez Álamo** | **Wiki Lead** · Module owner: orders (C4), diagnostics (C7)<br><sub>~~Physician Subsystem Lead~~ [DEPRECATED]</sub> | `victoria.rodriguez5@alu.uclm.es` | [Profile](https://www.linkedin.com/in/victoriardal14/) |
| <img src="https://github.com/user-attachments/assets/627ef976-9d62-43f0-a5b7-6a422ca58b36" alt="Rafael Camilo Rubio Quintero" width="80" height="80" style="object-fit: cover; border-radius: 50%;" /> | **Rafael Camilo Rubio Quintero** | **Module owner:** admissions (C5)<br><sub>~~Administrative Subsystem Lead~~ [DEPRECATED]</sub> | `Rafaelcamilo.rubio1@alu.uclm.es` | [Profile](https://www.linkedin.com/in/rafael-camilo-rubio-quintero-5b5b3b32a) |

</div>

> **Since 18/11/2026 work is assigned by use case, not by actor.** Each member owns the full RADIT cycle (analysis, design, implementation, tests) of the use cases assigned to them in [`PLAN18-11.md`](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/PLAN18-11.md). A **module owner** reviews the PRs that touch the module, checks that `sescam-common` changes do not break other modules, and tags its releases; it does not design other people's use cases.
>
> **[DEPRECATED] Subsystem Lead roles (one person per actor).** Until 18/11 each member led one actor (System Administrator, Patient, Physician, Administrative). *Reason for deprecation:* at the 18/11 review the professor rejected organising the work by actor. One business entity is used by several actors (an appointment is booked by admissions, consulted by the patient and attended by the physician), so per-actor ownership scatters it across people and modules, and each student must show analysis, design, implementation and testing. Replaced by use-case assignment with full RADIT ownership and module owners ([ADR-013](https://github.com/paticama/ISO26-ISO2-A1.01/blob/develop/DECISIONS18-11.md)). The struck-through roles below are kept for traceability.

---

## Individual Member Profiles

### Patricia Camacho Rivallo
<img src="https://github.com/user-attachments/assets/98b424db-6efe-46b0-9f8e-babb72232f94" alt="Patricia Camacho Rivallo" width="140" align="right" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

- **Role:** Project Coordinator · Module owner of `sescam-common`, `sescam-server-app`, `sescam-client-app`
- **Use cases (from 18/11):** UC-ADM-04, UC-PAT-01 (pair with Åsta), UC-AAD-03; buffer in Iteration 4
- **Institutional Email:** `patricia.camacho4@alu.uclm.es`
- **LinkedIn:** [Profile](https://www.linkedin.com/in/patricia-camacho-rivallo-7985b227a)
- **Focus Areas:** General project supervision, instructor liaison, repository governance under Git Flow, issue tracking, non-functional requirements elicitation, and cross-subsystem integration.
- **Biography:** Hii! I'm Patricia Camacho Rivallo and I'm the coordinator for this project. I'm a third-year Computer Engineering student. I enjoy looking at the hardware side of computing, or, as I like to call it affectionately, *"Ingeniería de cacharritos / gadget engineering"*. When I'm not messing around with computers and devices, I enjoy painting, playing my bass guitar, and playing videogames. I'm also part of the Delegación de Alumnos de Informática (DAI).

<br clear="right"/>

---

### Åsta Emilie Bergum
<img src="https://github.com/user-attachments/assets/cb626063-4556-401a-acd5-86f8087c60f3" alt="Åsta Emilie Bergum" width="140" align="right" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

- **Role:** Secretary · Module owner of `sescam-schedules` (C3) and `sescam-patients` (C6)
- **Use cases (from 18/11):** Maven skeleton, UC-PAT-01 (pair with Patricia), UC-AAD-04, UC-PAT-06
- **Institutional Email:** `AstaEmilie.Bergum@alu.uclm.es`
- **LinkedIn:** [Profile](https://www.linkedin.com/in/åsta-emilie-bergum-485b4a3a8)
- **Focus Areas:** Documentation integrity, capturing official meeting minutes, structuring agendas, monitoring weekly decisions, recording team check-ins, and managing the team emotional report repository.
- **Biography:** Hello! I am Åsta Emilie Bergum and I am the secretary for this project. I am a second year Game technology and simulation student from the Game school of Inland Norway. I am a generally big fan of programming and obviously game development. I love anything creative such as reading, writing, painting, video games, programming, cross stitch and so much more. However, my biggest interest beside game development is horses, even going so far that I took equine studies in highschool.

<br clear="right"/>

---

### Antonio Natán Fechete Carpea
<img src="https://github.com/user-attachments/assets/b490b11e-a32e-4584-b5d2-f4bf2b02005a" alt="Antonio Natán Fechete Carpea" width="140" align="right" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

- **Role:** Module owner of `sescam-security` (C1), `sescam-catalogue` (C2) and `sescam-integration` (C9)
- **Use cases (from 18/11):** UC-AAD-01, UC-PHY-04, UC-PAT-03, UC-PAT-04
- **[DEPRECATED] Role until 18/11:** ~~System Administrator Subsystem Lead~~ (see the deprecation note at the top)
- **Institutional Email:** `antonionatan.fechete1@alu.uclm.es`
- **LinkedIn:** [Profile](https://www.linkedin.com/in/antonio-natan-fechete-carpea-95b862445/)
- **Focus Areas:** Inception: system administrator functional requirements and use cases (`UC-ADM-01` to `UC-ADM-05`), system parameter configuration, role-based access control, security auditing, external hospital integrations, and future mobile client architecture.
- **Biography:** Hey, this is Antonio. I'm a third year student at ESI. I have a special taste for anything related to hardware and Linux operating systems. I spend lots of time tinkering around with FOSS solutions that might or might not be useful to incorporate on my workflows, but I have great fun with it. I have lots of experience using Linux-related software (Mostly Docker deployments) but everyday I keep learning new ways about this little world. 
<br clear="right"/>

---

### Alba de la Mata Domínguez
<img src="https://github.com/user-attachments/assets/310e02f0-2c56-4107-9f94-fca365fbaebe" alt="Alba de la Mata Domínguez" width="140" align="right" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

- **Full Name:** Alba de la Mata Domínguez
- **Role:** Module owner of `sescam-communication` (C8) and `sescam-analytics` (C10)
- **Use cases (from 18/11):** UC-ADM-03, UC-AAD-02, UC-PHY-02, UC-PHY-03, UC-PHY-06
- **[DEPRECATED] Role until 18/11:** ~~Patient Subsystem Lead~~ (see the deprecation note at the top)
- **Institutional Email:** `alba.mata2@alu.uclm.es`
- **LinkedIn:** [Profile](https://www.linkedin.com/in/alba-de-la-mata-domínguez-734b592a9?utm_source=share_via&utm_content=profile&utm_medium=member_android)
- **Focus Areas:** Inception: patient functional requirements and use cases (`UC-PAT-01` to `UC-PAT-06`), patient appointment portal, notifications and reminder workflows, pre-procedure clinical guidelines, and satisfaction survey evaluations.
- **Biography:** Third-year Computer Engineering student at the Superior School of Informatics of Ciudad Real (UCLM), dedicated to user-centered software design, frontend usability, and structured requirement engineering for healthcare systems.

<br clear="right"/>

---

### Victoria Rodríguez Álamo
<img src="https://github.com/user-attachments/assets/9040ed84-262a-4915-949f-26bdc58973b1" alt="Victoria Rodríguez Álamo" width="140" align="right" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

- **Role:** Wiki Lead · Module owner of `sescam-orders` (C4) and `sescam-diagnostics` (C7)
- **Use cases (from 18/11):** UC-ADM-01, UC-AAD-05, UC-PAT-02, UC-AAD-06
- **[DEPRECATED] Role until 18/11:** ~~Physician Subsystem Lead~~ (see the deprecation note at the top)
- **Institutional Email:** `victoria.rodriguez5@alu.uclm.es`
- **LinkedIn:** [Profile](https://www.linkedin.com/in/victoriardal14/)
- **Focus Areas:** Inception: physician requirements and use cases (`UC-PHY-01` to `UC-PHY-06`), radiodiagnostic procedure prescription, clinical diagnostic report authoring and image review, bidirectional traceability governance, and GitHub Wiki management.
- **Biography:** Third-year Computer Engineering student at ESI (UCLM). Passionate about software architecture, clean code standards, clinical informatics workflows, and technical documentation management. Dedicated to ensuring rigorous engineering traceability from user requirements to delivery.

<br clear="right"/>

---

### Rafael Camilo Rubio Quintero
<img src="https://github.com/user-attachments/assets/627ef976-9d62-43f0-a5b7-6a422ca58b36" alt="Rafael Camilo Rubio Quintero" width="140" align="right" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

- **Role:** Module owner of `sescam-admissions` (C5)
- **Use cases (from 18/11):** UC-ADM-02, UC-PHY-01, UC-PHY-05, UC-PAT-05, UC-ADM-05
- **[DEPRECATED] Role until 18/11:** ~~Administrative Subsystem Lead~~ (see the deprecation note at the top)
- **Institutional Email:** `Rafaelcamilo.rubio1@alu.uclm.es`
- **LinkedIn:** [Profile](https://www.linkedin.com/in/rafael-camilo-rubio-quintero-5b5b3b32a)
- **Focus Areas:** Inception: administrative functional requirements and macro use cases (`UC-AAD-01` to `UC-AAD-06`), patient admission and discharge lifecycle, physician worklist scheduling, waitlist prioritization, and operational reporting.
- **Biography:** Hello, I'm Rafael Camilo Rubio Quintero, I'm a student of computer engineering in the UCLM, more concretely in CIudad Real in the Escuela Superior de Informática, I have plenty of curiosity about the digital world and the advances that are being made from AI and Quantum Computing. I hope to become a teacher in a future time and try to be the best at it.

<br clear="right"/>

---

## Team Code of Conduct

As members of team **ISO26-ISO2-A1.01**, we ratify the following principles governing our daily engineering work and collaborative culture:

1. **Mutual Respect & Communication:**
   - Zero tolerance for insults, dismissive language, or hostile behavior.
   - All technical discussions and critiques must remain constructive, evidence-based, and respectful.
   - Every member has the right and duty to voice opinions, report blockers, and suggest improvements.
   - Official written communication is channeled through Microsoft Teams.

2. **Commitment & Punctuality:**
   - Mandatory attendance at weekly coordination sessions (Wednesdays, 10:00 – 11:30 in the DAI room).
   - In case of unavoidable academic or personal conflicts, notification must be given via the team channel at least 24 hours in advance.

3. **Task Ownership & Single-Issue Traceability:**
   - Each individual deliverable maps strictly to an assigned GitHub Issue with an agreed deadline.
   - If an unexpected technical impediment arises, the member must communicate it promptly to avoid cascading delays across dependent use cases.

4. **Engineering Rigor & AI Governance:**
   - GitHub Copilot is recognized as an assistive tool, not an autonomous programmer. All generated code, tests, and documentation must be reviewed, understood, and audited by a human engineer.
   - Direct commits to `develop` or `main` are strictly forbidden; all integration occurs through Pull Requests into `develop`, reviewed and approved by another teammate.
   - **[DEPRECATED]** ~~All integration occurs through peer-reviewed Pull Requests into `features`.~~ *Reason:* the intermediate `features` branch was deleted on 18/11/2026 to clean up the repository; Pull Requests now go straight into `develop`, one branch per use-case slice (`feature/<module>-<version>-<UC>-server|client`), as decided in ADR-017.

5. **Transparency & Psychological Safety:**
   - Honest participation in weekly emotional check-ins using the Emotions Wheel.
   - Blameless culture: schedule deviations or mistakes are treated as learning opportunities and documented in meeting minutes under the *"Errors/problems discussed and fixed"* section.

---

<div align="center">
  <sub>Software Engineering II • Superior School of Informatics (ESI) • University of Castilla-La Mancha (UCLM)</sub>
</div>
