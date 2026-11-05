# Team Collaboration (Discord, Trello, Toggl), Code Review & Sprint Scrum Logs
**Author:** Tanjil Hasan Emon (`THE`) — ID: 2331024  
**Course:** CSE 451 — Software Engineering (Independent University, Bangladesh)  
**Assessment Items:** SL# 3 (Git — 5m), SL# 4 (Code Review Tools — 10m), SL# 5 (Discord, Trello, Toggl — 10m)

## 1. Collaboration Ecosystem Overview
* **Discord:** Used for daily asynchronous standups (`#daily-scrum`), architectural decision logs (`#decisions`), and PR review notifications (`#github-updates`).
* **Trello:** Official source of task status across 5 workflow columns (`Backlog`, `To Do`, `In Progress`, `In Review (PR Open)`, `Done`), with each card mapped to SRS confirmation criteria and linked Pull Requests.
* **Toggl Track:** Tracks engineering hours per Functional Requirement (`FR-01`–`FR-12`), SDS diagramming, Sphinx/TypeDoc documentation, and unit testing.
* **GitHub Pull Requests & Actions CI:** Enforces branch-based development (`feat/*`, `docs/*`), automated PEP 8 (`ruff`), unit testing (`pytest`), documentation (`sphinx-build` & `typedoc`), and peer code review comments prior to merging into `main`.

## 2. Meeting Agendas & Meeting Minutes

### Meeting 1 — Project Kickoff, SRS Baseline & 12-FR Division
* **Date:** October 2026 | **Platform:** Discord Voice & `#decisions`
* **Attendees:** Tanjil Hasan Emon (`THE` - 2331024), Tanjil Sarkar (`TS` - 2312026), Md Jawad Abdullah (`MJA` - 2230325), S M Mashraful Islam (`SMMI` - 2230836)
* **Agenda & Decisions:**
  1. Finalized PassDown v1.0 SRS scope (link and metadata catalogue only; no direct file hosting).
  2. Divided the 12 Functional Requirements equally (3 FRs per member):
     * **Member 1 (`THE`):** `FR-01` (Register & `/me`), `FR-02` (Login, JWT & RBAC Scopes), `FR-03` (Browse & Search Courses).
     * **Member 2 (`TS`):** `FR-04` (Manage Courses), `FR-05` (Browse/Filter Public Materials), `FR-06` (Manage Core Materials).
     * **Member 3 (`MJA`):** `FR-07` (Submit Contribution), `FR-08` (Moderate Contributions), `FR-09` (Manage Own Pending Contribution).
     * **Member 4 (`SMMI`):** `FR-10` (Submit Request), `FR-11` (Browse Requests), `FR-12` (Fulfill Request).

### Meeting 2 — Technology Stack, Coding Standards, Documentation Tools & ECB Architecture
* **Date:** November 2026 | **Platform:** Discord & GitHub Wiki
* **Attendees:** `THE`, `TS`, `MJA`, `SMMI`
* **Agenda & Decisions:**
  1. **Languages & Frameworks:** Selected **Python 3.11+ / FastAPI / SQLAlchemy 2.0 / Pydantic v2** for Backend and **TypeScript 5 / React 18 / Vite / Tailwind CSS** for Frontend.
  2. **Coding Standards:** Adopted **PEP 8 + Google Python Style Guide** (enforced via `Ruff`) and **Airbnb React/TS Style Guide** (enforced via `tsc`).
  3. **Source Code Documentation Tools:** Selected **Sphinx (`autodoc` + `napoleon`)** for Python backend and **TypeDoc / JSDoc** for TypeScript frontend, backed by an automated AST test enforcing **100% docstring coverage**.
  4. **Architectural Pattern:** Selected **Entity–Control–Boundary (ECB)** (`Boundary: Routers & React UI` -> `Control: Services & SecurityScopes` -> `Entity: Repositories & ORM Models`), verified automatically by `test_ecb_architectural_boundary_rule`.

### Meeting 3 — SDS Approval & Sprint 1 Execution Plan (`FR-01` to `FR-03`)
* **Date:** November 2026 | **Platform:** Discord & Trello
* **Attendees:** `THE`, `TS`, `MJA`, `SMMI`
* **Agenda & Decisions:**
  1. Reviewed and approved `PassDown_V1_SDS.pdf` (UML Use Case Diagram, DFD Level 0/1/2, State Transition Diagrams for `Contribution` and `Request`, ER Schema, and Nielsen Heuristics matrix).
  2. Launched Sprint 1 (`Tasks 1–6`) to establish the shared database engine, Auth/RBAC layer, Course catalogue API, Sphinx/TypeDoc builds, and the React SPA workspace.

## 3. Sprint 1 — Git Branching, Pull Request Code Reviews & Toggl Log (`Member 1 — THE`)

| Task / FR | Feature Branch | Pull Request & CI Verification | Toggl Logged Activity | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Task 1 (ECB Entity Layer)** | `feat/task-01-ecb-entity-layer` | **PR #1:** Reviewed & merged; `ruff` + `test_task1_entity_and_ecb.py` passed (`✅`). | `1.5h` — SQLAlchemy 2.0 engine, `User`/`Course` models, repositories & AST ECB test | **Done** |
| **Task 2 (`FR-01` Backend)** | `feat/fr-01-backend-register-profile` | **PR #2:** Reviewed & merged; `test_fr01_register_profile.py` passed (`✅`). | `2.0h` — `bcrypt` hashing, `POST /auth/register`, `409` duplicate check, role-escalation block & `GET /auth/me` | **Done** |
| **Task 3 (`FR-02` Backend)** | `feat/fr-02-backend-jwt-rbac` | **PR #3:** Reviewed & merged; `test_fr02_auth_scopes.py` passed (`✅`). | `2.0h` — `POST /auth/login` (JSON + OAuth2 form), signed JWTs & 5-scope Guest/Student/Admin matrix | **Done** |
| **Task 4 (`FR-03` Backend)** | `feat/fr-03-backend-courses` | **PR #4:** Reviewed & merged; `test_fr03_courses.py` passed (`✅`). | `1.5h` — `GET /courses` (`?search=`), `GET /courses/{id}` (`404` + `resource_links`) & IUB seeder | **Done** |
| **Task 5 (Sphinx Docs & Coverage)** | `docs/task-05-sphinx-autodoc` | **PR #5:** Reviewed & merged; `test_docstring_coverage.py` (100%) & `sphinx-build` passed (`✅`). | `1.5h` — Sphinx `conf.py`, ECB `.rst` manuals & 100% AST docstring coverage enforcement | **Done** |
| **Task 6 (`FR-01..03` Frontend UI)** | `feat/task-06-frontend-fr01-to-fr03` | **PR #6:** Reviewed & merged; Backend + Frontend CI (`tsc`, `vite build`, `typedoc`) passed (`✅`). | `2.5h` — React + TS + Tailwind SPA, in-memory JWT `AuthContext`, `401` interceptor, RBAC inspector & Nielsen UI | **Done** |