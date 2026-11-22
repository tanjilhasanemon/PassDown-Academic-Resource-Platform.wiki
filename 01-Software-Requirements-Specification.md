# PassDown
## Software Requirements Specification

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Submission |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |
| Submission date | November 2026 |

### Team information

| Role | Full name | Initials | Student ID | Assigned Functional Requirements |
|---|---|---|---|---|
| Team Leader (Member 1) | Tanjil Hasan Emon | `THE` | `2331024` | `FR-01`, `FR-02`, `FR-03` |
| Member 2 | Tanjil Sarkar | `TS` | `2312026` | `FR-04`, `FR-05`, `FR-06` |
| Member 3 | Md Jawad Abdullah | `MJA` | `2230325` | `FR-07`, `FR-08`, `FR-09` |
| Member 4 | S M Mashraful Islam | `SMMI` | `2230836` | `FR-10`, `FR-11`, `FR-12` |

### Executive summary

PassDown is a full-stack, web-based academic resource-sharing platform built for students at Independent University, Bangladesh (IUB) to preview courses, discover trusted study materials, submit peer contributions, request missing resources, and collaborate in permission-controlled Study Groups. The platform separates admin-curated **Core Materials** from student **Contributions** that remain hidden until moderation, and stores validated external HTTP(S) links and metadata rather than hosting raw binary files. Built on **React 19 + TypeScript + Vite 8**, **FastAPI + Pydantic v2 + SQLAlchemy 2.0**, and **Supabase PostgreSQL** (deployed as a unified **Vercel Services** project), PassDown enforces defense-in-depth security using **Argon2id** password hashing with server-side pepper, **15-minute JWT access tokens**, **7-day rotating refresh tokens** (`HMAC-SHA256` hashed in `user_session`), **account lockout protection**, fine-grained **OAuth2 security scopes**, and an **Admin Security & Audit Hub**. This SRS defines the upgraded production scope, user roles, detailed multi-level user stories and confirmation criteria (`FR-01`â€“`FR-12`), non-functional requirements, external interfaces, business rules, and verification plan.

---

## 1. Introduction

### 1.1 Purpose

PassDown is a web-based academic resource-sharing platform for university students. It provides a reliable, course-wise catalogue of validated external links to learning materials, a moderated peer-contribution pipeline, a structured course request board, and collaborative course-linked study groups.

This SRS defines **what PassDown must do**, the quality and security constraints it must satisfy, the actors and permissions involved, and the confirmation criteria used for implementation, automated testing, and final evaluation. It is the shared baseline for the product team, developers, QA testers, demonstrators, and the CSE 451 course evaluator.

The system stores validated external links and structured metadata; it does **not** upload or host binary files directly.

### 1.2 Intended audience

| Audience | How this document is used |
|---|---|
| Course instructor/evaluator | Review scope, multi-level user stories, security depth, and verifiable evidence of requirements satisfaction. |
| Team Lead (`THE`) | Control scope, enforce architectural and security standards, manage Trello cards, and verify release readiness. |
| Developers | Implement FastAPI routers, services, repositories, Pydantic schemas, React pages, and deployment behavior. |
| Test/QA owners | Translate every confirmation criterion into automated Pytest unit/integration/RBAC tests and manual browser checks. |
| Student users | Understand supported workflows, visibility rules, session safety, and study group permissions. |
| Future maintainers | Understand the ECB architecture, security trade-offs, approved design decisions, and deferred scope. |

### 1.3 Intended use

The team shall use this SRS to:

1. organize the core platform into exactly 12 primary functional requirements (`FR-01` through `FR-12`) equally owned across 4 team members (3 FRs each);
2. track every requirement through Trello cards linked to GitHub Pull Requests and automated CI checks;
3. implement only behavior grounded in this specification or an approved enhancement record;
4. derive unit tests, API integration tests, RBAC security matrix tests, and live demonstration scenarios;
5. review progress and scope alignment during weekly team syncs; and
6. prove completion through reproducible technical evidence (CI runs, Pytest coverage, Sphinx/TypeDoc builds, and live deployment) rather than verbal claims.

Discord is used for team communication and decision logs. Trello is the official source of task status. Git pull requests, GitHub Actions CI/CodeQL runs, and Pytest reports are the technical evidence.

### 1.4 Product scope

#### In scope for the production release

- Public browsing, searching (`?q=`), department/level filtering (`100`â€“`400`), sorting, and Grid/Table viewing of the IUB course catalogue.
- Student registration, profile management (`/api/v1/me`), password change, and active session inspection/revocation using **Argon2id** hashing with server-side pepper.
- Stateless **15-minute JWT access tokens** paired with **7-day rotating refresh tokens** (`HMAC-SHA256` digest stored server-side in `user_session`), brute-force account lockout (5 failed attempts / 15-minute lock), and server-side logout revocation.
- Role-Based Access Control (RBAC) for `admin` and `student` users across 9 explicit OAuth2 security scopes, with unauthenticated `guest` read-only access to public features.
- Admin management of Courses, Core Materials, Users (search, ban/unban with reason, role promotion/demotion with self-protection, lockout unlock, session revocation, CSV export), Study Groups, and Activity Audit Logs (filter, CSV export, purge).
- Student-submitted Contributions forced to `pending` until Admin approval (`approved`) or rejection (`rejected`), plus owner-only editing/withdrawal while `pending`.
- Student Requests for missing course materials (`open` -> `fulfilled`) with course-linked and general new-course request support.
- Collaborative **Study Groups** (`/api/v1/groups`) with fine-grained per-member permissions (`can_create`, `can_edit`, `can_assign`) and shared resource boards.
- Responsive **Swiss Academic Archive** frontend (React 19, TypeScript 7, Vite 8, Light & Carbon Dark themes) and FastAPI REST backend (`/api/v1/*`, `/api/health`, `/api/docs`).
- Managed PostgreSQL persistence on **Supabase** (via SQLAlchemy 2.0 + `psycopg[binary]` + Alembic) deployed on a unified **Vercel Services** project, with automatic SQLite fallback for local/CI testing.

#### Goals

1. Give IUB students one dependable, searchable academic archive to preview courses and locate verified study links before and during a semester.
2. Preserve a trusted baseline through admin-curated Core Materials while enabling peer participation without ever leaking unreviewed links to the public.
3. Support structured peer collaboration through course-linked Study Groups and transparent Resource Requests.
4. Demonstrate a production-grade full-stack engineering system with Argon2id + rotating refresh-token auth, fine-grained RBAC scopes, Entityâ€“Controlâ€“Boundary architecture, 100% backend docstring coverage (`349/349`), automated static code review (Ruff, Bandit, CodeQL, `tsc`), and comprehensive automated testing.

#### Explicitly out of scope

- Direct binary file upload, file hosting, or cloud object storage of course documents.
- Real-time WebSocket chat, direct messaging, or push notifications.
- AI/ML course recommendations or vector semantic search.
- Payments, subscriptions, or commercial monetization tiers.
- Native iOS/Android mobile applications.
- Upvotes, threaded comments, contributor leaderboards, and automated background URL reachability crawlers.

### 1.5 Definitions and abbreviations

| Term | Definition |
|---|---|
| **Admin** | A trusted platform curator provisioned via controlled seeding or promoted by an existing Admin (never via public signup). |
| **Student** | An authenticated registered user assigned the default `student` role and standard student OAuth2 scopes. |
| **Guest** | An unauthenticated visitor with public read-only access to courses, Core Materials, approved Contributions, and Requests. |
| **Core Material** | An admin-curated external HTTP(S) resource link that is immediately visible on the public course page. |
| **Contribution** | A user-submitted external HTTP(S) resource link that begins in `pending` status and requires Admin moderation before public visibility. |
| **Material Request** | A course-specific (or new-course) post asking the community for a missing study resource (`open` or `fulfilled`). |
| **Study Group** | A collaborative course-linked workspace with an owner, members holding granular permission flags (`can_create`, `can_edit`, `can_assign`), and shared resources. |
| **RBAC** | Role-Based Access Control separating identity roles (`student`, `admin`) from fine-grained OAuth2 security scopes. |
| **JWT** | JSON Web Token (HS256-signed, 15-minute lifetime) carrying subject ID, role, and granted security scopes. |
| **Refresh Token Rotation** | Mechanism where each `POST /api/v1/auth/refresh` call issues a new 7-day refresh token and immediately invalidates the previous token's server-side `UserSession` record. |
| **Scope** | A fine-grained OAuth2 permission string (e.g., `courses:write`, `contributions:moderate`, `users:manage`). |
| **Audit Log** | Immutable server-side trail (`audit_log`) recording authentication events, CRUD mutations, moderation decisions, and admin actions. |
| **Confirmation part** | Structured User-Facing Success/Failure outcomes plus BDD Given/When/Then acceptance criteria proving a user story is satisfied. |

### 1.6 Risk definitions

| Risk | Impact | Mitigation and confirmation |
|---|---|---|
| Unreviewed or malicious (`javascript:`, phishing) links become public | High | Contributions default to `pending` server-side; only Admin `approved` status is exposed publicly. Pydantic `validate_http_url()` rejects non-`http`/`https` schemes (`422`) and `test_invalid_non_https_material_url_rejected` verifies enforcement. |
| Unauthorized user performs an admin, moderation, or non-owner action | High | Every mutating endpoint enforces JWT validation, FastAPI `Security(..., scopes=[...])`, and service-layer ownership checks; verified by `test_security_rbac.py` and `test_full_platform_api.py`. |
| Stolen refresh token or brute-force password attack compromises an account | High | Passwords use Argon2id + pepper; refresh tokens are stored as keyed `HMAC-SHA256` digests and rotated on every use; accounts lock for 15 minutes after 5 failed login attempts; users and admins can revoke sessions server-side. |
| Passwords, tokens, or database credentials leak into Git or API responses | High | `UserRead` strictly excludes `password_hash`; `.env` is gitignored; Bandit (`-ll`) and GitHub CodeQL scan every push automatically. |
| Accidental admin self-lockout or privilege abuse | High | Admin safety guards block an Admin from demoting their own role (`403`) or banning another Admin (`403`), verified by `test_rbac_admin_safety_rules`. |
| Serverless cold start or IPv6 mismatch disrupts production database access | Medium | Production uses Supabase **Session Pooler** (IPv4 port `5432`) with SQLAlchemy `QueuePool` (`pool_pre_ping=True`, `prepare_threshold=None`); cold starts are documented as an accepted free-tier limitation. |
| External links hosted on third-party sites expire over time | Medium | PassDown stores validated URLs and descriptions; automated link-rot checking is explicitly deferred and disclosed in the UI and documentation. |
| Scope creep or inconsistent documentation across team members | Medium | This SRS and the 12-section GitHub Wiki serve as the synchronized baseline; Trello cards require acceptance criteria and green CI before moving to `Done`. |

---

## 2. Overall description

### 2.1 Product perspective

PassDown is a standalone full-stack web application combining a React 19 + TypeScript Single-Page Application, a FastAPI REST backend, and a managed Supabase PostgreSQL database. Production deployment runs inside a single unified **Vercel Services** project (`vercel.json`) routing `/api/(.*)` to the FastAPI backend service and `/(.*)` to the Vite frontend service on one HTTPS domain.

```text
Browser (Desktop / Mobile â€” Light & Carbon Dark Themes)
  â”‚ HTTPS
  â–¼
React 19 + TypeScript 7 + Vite 8 SPA â”€â”€ /api/v1 â”€â”€â–º FastAPI Routers & Pydantic v2 Schemas
                                                          â”‚ (Boundary Layer)
                                                          â–¼
                                                    Services, Argon2id/JWT & RBAC Scopes
                                                          â”‚ (Control Layer)
                                                          â–¼
                                                    Repositories & SQLAlchemy 2.0 ORM
                                                          â”‚ (Entity Layer)
                                                          â–¼
                                                    PostgreSQL (Supabase Session Pooler)
```

The backend strictly preserves the Entityâ€“Controlâ€“Boundary (ECB) layered separation:

```text
api/v1 (Routers) â†’ services (Business Logic) â†’ repositories (Data Access) â†’ models (ORM / PostgreSQL)
        â”‚                      â”‚
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€ schemas (Pydantic v2), dependencies/auth.py, core/security.py, core/audit.py
```

Routers handle HTTP transport, status codes, and OAuth2 scope declarations; services enforce domain rules, state transitions, and ownership; repositories execute parameterized SQLAlchemy queries; and schemas validate inputs and strip sensitive fields. The frontend is never trusted as a security boundary.

### 2.2 User classes and characteristics

| User class | Characteristics | Main needs |
|---|---|---|
| **Guest** | Unauthenticated visitor (e.g., prospective or newly enrolled IUB student exploring courses). | Browse and search courses (`?q=`), filter by department/level, inspect Core Materials, read approved Contributions and Requests, and register a Student account without friction. |
| **Student** | Registered and authenticated IUB student (`role=student`). | Maintain a secure session (login, refresh rotation, logout, active session revocation), manage profile/password, submit and edit/withdraw own pending Contributions, post and fulfill own Requests, and collaborate in Study Groups. |
| **Admin** | Trusted platform curator (`role=admin`) provisioned outside public signup. | Maintain the course catalogue and Core Materials, moderate pending Contributions, manage users (search, ban/unban, role changes, unlock, session revocation), oversee Study Groups, and audit platform activity/security metrics. |

### 2.3 User needs

1. A student needs to preview an IUB course (materials, syllabus links, past papers) before registering or preparing for exams, without hitting a forced login wall.
2. A student needs clear visual distinction between official admin-verified **Core Materials** and peer-submitted **Approved Contributions**.
3. A student needs a safe, intuitive way to contribute study links, fix mistakes while pending, request missing resources, and organize group exam prep with controlled member permissions.
4. An administrator needs a centralized Admin Hub for course/material CRUD, pending moderation, user safety controls, and exportable audit trails.
5. The CSE 451 evaluator needs verifiable engineering rigor: clean ECB separation, Argon2id + JWT + RBAC enforcement, 100% documented code, automated static analysis, and comprehensive unit/integration tests.

### 2.4 Operating environment

- **Client Browsers:** Modern evergreen desktop and mobile browsers (Chrome, Edge, Firefox, Safari) with JavaScript enabled.
- **Frontend:** React `^19.3.0`, TypeScript `^7.0.2`, Vite `^8.3.2`, React Router `^7.18.4`, Axios `^1.20.0`, Lucide React `^1.60.0`, pure Swiss Academic Archive CSS (`Plus Jakarta Sans` + `JetBrains Mono`).
- **Backend:** Python `3.11+`, FastAPI `>=0.141.1`, Pydantic v2 (`pydantic-settings`), SQLAlchemy `>=2.0.36`, Alembic `>=1.14.0`, `argon2-cffi`, `PyJWT`, `psycopg[binary]`.
- **Database:** Supabase managed PostgreSQL (Session Pooler URI in production) with automatic SQLite fallback for local development and GitHub Actions CI.
- **Development:** Backend via Uvicorn on `http://127.0.0.1:8000` (`/api/docs`), frontend via Vite dev server on `http://localhost:5173` (proxying `/api`).
- **Production:** Single HTTPS origin via **Vercel Services** (`vercel.json`).

### 2.5 Constraints

- Zero-budget / free-tier cloud hosting (Vercel Hobby + Supabase Free Tier).
- No server-side binary file upload or storage; external links must pass strict `http://` or `https://` validation.
- Public registration is strictly locked to `role=student`; Admin accounts cannot be self-registered.
- Every backend module, class, and function must maintain `100.0%` Google-style docstring coverage (enforced automatically by `test_docstring_coverage.py`).
- All code must pass automated Ruff, Bandit (`-ll`), TypeScript (`tsc`), GitHub CodeQL, Pytest, and Sphinx documentation checks in CI before release.

### 2.6 Assumptions and dependencies

- Students host actual study files (PDFs, decks, repositories) on trusted external platforms such as Google Drive, OneDrive, GitHub, OpenStax, or university portals.
- Environment variables (`DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGINS`) are injected securely via Vercel Environment Variables and never committed to Git.
- Initial demo users, 11 IUB courses across 5 departments, sample materials, contributions, requests, and 4 study groups are seeded idempotently on startup (`seed_final_demo.py`).
- External link availability depends on third-party hosts; automated link-reachability polling is outside MVP scope.

### 2.7 Approved design decisions

The following engineering decisions align the SRS baseline directly with the final deployed PassDown architecture:

| Decision | Final Production Implementation |
|---|---|
| Deployment architecture | Unified **Vercel Services** (`vercel.json`) hosting both FastAPI (`/api/*`) and Vite (`/*`) on one HTTPS domain backed by **Supabase PostgreSQL (Session Pooler)**. |
| Password & token security | Upgraded from `bcrypt` to **Argon2id** (`argon2-cffi`) with server-side pepper; paired 15-minute HS256 JWT access tokens with 7-day rotating refresh tokens stored as keyed `HMAC-SHA256` digests in `user_session`. |
| Profile & personal hub | Consolidated authenticated user endpoints under `/api/v1/me` (`GET/PATCH /me`, `/me/password`, `/me/sessions`, `/me/summary`, `/me/contributions`, `/me/requests`). |
| Course search & discovery | Standardized course search query parameter to `?q=` (`GET /api/v1/courses?q=`) alongside frontend department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`), level (`100`â€“`400`), sort, and Grid/Table controls. |
| Contribution moderation API | Unified moderation transition into `PATCH /api/v1/contributions/{id}/status` accepting `{"status": "approved" | "rejected"}` with full `AuditLog` recording. |
| Request schema & scope | Upgraded `MaterialRequestCreate` to require a concise `title` (5â€“200 chars) plus optional `description` and optional `course_id` (supporting both course-specific and new-course requests). |
| Collaborative Study Groups & Admin Hub | Implemented `/api/v1/groups/*` (granular per-member `can_create`, `can_edit`, `can_assign` RBAC) and `/api/v1/admin/*` (user search/ban/role/unlock, bulk actions, CSV audit export, security telemetry) while preserving the 12-FR ownership structure. |
| Security response headers | Added HTTP middleware attaching `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `Content-Security-Policy`. |

---

## 3. Requirements

### 3.1 Functional requirements â€” multi-level user stories with confirmation

The following are the **exact 12 primary functions** for PassDown (`FR-01` through `FR-12`), distributed equally across the four team members (3 FRs per member). Each requirement is decomposed with deep engineering rigor: **Business Context**, **Multi-Level User Stories**, **User-Facing Success & Failure Confirmations**, **BDD Acceptance Criteria (`Given / When / Then`)** spanning normal, boundary, invalid, and security/exceptional cases, **Exact Implemented Endpoints**, and **Automated Verification Evidence**.

---

#### FR-01 â€” Register, manage user profile, and control active sessions *(Owner: Member 1 â€” Tanjil Hasan Emon `THE`, ID: `2331024`)*

**Business Context & Rationale:**  
Account onboarding and identity hygiene are the foundation of trust on an academic platform. Prospective IUB students need frictionless sign-up without exposing credentials or allowing privilege escalation, while authenticated users need full visibility into their identity, personal activity summary, password rotation, and active login sessions across devices (e.g., revoking a forgotten lab computer session).

* **User Story 1A â€” Prospective Student Registration:**  
  As a **prospective IUB student (Guest)**, I want to register an account using my full name, unique email address, and a strong password, so that I can securely unlock contribution, request, and study-group features without ever risking plaintext credential exposure or unauthorized role elevation.
* **User Story 1B â€” Safe Profile Inspection & Self-Service Updates:**  
  As an **authenticated Student or Admin**, I want to view my safe profile (`/api/v1/me`), update my display name (`PATCH /api/v1/me`), and change my password (`POST /api/v1/me/password`) by verifying my current password, so that my academic identity and account credentials stay accurate and secure.
* **User Story 1C â€” Personal Dashboard & Multi-Device Session Control:**  
  As an **authenticated Student or Admin**, I want to inspect my personal summary counts (`/api/v1/me/summary`), my own contributions and requests (`/api/v1/me/contributions`, `/api/v1/me/requests`), and revoke individual active sessions (`/api/v1/me/sessions/{id}`), so that I can track my academic activity and immediately terminate unrecognized logins.

**Actors:** Guest (registering); Authenticated Student or Admin (managing own profile, password, and sessions).  
**Authorization:** `POST /api/v1/auth/register` is public; `/api/v1/me*` endpoints require a valid Bearer JWT with `profile:read` or `profile:write` scope.

**User-Facing Confirmation:**
* **Success:**
  * **(a)** On `/register`, the visitor sees labeled fields for **Full Name**, **Email Address**, and **Password**, with real-time client feedback and accessible labels.
  * **(b)** Submitting valid inputs (`POST /api/v1/auth/register`) normalizes the email (trimmed, lowercase), hashes the password via **Argon2id + server-side pepper**, forces `role="student"` regardless of any extra JSON fields, persists `AppUser`, logs an audit event, and returns `201 Created` (`UserRead`, strictly excluding `password_hash`).
  * **(c)** On `/dashboard`, the authenticated user sees their Name, Email, Role Badge (`student`/`admin`), account creation timestamp, contribution/request counts, and a live list of active sessions with one-click **Revoke Session** controls.
  * **(d)** Updating display name (`PATCH /api/v1/me`) or rotating password (`POST /api/v1/me/password`) persists immediately and updates the navbar identity without exposing sensitive hash material.
* **Failure (Display Message & HTTP Status):**
  * **(a)** `"An account with this email already exists."` â€” `HTTP 409 Conflict` (case-insensitive duplicate email check).
  * **(b)** `"Please enter a valid email address and a password meeting minimum length requirements."` â€” `HTTP 422 Unprocessable Entity` (Pydantic schema validation).
  * **(c)** `"Authentication required â€” please sign in to view or update your profile."` â€” `HTTP 401 Unauthorized` (missing, malformed, or expired Bearer token).
  * **(d)** `"Current password is incorrect."` â€” `HTTP 400 / 401` when attempting password change with a wrong current password.

**Technical BDD Confirmation / Acceptance Criteria:**
- **Normal â€” Valid Registration & Safe Profile:** **Given** a Guest submits a unique valid email, trimmed name, and strong password to `POST /api/v1/auth/register`, **when** the request succeeds, **then** the backend returns `201 Created` with `role == "student"`, stores an Argon2id hash (never plaintext), and subsequent `GET /api/v1/me` returns `id`, `name`, `email`, `role`, and `created_at` with `"password_hash"` absent from the JSON payload.
- **Security â€” Privilege Escalation Prevention:** **Given** a malicious registration payload includes `"role": "admin"` or `"is_active": false`, **when** `POST /api/v1/auth/register` processes the request, **then** Pydantic `extra="ignore"` and `AuthService` ignore the injected fields and strictly create a standard `student` account.
- **Boundary & Normalization â€” Email & Input Limits:** **Given** a visitor registers with surrounding whitespace or mixed-case email (e.g., `"  Student@IUB.edu.bd  "`), **when** persisted, **then** the email is normalized to lowercase and duplicate checks treat `"student@iub.edu.bd"` and `"STUDENT@iub.edu.bd"` as the same account (`409 Conflict`).
- **Invalid Input â€” Malformed Registration Payloads:** **Given** a payload with an invalid email format (`"not-an-email"`), a 1-character name, or a short password (`"123"`), **when** submitted to `POST /api/v1/auth/register`, **then** the API returns `422 Unprocessable Entity` and inserts zero database rows.
- **Exceptional â€” Session Revocation Isolation:** **Given** Student A requests `DELETE /api/v1/me/sessions/{session_id}` targeting a session belonging to Student B, **when** processed, **then** the service rejects the operation (`403`/`404`) and leaves Student B's session intact.

**Primary endpoints:** `POST /api/v1/auth/register`, `GET /api/v1/me`, `PATCH /api/v1/me`, `POST /api/v1/me/password`, `GET /api/v1/me/sessions`, `DELETE /api/v1/me/sessions/{session_id}`, `GET /api/v1/me/summary`, `GET /api/v1/me/contributions`, `GET /api/v1/me/requests`  
**Primary evidence:** `test_normal_password_hashing_and_verification`, `test_normal_register_and_view_me_profile_without_password_hash`, `test_invalid_registration_payloads_rejected`, `test_exception_duplicate_email_registration_returns_409`, `test_exception_verify_password_corrupted_hash_returns_false`.

---

#### FR-02 â€” Authenticate, rotate sessions, and authorize protected actions *(Owner: Member 1 â€” Tanjil Hasan Emon `THE`, ID: `2331024`)*

**Business Context & Rationale:**  
Simple static tokens without revocation or brute-force defense leave academic portals vulnerable to credential stuffing, stolen-token replay, and broken access control (OWASP A01/A07). PassDown therefore implements short-lived access tokens (`15 min`), rotating server-backed refresh tokens (`7 days`), progressive account lockout, generic login errors (preventing email enumeration), and strict server-side OAuth2 scope enforcement on every protected route.

* **User Story 2A â€” Credential Authentication & Brute-Force Lockout Protection:**  
  As a **registered Student or Admin**, I want to sign in with my email and password and be protected against automated password guessing, so that only I can obtain an authenticated session while failed login probes are throttled and logged.
* **User Story 2B â€” Silent Refresh Token Rotation & Server-Side Logout:**  
  As an **authenticated user**, I want my short-lived access token to renew seamlessly via a rotating refresh token and be invalidated immediately on logout, so that my active study session stays uninterrupted while stolen or logged-out tokens cannot be replayed.
* **User Story 2C â€” Role & OAuth2 Scope Enforcement Across Protected Endpoints:**  
  As a **platform security architect and Admin**, I want every protected API endpoint to verify both JWT authenticity and exact OAuth2 security scopes server-side, so that Guests (`401`) and under-privileged Students (`403`) can never bypass UI guards to mutate restricted resources.

**Actors:** Student and Admin (authenticating and refreshing); Guest (denied on protected endpoints).  
**Authorization:** `POST /api/v1/auth/login`, `/refresh`, and `/logout` are public entrypoints; all protected routes require `Security(get_current_user, scopes=[...])`.

**User-Facing Confirmation:**
* **Success:**
  * **(a)** On `/login`, entering valid credentials submits OAuth2 form data (`username`, `password`) to `POST /api/v1/auth/login`, verifies the Argon2id + pepper hash, resets `failed_attempts` to `0`, records a `UserSession` with a keyed `HMAC-SHA256` refresh token digest, logs `login_success` in `audit_log`, and returns `access_token` (15-min HS256 JWT with `sub`, `role`, `scopes`, `exp`) plus `refresh_token`.
  * **(b)** Calling `POST /api/v1/auth/refresh` with a valid active refresh token issues a brand-new access + refresh token pair and immediately revokes the previous refresh token so it can never be reused.
  * **(c)** Clicking **Sign Out** calls `POST /api/v1/auth/logout` (`204 No Content`), revoking the `UserSession` server-side and clearing client auth state.
  * **(d)** Role-aware navigation automatically reveals `/dashboard` and `/groups` to Students and `/admin` to Admins, while every backend route independently re-verifies scopes.
* **Failure (Display Message & HTTP Status):**
  * **(a)** `"Incorrect email or password."` â€” `HTTP 401 Unauthorized` (intentionally generic to prevent account enumeration; increments `failed_attempts`).
  * **(b)** `"Account temporarily locked due to too many failed login attempts. Try again later."` â€” `HTTP 423 / 403` after 5 consecutive failures (15-minute lockout window; Admin can unlock via `POST /api/v1/admin/users/{id}/unlock`).
  * **(c)** `"Account is deactivated or banned."` â€” `HTTP 403 Forbidden` (with ban reason surfaced if banned by an Admin).
  * **(d)** `"Session expired or invalid token â€” please sign in again."` â€” `HTTP 401 Unauthorized` (on expired/tampered JWT, revoked refresh token, or missing Bearer header).
  * **(e)** `"Insufficient permissions for this action."` â€” `HTTP 403 Forbidden` (valid Student JWT calling an Admin-scoped endpoint such as `/api/v1/admin/stats` or `POST /api/v1/courses`).

**Technical BDD Confirmation / Acceptance Criteria:**
- **Normal â€” Full Login, Rotation & Logout Lifecycle:** **Given** valid credentials for `student@passdown.edu`, **when** the user logs in, rotates via `POST /api/v1/auth/refresh`, and then calls `POST /api/v1/auth/logout`, **then** rotation returns a distinct new `refresh_token`, the old refresh token immediately fails with `401`, and after logout (`204`) the rotated refresh token also fails with `401`.
- **Security â€” Unauthenticated & Tampered Token Rejection:** **Given** a request to `GET /api/v1/me` with no `Authorization` header or with `"Bearer invalid.jwt.token"`, **when** processed, **then** FastAPI returns `401 Unauthorized` with no user data leaked.
- **Security â€” RBAC Scope Boundary Enforcement:** **Given** an authenticated Student holding scopes `["profile:read", "profile:write", "contributions:write", "requests:write"]`, **when** the Student calls `GET /api/v1/admin/stats` (`stats:read`) or `POST /api/v1/courses` (`courses:write`), **then** the backend returns `403 Forbidden` and makes zero database mutations.
- **Boundary â€” Account Lockout & Banned User Enforcement:** **Given** 5 consecutive failed logins against an active account (or an Admin banning the account via `POST /api/v1/admin/users/{id}/ban`), **when** login is attempted, **then** authentication is rejected and existing sessions can be revoked server-side.
- **Exceptional â€” Corrupted Hash Resilience:** **Given** a malformed or corrupted `password_hash` string in storage, **when** `verify_password()` evaluates it, **then** it catches Argon2 `InvalidHashError` / `VerificationError` gracefully and returns `False` without raising an unhandled `500` crash.

**Primary endpoints:** `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`  
**Primary evidence:** `test_login_refresh_and_logout_flow`, `test_token_rejection_401`, `test_rbac_student_cannot_access_admin`, `test_exception_student_cannot_create_course_returns_403`, `test_exception_verify_password_corrupted_hash_returns_false`.

---

#### FR-03 â€” Browse, search, filter, and inspect courses *(Owner: Member 1 â€” Tanjil Hasan Emon `THE`, ID: `2331024`)*

**Business Context & Rationale:**  
During IUB pre-advising and exam weeks, students need to locate a specific course (`CSE451`, `CSE309`, `MAT101`, `BBA101`) within seconds without creating an account first. A slow or cluttered directory drives students back to fragmented Facebook/WhatsApp groups. PassDown's Course Catalogue therefore combines instant server-side `?q=` search with client-side department/level faceting, sorting, keyboard shortcuts (`/`), and Grid/Table viewing.

* **User Story 3A â€” Public Course Directory & Multi-Faceted Discovery:**  
  As a **prospective or enrolled IUB student (Guest, Student, or Admin)**, I want to browse all offered courses without logging in and filter them by department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`), course level (`100`â€“`400`), sort order, and Grid/Table layout, so that I can rapidly scan my degree curriculum and discover relevant courses.
* **User Story 3B â€” Instant Code & Title Search (`?q=`):**  
  As a **student looking for a specific class**, I want to press `/` to focus the search bar and filter courses case-insensitively by course code (e.g., `CSE451`) or title keyword (e.g., `Software`), so that I can jump directly to my course without scrolling through unrelated departments.
* **User Story 3C â€” Deep-Linkable Course Detail Hub:**  
  As a **visitor clicking a course card**, I want to open a dedicated Course Detail page (`/courses/{id}`) backed by `GET /api/v1/courses/{id}`, so that I can immediately inspect its metadata alongside tabbed Core Materials, Approved Contributions, and Resource Requests â€” or receive a clear `404` state if a shared link points to a nonexistent course.

**Actors:** Guest, Student, Admin.  
**Authorization:** Public read-only access (no JWT required).

**User-Facing Confirmation:**
* **Success:**
  * **(a)** Opening `/` renders the **Swiss Academic Archive** Course Directory showing total catalog count, active department count, live `Online` API indicator, department/level sidebar filters, and responsive course cards (Code in `JetBrains Mono`, Title, Department, Semester Offered).
  * **(b)** Typing in the search box queries `GET /api/v1/courses?q=<term>` (case-insensitive substring match on `code` or `title`) and dynamically updates the visible list and `"Showing X/Y"` counter.
  * **(c)** Switching between Card Grid and Table views or toggling Light/Carbon Dark mode preserves the active search and filter state seamlessly.
  * **(d)** Clicking any course navigates to `/courses/{id}` (`GET /api/v1/courses/{id}`), presenting structured tabs for Core Materials, Approved Contributions, and Requests.
* **Failure (Display Message & HTTP Status):**
  * **(a)** `"No courses match your current search or filter â€” reset filters to view all courses."` â€” Clean empty state (`HTTP 200`, `items: []`).
  * **(b)** `"Course not found â€” the requested course does not exist."` â€” `HTTP 404 Not Found` for unknown `course_id` (e.g., `/api/v1/courses/999999`).
  * **(c)** `"Unable to reach the PassDown API â€” please retry."` â€” Actionable error card with **Retry** button and `Offline` navbar badge if the backend is unreachable.

**Technical BDD Confirmation / Acceptance Criteria:**
- **Normal â€” Public Catalogue & Paginated Response:** **Given** seeded IUB courses exist in the database, **when** an unauthenticated Guest calls `GET /api/v1/courses`, **then** the API returns `200 OK` with `{items, total, limit, offset}` where each course exposes `id`, `code`, `title`, `department`, `semester_offered`, `created_at`, and `updated_at`.
- **Normal â€” Case-Insensitive `?q=` Search:** **Given** a course with code `CSE451` and title `"Software Engineering"`, **when** a visitor requests `GET /api/v1/courses?q=cse451` or `?q=engineering`, **then** `CSE451` is included in `items` without requiring authentication.
- **Boundary â€” Empty Search Result & Pagination Bounds:** **Given** a search term matching zero courses (`GET /api/v1/courses?q=NONEXISTENT_COURSE_99999`), **when** executed, **then** the API returns `200 OK` with `items == []` and `total == 0`; pagination query bounds enforce `1 <= limit <= 100` and `offset >= 0` (`422` if violated).
- **Exceptional â€” Unknown Course ID:** **Given** a request to `GET /api/v1/courses/999999`, **when** the course does not exist, **then** the backend returns `404 Not Found` with a structured JSON detail message.

**Primary endpoints:** `GET /api/v1/courses?q=&limit=&offset=`, `GET /api/v1/courses/{course_id}`, `GET /api/health`  
**Primary evidence:** `test_normal_health_endpoint_returns_ok`, `test_normal_public_course_catalog_and_search`, `test_boundary_empty_search_returns_empty_list`, `test_exception_unknown_course_returns_404`.

---

#### FR-04 â€” Manage courses *(Owner: Member 2 â€” Tanjil Sarkar `TS`, ID: `2312026`)*

**User story:** As an **Admin**, I want to create, edit, and delete course records in the Admin Courses panel, so that the public IUB academic catalogue remains accurate, deduplicated, and auditable.

**Actors:** Admin (`courses:write` scope); Guest/Student as denied callers.  
**Authorization:** `Security(get_current_user, scopes=["courses:write"])`.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** an authenticated Admin submits a unique course code (2â€“20 chars, auto-uppercased), title (3â€“200 chars), department, and semester offered to `POST /api/v1/courses`, **when** processed, **then** the course is persisted (`201 Created`), logged in `audit_log`, and immediately appears in `GET /api/v1/courses`.
- **Normal:** **Given** an existing course, **when** an Admin updates it via `PUT /api/v1/courses/{id}` or deletes it via `DELETE /api/v1/courses/{id}`, **then** the updated values persist (`200 OK`) or the course is removed (`204 No Content`).
- **Invalid / Conflict:** **Given** a duplicate course code or invalid title length (`< 3` chars), **when** submitted, **then** the API returns `409 Conflict` or `422 Unprocessable Entity` without creating duplicates.
- **Security:** **Given** a Guest or Student calls `POST`, `PUT`, or `DELETE /api/v1/courses`, **when** processed, **then** the backend returns `401 Unauthorized` or `403 Forbidden` and leaves the catalogue unchanged.

**Primary endpoints:** `POST /api/v1/courses`, `PUT /api/v1/courses/{course_id}`, `DELETE /api/v1/courses/{course_id}`  
**Primary evidence:** `test_normal_admin_course_and_material_lifecycle`, `test_exception_student_cannot_create_course_returns_403`.

---

#### FR-05 â€” Browse and filter public materials *(Owner: Member 2 â€” Tanjil Sarkar `TS`, ID: `2312026`)*

**User story:** As a **Guest, Student, or Admin**, I want to browse a course's official Core Materials and community-approved Contributions and filter them by material type (`slides`, `notes`, `past_paper`, `book`, `other`), so that I can quickly find trustworthy study links without seeing unreviewed or rejected content.

**Actors:** Guest, Student, Admin.  
**Authorization:** Public read access; unapproved Contributions are strictly excluded at the repository/service layer.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** a valid course ID, **when** a visitor requests `GET /api/v1/courses/{id}/core-materials` and `GET /api/v1/courses/{id}/contributions`, **then** only Core Materials and `status == "approved"` Contributions are returned with `title`, `type`, `url`, `description`, and timestamps.
- **Security / Visibility:** **Given** a course has `pending` and `rejected` Contributions in PostgreSQL, **when** public endpoints are queried, **then** neither `pending` nor `rejected` records appear in the response.
- **Boundary:** **Given** a type filter `?type=slides` (or `notes`, `past_paper`, `book`, `other`), **when** applied, **then** only matching items are returned; when zero items match, the UI displays a clear empty state rather than an error.
- **Invalid:** **Given** an unsupported `?type=exe` query parameter or unknown `course_id`, **when** requested, **then** the API returns `422` or `404`.

**Primary endpoints:** `GET /api/v1/courses/{course_id}/core-materials`, `GET /api/v1/courses/{course_id}/contributions`  
**Primary evidence:** `test_normal_admin_course_and_material_lifecycle`, `test_normal_contribution_submission_and_request_flow`.

---

#### FR-06 â€” Manage Core Materials *(Owner: Member 2 â€” Tanjil Sarkar `TS`, ID: `2312026`)*

**User story:** As an **Admin**, I want to add, edit, and delete validated external Core Material links for any course, so that every course offers an authoritative baseline of lecture slides, notes, and past papers.

**Actors:** Admin (`materials:write` scope); Guest/Student as denied callers.  
**Authorization:** `Security(get_current_user, scopes=["materials:write"])`.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** an existing course and valid `title`, `type`, `https://` `url`, and `description`, **when** an Admin calls `POST /api/v1/courses/{id}/core-materials`, **then** the material is saved (`201 Created`) and appears publicly; `PUT` and `DELETE /api/v1/core-materials/{id}` update or remove it cleanly (`200`/`204`).
- **Security / Input Validation:** **Given** an Admin submits a malicious or non-HTTP(S) URL such as `"javascript:alert(1)"` or an empty URL, **when** validated by `validate_http_url()`, **then** the API rejects it with `422 Unprocessable Entity` and stores nothing.
- **Security / RBAC:** **Given** a Guest or Student attempts to create, edit, or delete a Core Material, **when** sent, **then** the API returns `401` or `403`.

**Primary endpoints:** `POST /api/v1/courses/{course_id}/core-materials`, `GET /PUT /DELETE /api/v1/core-materials/{material_id}`  
**Primary evidence:** `test_normal_admin_course_and_material_lifecycle`, `test_invalid_non_https_material_url_rejected`.

---

#### FR-07 â€” Submit a Contribution *(Owner: Member 3 â€” Md Jawad Abdullah `MJA`, ID: `2230325`)*

**User story:** As an **authenticated Student (or Admin acting as contributor)**, I want to submit an external study material link for a course, so that peers can benefit from my notes once verified by a moderator.

**Actors:** Student and Admin (`contributions:write` scope); Guests denied.  
**Authorization:** `Security(get_current_user, scopes=["contributions:write"])`.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** an authenticated user submits valid `title`, `type`, `http(s)://` `url`, and optional `description` to `POST /api/v1/courses/{id}/contributions`, **when** created, **then** the record is persisted (`201 Created`) with server-forced `status == "pending"`, `author_id == current_user.id`, and a `contribution_submitted` audit log entry.
- **Security:** **Given** a client attempts to inject `"status": "approved"` in the JSON body, **when** processed, **then** `ContributionCreate` (`extra="ignore"`) ignores it and forces `status == "pending"`; unauthenticated Guests receive `401`.
- **Invalid:** **Given** an invalid URL scheme, short title (`< 3` chars), or nonexistent `course_id`, **when** submitted, **then** the API returns `422` or `404`.

**Primary endpoint:** `POST /api/v1/courses/{course_id}/contributions`  
**Primary evidence:** `test_normal_contribution_submission_and_request_flow`.

---

#### FR-08 â€” Moderate Contributions *(Owner: Member 3 â€” Md Jawad Abdullah `MJA`, ID: `2230325`)*

**User story:** As an **Admin**, I want to inspect pending student Contributions across all courses and transition each to `approved` or `rejected`, so that only safe, relevant links appear publicly and every moderation decision is recorded in the audit log.

**Actors:** Admin (`contributions:moderate` scope); Students/Guests denied.  
**Authorization:** `Security(get_current_user, scopes=["contributions:moderate"])`.

**Confirmation / acceptance criteria:**
- **Normal â€” Queue & Approval:** **Given** pending contributions exist, **when** an Admin calls `GET /api/v1/contributions?status=pending` and then `PATCH /api/v1/contributions/{id}/status` with `{"status": "approved"}`, **then** the status updates to `"approved"` (`200 OK`), an audit entry (`contribution_approved`) is logged, and the item becomes visible in `GET /api/v1/courses/{course_id}/contributions`.
- **Normal â€” Rejection:** **Given** an Admin sends `{"status": "rejected"}`, **when** processed, **then** the status updates to `"rejected"`, `contribution_rejected` is logged, and the item remains hidden from public views.
- **Security:** **Given** a Student or Guest calls `GET /api/v1/contributions` or `PATCH /api/v1/contributions/{id}/status`, **when** processed, **then** the API returns `403 Forbidden` or `401 Unauthorized`.

**Primary endpoints:** `GET /api/v1/contributions`, `PATCH /api/v1/contributions/{contribution_id}/status`  
**Primary evidence:** `test_normal_contribution_submission_and_request_flow`.

---

#### FR-09 â€” Manage one's own pending Contribution *(Owner: Member 3 â€” Md Jawad Abdullah `MJA`, ID: `2230325`)*

**User story:** As a **Student who submitted a Contribution**, I want to edit its metadata or withdraw it while it is still `pending`, so that I can fix typos or broken URLs before Admin moderation without being able to tamper with already-moderated public records.

**Actors:** Contribution owner (Student); Admin (moderation deletion/bulk delete).  
**Authorization:** `contributions:write` scope + service-layer `author_id` ownership and `status == "pending"` enforcement.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** a Student owns a `pending` Contribution, **when** submitting valid changes to `PUT /api/v1/contributions/{id}`, **then** metadata updates while `status` remains `"pending"`; `DELETE /api/v1/contributions/{id}` removes it (`204 No Content`) and records `contribution_deleted`.
- **Security â€” Non-Owner & Status Boundary:** **Given** Student B tries to edit/delete Student A's contribution, or Student A tries to edit an already `approved`/`rejected` contribution, **when** called, **then** `ContributionService` rejects the action (`403`/`400`/`409`) and leaves the record intact.
- **Admin Policy:** **Given** an Admin deletes a contribution (single or via `POST /api/v1/admin/contributions/bulk-delete`), **when** executed, **then** the record is removed and logged.

**Primary endpoints:** `PUT /api/v1/contributions/{contribution_id}`, `DELETE /api/v1/contributions/{contribution_id}`  
**Primary evidence:** `test_normal_contribution_submission_and_request_flow`.

---

#### FR-10 â€” Submit a Material Request *(Owner: Member 4 â€” S M Mashraful Islam `SMMI`, ID: `2230836`)*

**User story:** As an **authenticated Student (or Admin)**, I want to post a structured request (with a clear title and optional description) for a missing course material â€” or request a brand-new course â€” so that peers and curators know exactly which resources are needed.

**Actors:** Student and Admin (`requests:write` scope); Guests denied.  
**Authorization:** `Security(get_current_user, scopes=["requests:write"])`.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** an authenticated user submits `title` (5â€“200 chars) and optional `description` to `POST /api/v1/courses/{id}/requests` (or `POST /api/v1/requests` with `course_id=null` for a new-course request), **when** created, **then** the request is saved (`201 Created`) with server-forced `status == "open"` and `author_id == current_user.id`.
- **Invalid:** **Given** a blank or `< 5`-character `title`, or unknown `course_id`, **when** submitted, **then** the API returns `422 Unprocessable Entity` or `404 Not Found`.
- **Security:** **Given** an unauthenticated Guest attempts to post a request, **when** sent, **then** the API returns `401 Unauthorized`.

**Primary endpoints:** `POST /api/v1/courses/{course_id}/requests`, `POST /api/v1/requests`  
**Primary evidence:** `test_normal_contribution_submission_and_request_flow`.

---

#### FR-11 â€” Browse Material Requests *(Owner: Member 4 â€” S M Mashraful Islam `SMMI`, ID: `2230836`)*

**User story:** As a **Guest, Student, or Admin**, I want to browse course-specific and global Material Requests and filter by status (`open`, `fulfilled`) or new-course requests, so that I can spot unmet academic needs and contribute matching links.

**Actors:** Guest, Student, Admin.  
**Authorization:** Public read-only access.

**Confirmation / acceptance criteria:**
- **Normal:** **Given** a valid course or global request query (`GET /api/v1/courses/{id}/requests` or `GET /api/v1/requests?status=open&new_course_only=false`), **when** requested, **then** the API returns paginated `MaterialRequestRead` items with `id`, `title`, `description`, `status`, `author_name`, `course_code`, and timestamps.
- **Read-Only UI for Guests:** **Given** an unauthenticated Guest views requests, **when** rendered, **then** status badges (`Open`/`Fulfilled`) are clearly shown with zero write/fulfill buttons exposed.
- **Exceptional:** **Given** an unknown `course_id`, **when** requested, **then** the API returns `404 Not Found`.

**Primary endpoints:** `GET /api/v1/courses/{course_id}/requests`, `GET /api/v1/requests`, `GET /api/v1/requests/{request_id}`  
**Primary evidence:** `test_normal_contribution_submission_and_request_flow`.

---

#### FR-12 â€” Fulfill Requests, Collaborate in Study Groups & Admin Oversight *(Owner: Member 4 â€” S M Mashraful Islam `SMMI`, ID: `2230836`)*

**User story:** As a **Request author, Study Group member, or Admin**, I want to fulfill/delete open Requests, collaborate in course-linked Study Groups with fine-grained per-member permissions (`can_create`, `can_edit`, `can_assign`), and monitor platform activity/security via the Admin Hub, so that resource needs are closed cleanly and group collaboration respects strict ownership boundaries.

**Actors:** Request owner, Study Group owner/members, and Admin.  
**Authorization:** Owner-or-Admin check on Requests; per-member permission flags (`can_create`, `can_edit`, `can_assign`) on Study Groups; Admin scopes (`stats:read`, `users:manage`) on Admin Hub.

**Confirmation / acceptance criteria:**
- **Normal â€” Request Fulfillment & Deletion:** **Given** an open Request, **when** the author or an Admin calls `PATCH /api/v1/requests/{id}/fulfill` (or `DELETE /api/v1/requests/{id}`), **then** status transitions to `"fulfilled"` (`200 OK`) or the record is deleted (`204 No Content`). Another Student receives `403 Forbidden`.
- **Boundary â€” Study Group Fine-Grained RBAC:** **Given** a Study Group member with `can_assign=True`, `can_create=False`, `can_edit=False` (e.g., `student3@passdown.edu`), **when** that member attempts to rename the group (`PATCH /api/v1/groups/{id}`) or add a resource (`POST /api/v1/groups/{id}/resources`), **then** the backend returns `403 Forbidden` while still allowing authorized assignment operations.
- **Security â€” Admin Safety Guardrails:** **Given** an authenticated Admin in the Admin Hub, **when** the Admin attempts to demote their own role (`PATCH /api/v1/admin/users/{me.id}/role`) or ban another Admin (`POST /api/v1/admin/users/{other_admin_id}/ban`), **then** the backend returns `403 Forbidden` and preserves administrative continuity.

**Primary endpoints:** `PATCH /api/v1/requests/{id}/fulfill`, `DELETE /api/v1/requests/{id}`, `/api/v1/groups/*`, `/api/v1/admin/*`  
**Primary evidence:** `test_normal_contribution_submission_and_request_flow`, `test_rbac_group_fine_grained_permissions`, `test_rbac_admin_safety_rules`.

---

### 3.2 Non-functional requirements

| ID | Category | Requirement and confirmation method |
|---|---|---|
| NFR-01 | Security | Passwords shall be hashed with **Argon2id** (`argon2-cffi`) plus server-side pepper and never stored, returned, or logged in plaintext. Confirmed via `test_normal_password_hashing_and_verification` and `UserRead` schema inspection. |
| NFR-02 | Security | Access JWTs (15-min HS256) shall be signed with environment `JWT_SECRET` and paired with 7-day rotating refresh tokens stored as keyed `HMAC-SHA256` digests (`user_session`). Confirmed via `test_login_refresh_and_logout_flow` and GitHub CodeQL. |
| NFR-03 | Authorization | Protected endpoints shall enforce authentication, OAuth2 security scopes, ownership rules, and Study Group member permissions server-side. Confirmed via `test_security_rbac.py`. |
| NFR-04 | Configuration & Headers | Middleware shall attach `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `CSP`; secrets shall never be committed to Git. Confirmed via Bandit (`-ll`) and CodeQL CI scans. |
| NFR-05 | Performance | SQLAlchemy `QueuePool` (`pool_pre_ping=True`, `pool_recycle=300`) and paginated queries (`limit <= 100`) keep warm public browse/search p95 response times under **2 seconds**. Serverless cold starts are documented separately. |
| NFR-06 | Usability | Core flows shall provide clear navigation, accessible form labels, loading/empty/error states, and actionable feedback evaluated against Jakob Nielsen's 10 Heuristics (Lighthouse, WAVE, UX Check). |
| NFR-07 | Responsiveness | The Swiss Academic Archive UI (Light & Carbon Dark themes) shall remain usable across desktop (`1440px`) and mobile (`375px`) viewports without horizontal overflow. |
| NFR-08 | Reliability | API failures shall return consistent JSON error payloads and exact HTTP status codes (`401`, `403`, `404`, `409`, `422`); invalid writes shall never create partial or orphaned rows. |
| NFR-09 | Maintainability | Backend code shall enforce strict ECB layering (`api/v1` -> `services` -> `repositories` -> `models`) and `100.0%` Google-style docstring coverage (`349/349` verified by `test_docstring_coverage.py`). |
| NFR-10 | Data integrity | Unique constraints on emails and course codes, Pydantic v2 URL/enum/length validators, foreign-key relations, and Alembic migrations protect schema integrity. |
| NFR-11 | Portability | The application shall run locally (Uvicorn + Vite + SQLite) and in production via unified **Vercel Services** + **Supabase PostgreSQL** using only environment variables. |
| NFR-12 | Quality and evidence | Every push shall pass all 5 automated GitHub checks (Backend Ruff/Bandit/Pytest/Sphinx, Frontend `tsc`/Vite, CodeQL Python, CodeQL JS/TS, Vercel Deployment) and be traceable to Trello and GitHub Wiki documentation. |

### 3.3 External interface requirements

#### 3.3.1 User interface

| Area | Required screens and behavior |
|---|---|
| Public | Course Catalog (`/`, with `?q=` search, department/level filters, sort, Grid/Table toggle), Course Detail (`/courses/:id`), About (`/about`), live `Online`/`Offline` API badge, Light/Dark theme toggle. |
| Authentication | Sign In (`/login`), Register (`/register`), automatic token refresh and `401` session expiration handling. |
| Student | Personal Dashboard (`/dashboard`: profile, password change, active sessions, own contributions & requests), Submit Contribution/Request forms, Collaborative Study Groups (`/groups`). |
| Admin | Admin Hub (`/admin`: Moderation Queue, Courses CRUD, Core Materials CRUD, Users Search/Ban/Role/Export, Study Groups oversight, Activity Audit Logs with CSV export/purge, Security Overview). |
| Shared UI | Swiss Academic Archive design system (`Plus Jakarta Sans` + `JetBrains Mono`), loading skeletons, empty states, error banners with retry, and safe external link attributes. |

#### 3.3.2 REST API

Base path: `/api/v1` (plus `/api/health` and `/api/docs`). All request/response bodies use JSON except OAuth2 form-encoded login (`POST /api/v1/auth/login`).

| Method | Endpoint | Access / Scope | Purpose |
|---|---|---|---|
| `GET` | `/api/health` | Public | Liveness health check (`{"status": "ok"}`). |
| `POST` | `/api/v1/auth/register` | Public | Register a new Student account (`201`). |
| `POST` | `/api/v1/auth/login` | Public | Verify Argon2id password and issue JWT + refresh token. |
| `POST` | `/api/v1/auth/refresh` | Public (Refresh Token) | Rotate refresh token and issue fresh JWT. |
| `POST` | `/api/v1/auth/logout` | Public (Refresh Token) | Revoke server-side session (`204`). |
| `GET / PATCH` | `/api/v1/me` | `profile:read` / `profile:write` | View or update own safe profile. |
| `POST` | `/api/v1/me/password` | `profile:write` | Change own password (`204`). |
| `GET / DELETE` | `/api/v1/me/sessions` | `profile:read` / `profile:write` | List or revoke own active sessions. |
| `GET` | `/api/v1/me/summary`, `/contributions`, `/requests` | `profile:read` | Fetch personal dashboard metrics and submissions. |
| `GET` | `/api/v1/courses`, `/courses/{id}` | Public | List/search (`?q=`) courses or view course detail. |
| `POST / PUT / DELETE` | `/api/v1/courses` | `courses:write` (Admin) | Create, update, or delete courses. |
| `GET` | `/api/v1/courses/{id}/core-materials` | Public | List/filter Core Materials by `?type=`. |
| `POST / PUT / DELETE` | `/api/v1/courses/{id}/core-materials`, `/core-materials/{id}` | `materials:write` (Admin) | Manage curated Core Material links. |
| `GET` | `/api/v1/courses/{id}/contributions` | Public | List approved Contributions only. |
| `POST` | `/api/v1/courses/{id}/contributions` | `contributions:write` | Submit a new `pending` Contribution. |
| `GET` | `/api/v1/contributions` | `contributions:moderate` (Admin) | List contributions across courses (filter by `?status=`). |
| `PATCH` | `/api/v1/contributions/{id}/status` | `contributions:moderate` (Admin) | Approve or reject a Contribution. |
| `PUT / DELETE` | `/api/v1/contributions/{id}` | `contributions:write` (Owner/Admin) | Edit own pending Contribution or delete per policy. |
| `GET / POST` | `/api/v1/requests`, `/courses/{id}/requests` | Public (GET) / `requests:write` (POST) | Browse or submit course/new-course Requests. |
| `PUT / PATCH / DELETE` | `/api/v1/requests/{id}`, `/requests/{id}/fulfill` | `requests:write` (Owner/Admin) | Update, fulfill, or delete a Request. |
| `GET / POST / PATCH / DELETE` | `/api/v1/groups/*` | Authenticated + Group RBAC | Create Study Groups, manage members/permissions & resources. |
| `GET / POST / PATCH / DELETE` | `/api/v1/admin/*` | `stats:read` / `users:manage` (Admin) | Platform stats, user search/ban/role/unlock, CSV exports, audit logs & security telemetry. |

#### 3.3.3 Data interface

| Entity (Table) | Key fields and integrity rules |
|---|---|
| `AppUser` (`app_user`) | `id`, `name`, unique `email`, `password_hash` (Argon2id), `role`, `is_active`, `ban_reason`, `failed_attempts`, `locked_until`, `created_at`. |
| `UserSession` (`user_session`) | `id`, `user_id` FK, `token_hash` (`HMAC-SHA256`), `expires_at`, `revoked_at`, `user_agent`, `ip_address`, `created_at`. |
| `Course` (`course`) | `id`, unique `code`, `title`, `department`, `semester_offered`, `created_at`, `updated_at`. |
| `CoreMaterial` (`core_material`) | `id`, `course_id` FK, `title`, `type`, validated `url`, `description`, `created_at`, `updated_at`. |
| `Contribution` (`contribution`) | `id`, `course_id` FK, `author_id` FK, `author_name`, `title`, `type`, validated `url`, `description`, `status`, `created_at`, `updated_at`. |
| `MaterialRequest` (`request`) | `id`, nullable `course_id` FK, `author_id` FK, `author_name`, `title` (5â€“200 chars), `description`, `status`, `created_at`, `updated_at`. |
| `StudyGroup` / `StudyGroupMember` / `StudyGroupResource` | Group metadata (`name`, `course_code`, `owner_id`), per-member RBAC booleans (`can_create`, `can_edit`, `can_assign`), and shared resources (`title`, `url`, `resource_type`, `status`, `assigned_to_id`). |
| `AuditLog` (`audit_log`) | `id`, `action`, `user_id`, `user_email`, `details`, `ip_address`, `created_at`. |

#### 3.3.4 External services and hosting

- **Supabase PostgreSQL:** Managed production database accessed via the IPv4-compatible **Session Pooler** URI (`DATABASE_URL`).
- **Vercel Services:** Unified deployment (`vercel.json`) serving FastAPI (`/api/*`) and Vite SPA (`/*`) under one HTTPS origin.
- **External Resource Providers:** Link destinations only (Google Drive, GitHub, OpenStax, MDN, official docs); PassDown does not store remote files.

### 3.4 Business rules and status transitions

#### Roles and OAuth2 scopes (`backend/core/security.py`)

| Role | Granted OAuth2 Security Scopes |
|---|---|
| `admin` | `profile:read`, `profile:write`, `contributions:write`, `requests:write`, `courses:write`, `materials:write`, `contributions:moderate`, `stats:read`, `users:manage` |
| `student` | `profile:read`, `profile:write`, `contributions:write`, `requests:write` |
| `Guest` | None (unauthenticated public read access only). |

#### Visibility and status rules

| Record | Initial status | Public visibility | Allowed transitions |
|---|---|---|---|
| Core Material | N/A | Always public while active | Admin create, update, delete. |
| Contribution | `pending` | Hidden from public | Admin -> `approved` or `rejected`; Student owner edits/deletes only while `pending`. |
| Contribution | `approved` | Publicly visible | Locked from Student edits; Admin may delete. |
| Contribution | `rejected` | Permanently hidden | Locked from Student edits; Admin may delete. |
| Material Request | `open` | Publicly visible | Owner or Admin -> `fulfilled`; Owner or Admin may update/delete. |
| Material Request | `fulfilled` | Publicly visible (`Fulfilled` badge) | Never silently reopens; Owner or Admin may delete. |

#### Input validation

- Emails must pass strict validation and be unique case-insensitively.
- Passwords must meet minimum length rules, are hashed via Argon2id + pepper, and are never returned in responses.
- Course codes are trimmed, uppercased, 2â€“20 chars, and unique.
- Material types are restricted to `slides`, `notes`, `past_paper`, `book`, or `other`.
- External URLs must be 1â€“2048 chars and pass `urlparse` with scheme `http` or `https` and a non-empty `netloc` (blocking `javascript:`, `data:`, and malformed strings).
- Titles (`3â€“200` chars on materials/contributions; `5â€“200` chars on requests) and descriptions (`<= 1000` chars) are trimmed and length-validated by Pydantic v2.

### 3.5 Traceability and verification matrix

| Requirement | Owner | Main implementation area | Automated verification tests |
|---|---|---|---|
| **FR-01** | `THE` | `api/v1/auth.py`, `api/v1/me.py`, `services/auth.py`, `core/security.py`, `RegisterPage.tsx`, `DashboardPage.tsx` | `test_normal_password_hashing_and_verification`, `test_normal_register_and_view_me_profile_without_password_hash`, `test_invalid_registration_payloads_rejected`, `test_exception_duplicate_email_registration_returns_409` |
| **FR-02** | `THE` | `api/v1/auth.py`, `dependencies/auth.py`, `services/session.py`, `AuthContext.tsx` | `test_login_refresh_and_logout_flow`, `test_token_rejection_401`, `test_rbac_student_cannot_access_admin`, `test_exception_verify_password_corrupted_hash_returns_false` |
| **FR-03** | `THE` | `api/v1/courses.py`, `services/course.py`, `repositories/course.py`, `CourseListPage.tsx`, `CourseDetailPage.tsx` | `test_normal_health_endpoint_returns_ok`, `test_normal_public_course_catalog_and_search`, `test_boundary_empty_search_returns_empty_list`, `test_exception_unknown_course_returns_404` |
| **FR-04** | `TS` | `api/v1/courses.py`, `services/course.py`, `AdminCoursesPage.tsx` | `test_normal_admin_course_and_material_lifecycle`, `test_exception_student_cannot_create_course_returns_403` |
| **FR-05** | `TS` | `api/v1/core_materials.py`, `api/v1/contributions.py`, `CourseDetailPage.tsx` | `test_normal_admin_course_and_material_lifecycle`, `test_normal_contribution_submission_and_request_flow` |
| **FR-06** | `TS` | `api/v1/core_materials.py`, `services/core_material.py`, `AdminMaterialsPage.tsx` | `test_normal_admin_course_and_material_lifecycle`, `test_invalid_non_https_material_url_rejected` |
| **FR-07** | `MJA` | `api/v1/contributions.py`, `services/contribution.py`, `CourseDetailPage.tsx` | `test_normal_contribution_submission_and_request_flow` |
| **FR-08** | `MJA` | `api/v1/contributions.py`, `services/contribution.py`, `AdminHubPage.tsx` | `test_normal_contribution_submission_and_request_flow` |
| **FR-09** | `MJA` | `api/v1/contributions.py`, `services/contribution.py`, `DashboardPage.tsx` | `test_normal_contribution_submission_and_request_flow` |
| **FR-10** | `SMMI` | `api/v1/requests.py`, `services/request.py`, `CourseDetailPage.tsx` | `test_normal_contribution_submission_and_request_flow` |
| **FR-11** | `SMMI` | `api/v1/requests.py`, `services/request.py`, `CourseDetailPage.tsx` | `test_normal_contribution_submission_and_request_flow` |
| **FR-12** | `SMMI` | `api/v1/requests.py`, `api/v1/groups.py`, `api/v1/admin_ops.py`, `GroupsPage.tsx`, `AdminHubPage.tsx` | `test_normal_contribution_submission_and_request_flow`, `test_rbac_group_fine_grained_permissions`, `test_rbac_admin_safety_rules` |

---

## 4. Verification and release acceptance

### 4.1 Test strategy

The team enforces multi-layered automated and manual verification:

1. **Unit & Security Helper Tests:** Argon2id hashing/verification, corrupted-hash handling, URL validation, and 100% AST docstring coverage (`349/349` in `test_docstring_coverage.py`).
2. **API Integration & RBAC Tests (`Pytest` + FastAPI `TestClient`):** 21 automated tests across `test_full_platform_api.py`, `test_security_rbac.py`, and `test_docstring_coverage.py` verifying normal lifecycles, boundary conditions, invalid `422` inputs, and `401`/`403`/`404`/`409` exception paths.
3. **Automated Static Code Review:** Ruff (`E9, F`), Bandit (`-ll`), TypeScript strict compiler (`tsc --noEmit`), and GitHub CodeQL (Python + JavaScript/TypeScript) on every push.
4. **Usability & Accessibility Audits:** Google Lighthouse, WAVE, Chrome DevTools responsive checks (`375px` & `1440px`), and UX Check against Nielsen's 10 Heuristics.
5. **Production Smoke Verification:** Live Vercel Services URL, `/api/health`, `/api/docs`, Supabase PostgreSQL persistence, and seeded IUB catalog verification.

### 4.2 Minimum role/permission test matrix

| Operation | Guest | Student | Admin |
|---|---:|---:|---:|
| Browse/search courses (`?q=`) & public materials | Allow | Allow | Allow |
| Register (`role=student` forced) / Login / Refresh / Logout | Allow | Allow | Allow (no public Admin signup) |
| View/update own profile & revoke own sessions (`/me`) | Deny (`401`) | Allow | Allow |
| Create/edit/delete Courses & Core Materials | Deny (`401`) | Deny (`403`) | Allow |
| Submit pending Contribution | Deny (`401`) | Allow | Allow |
| View moderation queue & approve/reject Contributions | Deny (`401`) | Deny (`403`) | Allow |
| Edit/withdraw own `pending` Contribution | Deny (`401`) | Allow owner only | Allow per policy |
| Submit / Browse Material Requests | Browse only | Allow | Allow |
| Fulfill / delete open Request | Deny (`401`) | Allow owner only (`403` others) | Allow |
| Study Group creation & resource mutation | Deny (`401`) | Enforced by owner + `can_create`/`can_edit`/`can_assign` | Allow |
| Admin Hub (Stats, User Ban/Role, Audit Logs) | Deny (`401`) | Deny (`403`) | Allow (self-demotion & admin-ban blocked `403`) |

### 4.3 Definition of Done

A requirement moves to Trello `Done` only when:

- its user stories and BDD confirmation criteria pass;
- backend authentication, RBAC scopes, and ownership checks are verified by automated negative tests (`401`/`403`);
- frontend screens handle loading, empty, success, and actionable error states across desktop and mobile viewports;
- all 5 GitHub CI/CD checks (Backend CI, Frontend CI, CodeQL Python, CodeQL JS/TS, Vercel Deployment) are green;
- `100.0%` backend docstring coverage and Sphinx/TypeDoc builds succeed cleanly;
- zero secrets or credentials are committed to source control; and
- evidence is attached to the corresponding Trello card and GitHub Wiki section.

### 4.4 Demonstration sequence

The final live CSE 451 demonstration uses pre-seeded accounts (`admin@passdown.edu` / `Admin1234`, `student@passdown.edu` / `Student1234`) in the following sequence:

1. Open the live Vercel URL as a **Guest**, verify the `Online` API badge, search for `CSE451` via `?q=`, filter by department/level, and toggle Grid/Table and Dark Mode.
2. Open `CSE451 â€” Software Engineering` to show curated **Core Materials**, **Approved Contributions**, type filters, and **Requests**.
3. Register a new **Student** account (`FR-01`), inspect `/dashboard` (`/api/v1/me` & active sessions), and verify `password_hash` is never exposed.
4. Submit a new **Contribution** (`FR-07`) and confirm it stays `pending` and hidden from Guests, then post a **Material Request** (`FR-10`).
5. Open **Study Groups** (`/groups`, `FR-12`) to demonstrate per-member permissions (`can_create`, `can_edit`, `can_assign`).
6. Sign in as **Admin**, approve the pending Contribution (`FR-08`) so it appears publicly, fulfill the Request (`FR-12`), and inspect **Activity Audit Logs** and **Security Overview** in the Admin Hub.
7. Demonstrate `401`/`403` RBAC protection, refresh token rotation, and `/api/docs` OpenAPI Swagger UI alongside green GitHub Actions CI & CodeQL checks.

---
