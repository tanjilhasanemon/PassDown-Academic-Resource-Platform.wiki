# Section 1: Software Requirements Specification (SRS)

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)  
**Version:** 1.1 (Aligned to Final Production Build)

## 1.1 Purpose & Product Scope
PassDown is a full-stack academic resource-sharing web application built for university students at IUB. Instead of hosting raw files directly, PassDown organizes validated external HTTPS links to study resources (`slides`, `notes`, `past_paper`, `book`, `other`) by course, department, and level, pairs admin-curated **Core Materials** with moderated student **Contributions**, tracks **Resource Requests**, and supports **Collaborative Study Groups** with per-member permissions.

### In-Scope Capabilities
* Public browsing, searching (`?q=`), department/level filtering, and sorting of the IUB course catalogue.
* Student registration (`POST /api/v1/auth/register`) and authentication (`POST /api/v1/auth/login`) with **Argon2id** password hashing + server-side pepper, **15-minute JWT access tokens**, **7-day rotating refresh tokens** (`POST /api/v1/auth/refresh`), and server-side session revocation (`POST /api/v1/auth/logout`).
* Role-Based Access Control (RBAC) across `guest`, `student`, and `admin` roles with fine-grained OAuth2 security scopes.
* Admin management of Courses, Core Materials, Users (ban/unban, role management, session revocation, lockout unlock), and Activity Audit Logs (filtering, CSV export, purge).
* Student submission of `pending` Contributions, Admin moderation (`approved` / `rejected`), and owner-only editing/withdrawal while `pending`.
* Course Resource Requests (`open` -> `fulfilled`) and Collaborative Study Groups with fine-grained member permissions (`can_create`, `can_edit`, `can_assign`).

### Out-of-Scope (Explicitly Deferred)
* Direct binary file uploads/hosting, real-time chat, AI/ML recommendations, payments, and automated external URL reachability polling.

## 1.2 User Classes & Roles

| User Class | Access Level | Primary Responsibilities |
| :--- | :--- | :--- |
| **Guest** | Unauthenticated (Public Read) | Browse/search courses, view Core Materials, approved Contributions, and Requests; register a Student account. |
| **Student** | Authenticated (`student` role) | Manage profile & active sessions (`/api/v1/me`), submit/edit/withdraw pending Contributions, submit/fulfill own Requests, create & collaborate in Study Groups. |
| **Admin** | Provisioned Curator (`admin` role) | Full CRUD on Courses & Core Materials, moderate Contributions, manage Users & Study Groups, inspect/export Audit Logs and Security Overview. |

## 1.3 Functional Requirements Summary (`FR-01` to `FR-12`)

| ID | Requirement Title | Owner | Primary API Endpoints | Key Acceptance Rule |
| :--- | :--- | :---: | :--- | :--- |
| **FR-01** | Register & View Safe Profile | `THE` | `POST /api/v1/auth/register`, `GET /api/v1/me` | Public registration forces `role=student`; Argon2id hash never returned; duplicate email returns `409`. |
| **FR-02** | Authenticate & Authorize Sessions | `THE` | `POST /api/v1/auth/login`, `/refresh`, `/logout` | Issues 15-min JWT + 7-day rotating refresh token; revokes old refresh token on rotation; `401`/`403` enforced server-side. |
| **FR-03** | Browse & Search Courses | `THE` | `GET /api/v1/courses?q=`, `GET /api/v1/courses/{id}` | Public search by course code or title; unknown ID returns `404`. |
| **FR-04** | Manage Courses (Admin CRUD) | `TS` | `POST /PUT /DELETE /api/v1/courses` | Requires `courses:write` scope; duplicate code returns `409`; Guest/Student denied with `401`/`403`. |
| **FR-05** | Browse & Filter Public Materials | `TS` | `GET /api/v1/courses/{id}/core-materials`, `/contributions` | Filter by `type` (`slides`, `notes`, `past_paper`, `book`, `other`); `pending`/`rejected` contributions never exposed publicly. |
| **FR-06** | Manage Core Materials | `TS` | `POST /courses/{id}/core-materials`, `PUT /DELETE /core-materials/{id}` | Requires `materials:write`; rejects non-HTTP(S) URLs (e.g., `javascript:`) with `422`. |
| **FR-07** | Submit a Contribution | `MJA` | `POST /api/v1/courses/{id}/contributions` | Requires `contributions:write`; forced initial status `pending`; hidden from public until moderated. |
| **FR-08** | Moderate Contributions | `MJA` | `GET /api/v1/contributions`, `PATCH /api/v1/contributions/{id}/status` | Requires `contributions:moderate`; transitions `pending` to `approved` (public) or `rejected` (hidden). |
| **FR-09** | Manage Own Pending Contribution | `MJA` | `PUT /DELETE /api/v1/contributions/{id}` | Service-layer ownership check; Students can only edit/withdraw their own `pending` contributions. |
| **FR-10** | Submit a Resource Request | `SMMI` | `POST /api/v1/courses/{id}/requests`, `POST /api/v1/requests` | Requires `requests:write`; requires trimmed `title` (5–200 chars); initial status `open`. |
| **FR-11** | Browse Resource Requests | `SMMI` | `GET /api/v1/courses/{id}/requests`, `GET /api/v1/requests` | Public read access showing `open` and `fulfilled` status badges without exposing write controls to Guests. |
| **FR-12** | Fulfill / Delete Requests & Study Groups | `SMMI` | `PATCH /api/v1/requests/{id}/fulfill`, `DELETE /api/v1/requests/{id}`, `/api/v1/groups/*` | Owner or Admin only (`403` for other students); Study Groups enforce `can_create`, `can_edit`, `can_assign`. |

## 1.4 Non-Functional Requirements (`NFR-01` to `NFR-12`)

| ID | Category | Concrete Specification & Verification |
| :--- | :--- | :--- |
| **NFR-01** | Password Security | Passwords hashed using Argon2id (`argon2-cffi`) with server-side pepper; never stored or returned in plaintext. |
| **NFR-02** | Session & Token Security | HS256 JWTs signed with environment `JWT_SECRET`, 15-min expiry, 7-day rotating refresh tokens, and 5-attempt account lockout. |
| **NFR-03** | Authorization Enforcement | All role, scope, and ownership checks enforced in FastAPI dependencies & Control Services (`401`/`403` verified via `test_security_rbac.py`). |
| **NFR-04** | Security Headers & Config | Middleware attaches `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, and `CSP`; zero secrets committed to Git. |
| **NFR-05** | Performance | Indexed queries and SQLAlchemy `QueuePool` (`pool_pre_ping=True`) keep warm API responses under 2s p95. |
| **NFR-06** | Usability | Explicit loading, empty, and actionable error states across all views; evaluated against Nielsen's 10 Heuristics. |
| **NFR-07** | Responsiveness | Responsive Swiss Academic Archive layout tested across desktop (`1440px`) and mobile (`375px`) viewports with light & dark themes. |
| **NFR-08** | Reliability | Consistent HTTP status codes (`200`, `201`, `204`, `401`, `403`, `404`, `409`, `422`) and transactional rollbacks on DB errors. |
| **NFR-09** | Maintainability | Strict Entity–Control–Boundary layering (`models`/`repositories` -> `services`/`core` -> `api/v1`/`schemas` -> `frontend/src`). |
| **NFR-10** | Data Integrity | Unique constraints on user emails and course codes; Pydantic v2 URL & enum validators; FK integrity. |
| **NFR-11** | Portability | Single-repo Vercel Services (`vercel.json`) + Supabase PostgreSQL deployment, plus local SQLite fallback. |
| **NFR-12** | Quality & Evidence | 100.0% backend docstring coverage (`349/349`), automated Ruff/Bandit/CodeQL/Pytest CI pipeline on every push. |
