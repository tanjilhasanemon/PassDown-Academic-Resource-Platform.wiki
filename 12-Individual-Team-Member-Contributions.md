# PassDown
## Individual Team Member Contributions

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Submission |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |
| Live Deployment | `https://passdown-academic-resource-platform.vercel.app/` |
| Submission Date | November 2026 |

---

## 1. Team Roster & Equal Functional Workload Distribution

PassDown's 12 core functional requirements (`FR-01` through `FR-12`) were partitioned equally across all four team members (3 FRs per member), with clear vertical-slice ownership across backend ECB layers, frontend UI views, automated tests, and CSE 451 documentation:

| Role | Full Name | Initials | Student ID | Assigned SRS Scope | Primary Engineering Focus |
|---|---|---:|---|---|---|
| **Member 1 (Team Lead)** | Tanjil Hasan Emon | `THE` | `2331024` | `FR-01`, `FR-02`, `FR-03` | Auth, Argon2id/JWT/HMAC Security, RBAC, Course Search, CI/CD, Vercel + Supabase Deployment, Architecture & Final Report |
| **Member 2** | Tanjil Sarkar | `TS` | `2312026` | `FR-04`, `FR-05`, `FR-06` | Course Admin CRUD, Core Materials CRUD, Department/Level Filtering UI, TypeScript Standards & Nielsen Usability Audits |
| **Member 3** | Md Jawad Abdullah | `MJA` | `2230325` | `FR-07`, `FR-08`, `FR-09` | Community Contributions, Admin Moderation Queue, Owner-Only Pending Rules, Sphinx Documentation & Pytest Coverage |
| **Member 4** | S M Mashraful Islam | `SMMI` | `2230836` | `FR-10`, `FR-11`, `FR-12` | Material Requests, Collaborative Study Groups (Per-Member RBAC), Admin Audit Logs, TypeDoc & Trello/Discord Tracking |

---

## 2. Detailed Individual Contribution Breakdown

### 2.1 Member 1 (Team Lead): Tanjil Hasan Emon (`THE`, ID: `2331024`)
* **Assigned Requirements:** `FR-01` (Registration, Profile & Session Management), `FR-02` (Authentication, Refresh Rotation & RBAC Scopes), `FR-03` (Public Course Catalogue & `?q=` Search).
* **Backend & Security Engineering:**
  * Built authentication, Argon2id + pepper hashing, 15-minute HS256 JWT issuance, 7-day rotating `HMAC-SHA256` refresh tokens, and 5-attempt lockout protection (`backend/core/security.py`, `backend/services/auth.py`, `backend/services/session.py`, `backend/dependencies/auth.py`, `backend/api/v1/auth.py`, `backend/api/v1/me.py`).
  * Configured SQLAlchemy 2.0 + Supabase PostgreSQL Session Pooler engine (`backend/core/database.py`, `backend/core/config.py`) and expanded idempotent IUB demo seeder (`backend/scripts/seed_final_demo.py`).
  * Hardened backend quality gates: achieved `349/349` (`100.0%`) Google-style docstring coverage (`test_docstring_coverage.py`), resolved GitHub CodeQL High Alert #1 (`HMAC-SHA256`), Bandit `B108`, and Ruff `F401` issues.
* **DevOps, CI/CD & Cloud Deployment:**
  * Engineered `.github/workflows/ci.yml` (Ruff, Bandit, Pytest, Sphinx, Node 22 `tsc` + Vite), `.github/workflows/codeql.yml` (Python + JS/TS), and unified **Vercel Services** deployment (`vercel.json`).
* **Frontend & Documentation:**
  * Implemented global Axios refresh-token interceptor & plain-language error recovery (`frontend/src/api/client.ts`), Breadcrumbs (`Breadcrumbs.tsx`), Quick Help & Shortcuts modal (`HelpShortcutsModal.tsx`), and Auth/Dashboard flows.
  * Led SRS v2.0, SDS v2.0, ECB Architecture (`04`), Python Coding Standards (`05`), Code Review Findings (`09`), Git/CI Evidence (`10`), Unit Testing (`11`), and final report assembly.

### 2.2 Member 2: Tanjil Sarkar (`TS`, ID: `2312026`)
* **Assigned Requirements:** `FR-04` (Admin Course CRUD), `FR-05` (Browse & Filter Public Materials), `FR-06` (Admin Core Materials CRUD).
* **Backend Engineering:**
  * Implemented Course and Core Material routers, services, repositories, and Pydantic v2 URL/type validators (`backend/api/v1/courses.py`, `backend/api/v1/core_materials.py`, `backend/services/course.py`, `backend/services/core_material.py`, `backend/repositories/course.py`, `backend/repositories/core_material.py`, `backend/schemas/course.py`, `backend/schemas/core_material.py`).
* **Frontend & Usability Engineering:**
  * Developed the Swiss Academic Archive Course Catalogue (`CourseListPage.tsx` with Department/Level sidebar filters, Grid/Table toggle, Quick Orientation Strip, and Active Filter Chips), Admin Courses (`AdminCoursesPage.tsx`), and Admin Core Materials (`AdminMaterialsPage.tsx`) screens.
  * Executed Light/Carbon Dark theme consistency checks and desktop/mobile (`375px`) responsiveness audits.
* **Documentation & QA:**
  * Co-authored TypeScript/React Coding Standards (`05`), UI Design Specification (`07`), and Nielsen's 10 Usability Heuristics evaluation (`08` â€” Lighthouse & WAVE audits).

### 2.3 Member 3: Md Jawad Abdullah (`MJA`, ID: `2230325`)
* **Assigned Requirements:** `FR-07` (Submit Pending Contribution), `FR-08` (Admin Contribution Moderation), `FR-09` (Owner-Only Pending Edit & Withdrawal).
* **Backend Engineering:**
  * Built the moderated Contribution lifecycle (`pending -> approved | rejected`), service-layer ownership rules, and audit-log hooks (`backend/api/v1/contributions.py`, `backend/services/contribution.py`, `backend/repositories/contribution.py`, `backend/models/contribution.py`, `backend/schemas/contribution.py`).
* **Frontend Engineering:**
  * Built Contribution submission, public approved-material filtering, personal pending management, and Admin Moderation Queue workflows (`CourseDetailPage.tsx`, `AdminModerationPage.tsx`, `ConfirmModal.tsx` delete guards, and Copy Link buttons).
* **Documentation & QA:**
  * Configured **Sphinx** (`docs/source/conf.py`, `index.rst`, `entity_layer.rst`, `control_layer.rst`, `boundary_layer.rst`), authored Source Code Documentation Tools (`06`), and contributed to `test_full_platform_api.py` and Unit Testing documentation (`11`).

### 2.4 Member 4: S M Mashraful Islam (`SMMI`, ID: `2230836`)
* **Assigned Requirements:** `FR-10` (Submit Material Request), `FR-11` (Browse Material Requests), `FR-12` (Fulfill/Delete Requests, Study Groups & Admin Oversight).
* **Backend Engineering:**
  * Implemented course-linked and new-course Material Requests (`backend/api/v1/requests.py`, `backend/services/request.py`, `backend/repositories/request.py`, `backend/models/request.py`), Collaborative Study Groups with fine-grained per-member permissions (`can_create`, `can_edit`, `can_assign` in `backend/api/v1/groups.py`, `backend/models/study_group.py`), and Admin Audit/Group endpoints (`backend/api/v1/admin_ops.py`).
* **Frontend Engineering:**
  * Built the Study Groups collaboration page (`GroupsPage.tsx`), Request tabs in `CourseDetailPage.tsx`, and Admin Activity/Groups tabs (`AdminActivityTab.tsx`, `AdminGroupsTab.tsx`).
* **Documentation & QA:**
  * Configured **TypeDoc** (`frontend/typedoc.json`), maintained the Trello Kanban board and Discord sprint logs, authored Section 3 (`03-Trello-and-Discord-Usage.md`), and verified Study Group RBAC test scenarios in `test_security_rbac.py`.

---

## 3. Documentation & Wiki Section Ownership Matrix

| Section # | GitHub Wiki Page / Report Section | Lead Author(s) |
|---:|---|---|
| 1 | `01-Software-Requirements-Specification` (SRS v2.0) | Tanjil Hasan Emon (`THE`) & All Members |
| 2 | `02-Software-Design-Specification` (SDS v2.0) | Tanjil Hasan Emon (`THE`) & All Members |
| 3 | `03-Trello-and-Discord-Usage` | S M Mashraful Islam (`SMMI`) & Tanjil Hasan Emon (`THE`) |
| 4 | `04-Architectural-Pattern-ECB` | Tanjil Hasan Emon (`THE`) |
| 5 | `05-Coding-Standards-and-Guidelines` | Tanjil Hasan Emon (`THE`) & Tanjil Sarkar (`TS`) |
| 6 | `06-Source-Code-Documentation-Tools` (Sphinx & TypeDoc) | Md Jawad Abdullah (`MJA`) & S M Mashraful Islam (`SMMI`) |
| 7 | `07-UI-Design` | Tanjil Sarkar (`TS`) & Tanjil Hasan Emon (`THE`) |
| 8 | `08-Nielsens-Usability-Heuristics` | Tanjil Sarkar (`TS`) & Tanjil Hasan Emon (`THE`) |
| 9 | `09-Code-Review-Tools-and-Findings` | Tanjil Hasan Emon (`THE`) & All Members |
| 10 | `10-Evidence-of-Git-and-CI-Usage` | Tanjil Hasan Emon (`THE`) |
| 11 | `11-Unit-Testing-Coverage-and-Quality` | Tanjil Hasan Emon (`THE`) & Md Jawad Abdullah (`MJA`) |
| 12 | `12-Individual-Team-Member-Contributions` | All Four Team Members |

---

## 4. Team Contribution Sign-Off

Each team member below confirms that the contribution breakdown accurately reflects their work on PassDown for CSE 451 (Software Engineering) at Independent University, Bangladesh (IUB):

| Full Name | Student ID | Role | Confirmation | Date |
|---|---|---|---|---|
| Tanjil Hasan Emon | `2331024` | Member 1 (Team Lead) | Confirmed | November 2026 |
| Tanjil Sarkar | `2312026` | Member 2 | Confirmed | November 2026 |
| Md Jawad Abdullah | `2230325` | Member 3 | Confirmed | November 2026 |
| S M Mashraful Islam | `2230836` | Member 4 | Confirmed | November 2026 |

---
