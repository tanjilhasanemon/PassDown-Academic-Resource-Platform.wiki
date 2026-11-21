# Section 12: Individual Team Member Contributions

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 12.1 Member-by-Member Contribution Breakdown

| Member & Student ID | Assigned SRS Scope | Technical & Engineering Deliverables | Documentation & QA Contributions |
| :--- | :---: | :--- | :--- |
| **Tanjil Hasan Emon (`THE`)**<br/>ID: `2331024`<br/>*Team Lead* | `FR-01`, `FR-02`, `FR-03` | Implemented Argon2id + JWT + rotating refresh token authentication (`core/security.py`, `services/auth.py`, `api/v1/auth.py`, `api/v1/me.py`), RBAC dependency guards, course search API, Vercel Services + Supabase PostgreSQL deployment (`vercel.json`), and GitHub Actions CI + CodeQL workflows. | Authored SRS, SDS, ECB Architecture, Python Coding Standards, CI/CD & Code Review sections; enforced `349/349` docstring coverage and led final report assembly. |
| **Tanjil Sarkar (`TS`)**<br/>ID: `2312026` | `FR-04`, `FR-05`, `FR-06` | Built Admin Course CRUD (`api/v1/courses.py`, `services/course.py`, `repositories/course.py`), Core Materials management (`api/v1/core_materials.py`, `services/core_material.py`), and frontend Course Catalog/Detail filtering views (`CourseListPage.tsx`, `AdminCoursesPage.tsx`, `AdminMaterialsPage.tsx`). | Authored TypeScript/React Coding Standards, UI Design screens, and Lighthouse/WAVE responsiveness verification. |
| **Md Jawad Abdullah (`MJA`)**<br/>ID: `2230325` | `FR-07`, `FR-08`, `FR-09` | Developed Community Contribution submission, Admin moderation workflow (`pending -> approved / rejected`), and service-layer ownership checks (`api/v1/contributions.py`, `services/contribution.py`, `repositories/contribution.py`, moderation UI). | Configured Sphinx backend documentation (`docs/source/conf.py`, `.rst` layer specs), contributed to contribution unit tests and Nielsen heuristics audit. |
| **S M Mashraful Islam (`SMMI`)**<br/>ID: `2230836` | `FR-10`, `FR-11`, `FR-12` | Implemented Course Resource Requests (`api/v1/requests.py`, `services/request.py`), Collaborative Study Groups with fine-grained permissions (`api/v1/groups.py`, `GroupsPage.tsx`), and Admin Operations / Audit Log views (`AdminActivityTab.tsx`, `AdminGroupsTab.tsx`). | Configured TypeDoc (`frontend/typedoc.json`), maintained Trello/Discord sprint logs, and verified request & study group RBAC test cases. |

## 12.2 Contribution Sign-Off

| Name | Student ID | Signature / Confirmation | Date |
| :--- | :---: | :--- | :--- |
| Tanjil Hasan Emon | `2331024` | Confirmed | November 2026 |
| Tanjil Sarkar | `2312026` | Confirmed | November 2026 |
| Md Jawad Abdullah | `2230325` | Confirmed | November 2026 |
| S M Mashraful Islam | `2230836` | Confirmed | November 2026 |
