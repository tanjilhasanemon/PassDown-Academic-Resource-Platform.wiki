# PassDown
## Software Design Specification (SDS)

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Submission |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Baseline Reference | PassDown Software Requirements Specification (SRS v2.0) |
| Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |
| Submission date | November 2026 |

### Team information

| Role | Full name | Initials | Student ID | Assigned Functional Scope |
|---|---|---|---|---|
| Team Leader (Member 1) | Tanjil Hasan Emon | `THE` | `2331024` | `FR-01`, `FR-02`, `FR-03` (Auth, Session RBAC, Security & Course Discovery) |
| Member 2 | Tanjil Sarkar | `TS` | `2312026` | `FR-04`, `FR-05`, `FR-06` (Course Catalogue Admin & Core Materials) |
| Member 3 | Md Jawad Abdullah | `MJA` | `2230325` | `FR-07`, `FR-08`, `FR-09` (Community Contributions & Moderation) |
| Member 4 | S M Mashraful Islam | `SMMI` | `2230836` | `FR-10`, `FR-11`, `FR-12` (Material Requests, Study Groups & Admin Hub) |

---

## 1. Introduction & Design Overview

### 1.1 Purpose
This Software Design Specification (SDS) translates the approved requirements baseline in **PassDown SRS v2.0** into concrete architectural, behavioral, data-flow, relational, security, and user-interface blueprints aligned 100% with the live production codebase:

1. **Architectural Pattern Design (Â§2):** Entityâ€“Controlâ€“Boundary (ECB) 4-tier architecture deployed as a unified **Vercel Services** project (`backend` FastAPI + `frontend` Vite) backed by **Supabase PostgreSQL**.
2. **UML Use Case Model & Complete Narratives (Â§3):** Full actor-to-use-case diagram plus structured narratives for all 14 core use cases (`UC-01` through `UC-14`) mapped directly to `FR-01`â€“`FR-12`.
3. **Hierarchical Data Flow Diagrams (Â§4):** DFD Level 0 (Context Diagram), DFD Level 1 (5 Subsystems & 5 Data Store Groups), and DFD Level 2 (Authentication/Session Rotation, Contribution Moderation, and Request/Group Workflows).
4. **UML Behavioral State Transition Diagrams (Â§5):** Formal state machines with guard conditions for `Contribution`, `MaterialRequest`, and `UserSession / Account Lockout`.
5. **Relational Database Schema & ER Diagram (Â§6):** Exact 10-table SQLAlchemy 2.0 ORM schema (`app_user`, `user_session`, `course`, `core_material`, `contribution`, `request`, `study_group`, `study_group_member`, `study_group_resource`, `audit_log`).
6. **UI Screen Architecture & Jakob Nielsen's 10 Usability Heuristics (Â§7):** Swiss Academic Archive route map, light/dark token architecture, and heuristic compliance matrix.

### 1.2 Design Goals & Principles
- **Defense-in-Depth Security:** UI route guards improve usability, while every authentication, OAuth2 scope, ownership, and Study Group permission check is strictly enforced in the backend Control layer.
- **Zero-Exposure Persistence:** Passwords use **Argon2id** + server-side pepper; refresh tokens are stored strictly as keyed **HMAC-SHA256** digests in `user_session` and rotated on every use.
- **Single-Origin Production Deployment:** Root `vercel.json` routes `/api/(.*)` to FastAPI (`backend/main.py`) and `/(.*)` to the React 19 + Vite 8 SPA (`frontend/dist`), eliminating cross-origin cookie/CORS complexity.
- **High Testability & Maintainability:** Clean ECB layering enables isolated Pytest verification (`21` automated tests, `349/349` = `100.0%` backend docstring coverage, automated Ruff, Bandit, `tsc`, CodeQL, and Sphinx checks).

---

## 2. Architectural Design â€” Entityâ€“Controlâ€“Boundary (ECB) Pattern

### 2.1 System Architecture Diagram

```mermaid
flowchart TB
    subgraph Boundary["BOUNDARY LAYER (Presentation SPA & HTTP REST Transport)"]
        UI["React 19 + TypeScript 7 + Vite 8 SPA<br/>(Swiss Academic Archive UI, Light/Carbon Dark Themes, AuthContext, Axios Interceptor)"]
        Routers["FastAPI Routers (backend/api/v1/*.py) + Pydantic v2 Schemas (backend/schemas/*.py)<br/>(HTTP Status Codes 200/201/204/401/403/404/409/422, URL & Length Validation, Security Headers)"]
        UI -->|"HTTPS JSON + Bearer JWT / Refresh Token"| Routers
    end

    subgraph Control["CONTROL LAYER (Business Logic, Security, RBAC & Audit)"]
        AuthCtrl["Auth & Session Services (services/auth.py, services/session.py, core/security.py)<br/>(Argon2id + Pepper, 15-min HS256 JWT, 7-day HMAC-SHA256 Refresh Rotation, 5-Attempt Lockout)"]
        CourseCtrl["Course & Material Services (services/course.py, services/core_material.py)<br/>(Catalogue Search ?q=, Department/Level Support, Curated Core Material CRUD)"]
        ModCtrl["Contribution, Request & Group Control (services/contribution.py, services/request.py, api/v1/groups.py)<br/>(Pending Moderation Machine, Service-Layer Ownership, Fine-Grained Group RBAC)"]
        AdminCtrl["Admin Ops, Stats & Audit (services/user.py, services/stats.py, api/v1/admin_ops.py, core/audit.py)<br/>(Ban/Role Safety Guards, CSV Exports, Security Telemetry, Audit Trail)"]
    end

    subgraph Entity["ENTITY LAYER (Repositories, SQLAlchemy 2.0 ORM & PostgreSQL)"]
        Repos["Repositories (backend/repositories/*.py)<br/>(Parameterized Queries, Pagination, Filtering)"]
        Models["SQLAlchemy 2.0 Models (backend/models/*.py) & Supabase PostgreSQL (Session Pooler)<br/>(app_user, user_session, course, core_material, contribution, request, study_group*, audit_log)"]
        Repos --> Models
    end

    Routers --> AuthCtrl
    Routers --> CourseCtrl
    Routers --> ModCtrl
    Routers --> AdminCtrl
    AuthCtrl --> Repos
    CourseCtrl --> Repos
    ModCtrl --> Repos
    AdminCtrl --> Repos
```

### 2.2 Component-to-Codebase Mapping

| ECB Layer | Directory | Concrete Modules | Primary Responsibility |
|---|---|---|---|
| **Boundary (UI)** | `frontend/src/` | `pages/CourseListPage.tsx`, `CourseDetailPage.tsx`, `LoginPage.tsx`, `RegisterPage.tsx`, `DashboardPage.tsx`, `GroupsPage.tsx`, `AdminHubPage.tsx`, `api/client.ts` | Renders responsive views, manages client auth state, handles 401 token refresh, and displays loading/empty/error states. |
| **Boundary (HTTP)** | `backend/api/v1/`, `backend/schemas/` | `auth.py`, `me.py`, `courses.py`, `core_materials.py`, `contributions.py`, `requests.py`, `groups.py`, `admin.py`, `admin_ops.py`, `schemas/*.py` | Parses HTTP requests, validates URL/string/enum payloads via Pydantic v2, declares OAuth2 scopes, and serializes safe responses. |
| **Control (Logic)** | `backend/services/`, `backend/core/`, `backend/dependencies/` | `services/auth.py`, `services/session.py`, `services/course.py`, `services/contribution.py`, `services/request.py`, `core/security.py`, `core/audit.py`, `dependencies/auth.py` | Enforces Argon2id verification, JWT/refresh rotation, lockout rules, moderation state transitions, ownership checks, and audit logging. |
| **Entity (Data)** | `backend/models/`, `backend/repositories/`, `backend/alembic/` | `models/app_user.py`, `user_session.py`, `course.py`, `core_material.py`, `contribution.py`, `request.py`, `study_group.py`, `audit_log.py`, `repositories/*.py` | Maps relational tables, enforces unique/FK constraints, executes parameterized SQL queries on Supabase PostgreSQL or SQLite. |

---

## 3. UML Use Case Model & Detailed Narratives

### 3.1 UML Use Case Diagram

```mermaid
flowchart LR
    Guest(["Guest<br/>(Unauthenticated)"])
    Student(["Student<br/>(Authenticated)"])
    Admin(["Admin<br/>(Platform Curator)"])

    subgraph PassDown["PassDown â€” Academic Resource-Sharing Platform"]
        UC01(["UC-01: Register Student Account (FR-01)"])
        UC02(["UC-02: Manage Own Profile, Password & Sessions (FR-01)"])
        UC03(["UC-03: Login, Rotate Refresh Token & Logout (FR-02)"])
        UC04(["UC-04: Browse, Search (?q=) & Filter Courses (FR-03)"])
        UC05(["UC-05: Manage Courses CRUD (FR-04)"])
        UC06(["UC-06: Browse & Filter Public Materials (FR-05)"])
        UC07(["UC-07: Manage Core Materials CRUD (FR-06)"])
        UC08(["UC-08: Submit Pending Contribution (FR-07)"])
        UC09(["UC-09: Moderate Pending Contributions (FR-08)"])
        UC10(["UC-10: Edit / Withdraw Own Pending Contribution (FR-09)"])
        UC11(["UC-11: Post Material Request (FR-10)"])
        UC12(["UC-12: Browse Material Requests (FR-11)"])
        UC13(["UC-13: Fulfill / Delete Material Request (FR-12)"])
        UC14(["UC-14: Collaborate in Study Groups & Admin Audit Hub (FR-12)"])
    end

    Guest --> UC01
    Guest --> UC04
    Guest --> UC06
    Guest --> UC12

    Student --> UC02
    Student --> UC03
    Student --> UC04
    Student --> UC06
    Student --> UC08
    Student --> UC10
    Student --> UC11
    Student --> UC12
    Student --> UC13
    Student --> UC14

    Admin --> UC02
    Admin --> UC03
    Admin --> UC04
    Admin --> UC05
    Admin --> UC06
    Admin --> UC07
    Admin --> UC08
    Admin --> UC09
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
```

### 3.2 Complete Use Case Narratives (`UC-01` through `UC-14`)

#### UC-01: Register Student Account *(Linked to FR-01 â€” Owner: `THE`)*
- **Primary Actor:** Guest (Prospective Student).
- **Preconditions:** Visitor has an email address not yet registered in `app_user`.
- **Main Success Scenario:**
  1. Visitor navigates to `/register` and enters Full Name, Email Address, and Password.
  2. Frontend submits `POST /api/v1/auth/register`.
  3. Backend validates fields via Pydantic (`UserRegister`), normalizes email to lowercase, hashes password with Argon2id + pepper, forces `role="student"`, persists `AppUser`, and records an audit event.
  4. Backend returns `201 Created` with `UserRead` (strictly excluding `password_hash`).
- **Alternate / Exception Flows:**
  - *Duplicate email:* Returns `409 Conflict` (`"An account with this email already exists"`).
  - *Invalid email or short password:* Returns `422 Unprocessable Entity`.
  - *Injected `"role": "admin"` field:* Silently ignored by Pydantic (`extra="ignore"`); account is strictly created as `student`.
- **Postconditions:** New active `student` account exists in PostgreSQL and can immediately sign in.

#### UC-02: Manage Own Profile, Password & Active Sessions *(Linked to FR-01 â€” Owner: `THE`)*
- **Primary Actor:** Authenticated Student or Admin.
- **Preconditions:** User holds a valid Bearer JWT with `profile:read` / `profile:write`.
- **Main Success Scenario:**
  1. User opens `/dashboard`, triggering `GET /api/v1/me`, `GET /api/v1/me/summary`, and `GET /api/v1/me/sessions`.
  2. User updates display name (`PATCH /api/v1/me`), rotates password (`POST /api/v1/me/password`), or revokes a specific device session (`DELETE /api/v1/me/sessions/{session_id}`).
  3. Backend verifies ownership of the session or current password hash, updates PostgreSQL, and returns `200 OK` / `204 No Content`.
- **Alternate / Exception Flows:**
  - *Expired/missing JWT:* Returns `401 Unauthorized`.
  - *Wrong current password on password change:* Returns `400`/`401` without altering stored hash.
  - *Attempting to revoke another user's session:* Blocked with `403`/`404`.
- **Postconditions:** Profile/password updated or target `user_session.revoked_at` timestamped.

#### UC-03: Login, Rotate Refresh Token & Logout *(Linked to FR-02 â€” Owner: `THE`)*
- **Primary Actor:** Registered Student or Admin.
- **Preconditions:** Account exists, `is_active == True`, and `locked_until` is null or in the past.
- **Main Success Scenario:**
  1. User submits credentials to `POST /api/v1/auth/login` (OAuth2 password form).
  2. `AuthService` verifies Argon2id hash, resets `failed_attempts = 0`, generates a 15-minute HS256 JWT (`sub`, `role`, `scopes`, `exp`) and a 7-day refresh token, stores the `HMAC-SHA256` refresh digest in `user_session`, and returns `200 OK`.
  3. Before expiry, client calls `POST /api/v1/auth/refresh`; backend revokes the old `UserSession` and issues a fresh access + refresh token pair.
  4. On Sign Out, client calls `POST /api/v1/auth/logout`; backend revokes the session (`204 No Content`).
- **Alternate / Exception Flows:**
  - *Invalid password:* Increments `failed_attempts` (locks account for 15 min at 5 attempts) and returns generic `401 Unauthorized`.
  - *Replaying a rotated or logged-out refresh token:* Rejected with `401 Unauthorized`.
  - *Banned or deactivated account:* Rejected with `403 Forbidden`.
- **Postconditions:** Active session tracked server-side or permanently revoked on logout.

#### UC-04: Browse, Search (`?q=`) & Filter Courses *(Linked to FR-03 â€” Owner: `THE`)*
- **Primary Actor:** Guest, Student, or Admin.
- **Preconditions:** None (public read).
- **Main Success Scenario:**
  1. Visitor opens `/` (`GET /api/v1/courses`), seeing total courses, department counts, and live `/api/health` (`Online`) status.
  2. Visitor presses `/` or types a course code/title keyword (`GET /api/v1/courses?q=CSE451`), filters by Department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`) or Level (`100`â€“`400`), or toggles Grid/Table view.
  3. Clicking any course loads `/courses/{id}` (`GET /api/v1/courses/{id}`).
- **Alternate / Exception Flows:**
  - *No matches:* Returns `200 OK` with `items: []` and renders an empty state with reset action.
  - *Unknown `course_id`:* Returns `404 Not Found`.
- **Postconditions:** User navigates cleanly to the target course's resources.

#### UC-05: Manage Courses CRUD *(Linked to FR-04 â€” Owner: `TS`)*
- **Primary Actor:** Admin (`courses:write`).
- **Preconditions:** Admin is authenticated with `courses:write` scope.
- **Main Success Scenario:**
  1. Admin opens `/admin/courses` and submits a new course (`POST /api/v1/courses`), updates metadata (`PUT /api/v1/courses/{id}`), or removes a course (`DELETE /api/v1/courses/{id}`).
  2. Backend uppercases and validates `code` (2â€“20 chars), persists to `course`, records an `AuditLog` entry, and returns `201` / `200` / `204`.
- **Alternate / Exception Flows:**
  - *Duplicate course code:* Returns `409 Conflict`.
  - *Guest or Student caller:* Returns `401` or `403 Forbidden`.
- **Postconditions:** Public course catalogue reflects the change immediately.

#### UC-06: Browse & Filter Public Materials *(Linked to FR-05 â€” Owner: `TS`)*
- **Primary Actor:** Guest, Student, or Admin.
- **Preconditions:** Target course exists.
- **Main Success Scenario:**
  1. User opens `/courses/{id}`; frontend loads `GET /api/v1/courses/{id}/core-materials` and `GET /api/v1/courses/{id}/contributions`.
  2. User clicks a material type pill (`slides`, `notes`, `past_paper`, `book`, `other`) to filter both lists.
  3. Clicking any item opens the external HTTPS resource safely in a new tab.
- **Alternate / Exception Flows:**
  - *Unapproved contributions:* `pending` and `rejected` records are strictly excluded by the SQL query.
  - *Empty filter result:* Displays a clear empty-state message.
- **Postconditions:** Only verified materials are shown to public visitors.

#### UC-07: Manage Core Materials CRUD *(Linked to FR-06 â€” Owner: `TS`)*
- **Primary Actor:** Admin (`materials:write`).
- **Preconditions:** Admin is authenticated and target course exists.
- **Main Success Scenario:**
  1. Admin creates (`POST /api/v1/courses/{id}/core-materials`), edits (`PUT /api/v1/core-materials/{id}`), or deletes (`DELETE /api/v1/core-materials/{id}`) a curated material link.
  2. Pydantic `validate_http_url()` confirms `http://` or `https://` scheme before persisting.
- **Alternate / Exception Flows:**
  - *Non-HTTP(S) URL (e.g., `javascript:alert(1)`):* Rejected with `422 Unprocessable Entity`.
  - *Student/Guest caller:* Rejected with `403`/`401`.
- **Postconditions:** Official Core Material list updated immediately.

#### UC-08: Submit Pending Contribution *(Linked to FR-07 â€” Owner: `MJA`)*
- **Primary Actor:** Authenticated Student or Admin (`contributions:write`).
- **Preconditions:** User is logged in and target course exists.
- **Main Success Scenario:**
  1. User fills Title, Type, HTTPS URL, and Description on `/courses/{id}` and submits `POST /api/v1/courses/{id}/contributions`.
  2. Backend forces `status="pending"`, binds `author_id=current_user.id`, persists to `contribution`, logs `contribution_submitted` in `audit_log`, and returns `201 Created`.
- **Alternate / Exception Flows:**
  - *Guest caller:* Returns `401 Unauthorized`.
  - *Invalid URL or title `< 3` chars:* Returns `422 Unprocessable Entity`.
- **Postconditions:** Contribution awaits Admin review in `pending` state (hidden from public).

#### UC-09: Moderate Pending Contributions *(Linked to FR-08 â€” Owner: `MJA`)*
- **Primary Actor:** Admin (`contributions:moderate`).
- **Preconditions:** Admin is authenticated and `pending` contributions exist.
- **Main Success Scenario:**
  1. Admin loads the Moderation Queue (`GET /api/v1/contributions?status=pending`).
  2. Admin inspects the external link and clicks **Approve** or **Reject**, sending `PATCH /api/v1/contributions/{id}/status` with `{"status": "approved" | "rejected"}`.
  3. Backend updates status, records `contribution_approved` / `contribution_rejected` in `audit_log`, and returns `200 OK`.
- **Alternate / Exception Flows:**
  - *Student caller:* Returns `403 Forbidden`.
  - *Invalid status value:* Returns `422 Unprocessable Entity`.
- **Postconditions:** Approved contributions appear publicly; rejected ones remain permanently hidden.

#### UC-10: Edit / Withdraw Own Pending Contribution *(Linked to FR-09 â€” Owner: `MJA`)*
- **Primary Actor:** Contribution Author (Student); Admin (delete policy).
- **Preconditions:** Contribution exists; for Students, `author_id == current_user.id` and `status == "pending"`.
- **Main Success Scenario:**
  1. Student opens `/dashboard`, locates a `pending` submission, and updates (`PUT /api/v1/contributions/{id}`) or deletes (`DELETE /api/v1/contributions/{id}`) it.
  2. `ContributionService` verifies ownership and `pending` status, applies the change, and logs the audit event.
- **Alternate / Exception Flows:**
  - *Non-owner Student:* Returns `403 Forbidden`.
  - *Already `approved` or `rejected` contribution:* Student edit rejected (`400`/`409`).
- **Postconditions:** Pending submission updated or cleanly removed.

#### UC-11: Post Material Request *(Linked to FR-10 â€” Owner: `SMMI`)*
- **Primary Actor:** Authenticated Student or Admin (`requests:write`).
- **Preconditions:** User is logged in.
- **Main Success Scenario:**
  1. User enters a concise Request Title (`5â€“200` chars) and optional Description on `/courses/{id}` (`POST /api/v1/courses/{id}/requests`) or submits a new-course request (`POST /api/v1/requests` with `course_id=null`).
  2. Backend validates inputs, forces `status="open"`, persists `MaterialRequest`, and returns `201 Created`.
- **Alternate / Exception Flows:**
  - *Guest caller:* Returns `401 Unauthorized`.
  - *Title `< 5` chars:* Returns `422 Unprocessable Entity`.
- **Postconditions:** Request appears immediately in public request feeds with `Open` badge.

#### UC-12: Browse Material Requests *(Linked to FR-11 â€” Owner: `SMMI`)*
- **Primary Actor:** Guest, Student, or Admin.
- **Preconditions:** None (public read).
- **Main Success Scenario:**
  1. Visitor opens a course's Requests tab (`GET /api/v1/courses/{id}/requests`) or global requests list (`GET /api/v1/requests?status=open&new_course_only=false`).
  2. UI displays each request's title, description, author name, and `Open` / `Fulfilled` badge.
- **Alternate / Exception Flows:**
  - *Unknown `course_id`:* Returns `404 Not Found`.
- **Postconditions:** Visitors see unmet resource needs without exposing write controls to Guests.

#### UC-13: Fulfill / Delete Material Request *(Linked to FR-12 â€” Owner: `SMMI`)*
- **Primary Actor:** Request Owner or Admin (`requests:write`).
- **Preconditions:** Request exists and caller is either `author_id` or `role == "admin"`.
- **Main Success Scenario:**
  1. Owner or Admin clicks **Mark as Fulfilled** (`PATCH /api/v1/requests/{id}/fulfill`) or **Delete** (`DELETE /api/v1/requests/{id}`).
  2. `RequestService` enforces ownership/admin rule, transitions status to `"fulfilled"` (`200 OK`) or deletes (`204 No Content`).
- **Alternate / Exception Flows:**
  - *Another Student attempting fulfillment/deletion:* Blocked with `403 Forbidden`.
- **Postconditions:** Request reflects `fulfilled` status or is removed.

#### UC-14: Collaborate in Study Groups & Admin Audit Hub *(Linked to FR-12 â€” Owner: `SMMI` & `THE`)*
- **Primary Actor:** Authenticated Students (Study Groups) and Admins (Admin Hub).
- **Preconditions:** User is logged in; Admin Hub requires `stats:read` / `users:manage`.
- **Main Success Scenario:**
  1. *Study Groups (`/groups`):* Student creates a course-linked group (`POST /api/v1/groups`), adds peers with granular flags (`can_create`, `can_edit`, `can_assign`), and posts/assigns shared study resources (`POST/PATCH/DELETE /api/v1/groups/{id}/resources`).
  2. *Admin Hub (`/admin`):* Admin views overview metrics (`/admin/stats`, `/admin/overview-extended`), searches/bans/unbans/promotes users (`/admin/users/*`), revokes sessions, views Security Overview (`/admin/security`), and exports CSV audit logs (`/admin/activity/export`).
- **Alternate / Exception Flows:**
  - *Group member without `can_create` adding a resource, or non-owner renaming group:* Returns `403 Forbidden`.
  - *Admin trying to demote self or ban another Admin:* Blocked with `403 Forbidden`.
- **Postconditions:** Fine-grained collaboration and auditable administrative governance maintained.

---

## 4. Hierarchical Data Flow Diagrams (DFD Level 0, Level 1, and Level 2)

### 4.1 DFD Level 0 (Context Diagram)

```mermaid
flowchart LR
    Guest["GUEST<br/>(Unauthenticated Visitor)"]
    Student["STUDENT<br/>(Registered User)"]
    Admin["ADMIN<br/>(Platform Curator)"]
    System(("0.0<br/>PassDown<br/>Academic Resource-Sharing<br/>Platform"))

    Guest -->|"Course Search (?q=), Material Filters, Registration Data"| System
    System -->|"Public Courses, Core Materials, Approved Contributions & Requests"| Guest

    Student -->|"Credentials, Refresh Tokens, Contributions, Requests, Study Group Actions"| System
    System -->|"JWT + Rotating Refresh Token, Dashboard (/me), Group Boards"| Student

    Admin -->|"Course/Core Material CRUD, Moderation Decisions, User & Audit Commands"| System
    System -->|"Moderation Queue, Security Overview, CSV Audit Exports"| Admin
```

### 4.2 DFD Level 1 (Subsystem & Data Store Decomposition)

```mermaid
flowchart LR
    Guest["Guest"]
    Student["Student"]
    Admin["Admin"]

    P1(("1.0<br/>Auth, Session Rotation<br/>& Profile Mgmt<br/>(FR-01, FR-02)"))
    P2(("2.0<br/>Course & Core Material<br/>Catalogue<br/>(FR-03..FR-06)"))
    P3(("3.0<br/>Contribution Submission<br/>& Moderation<br/>(FR-07..FR-09)"))
    P4(("4.0<br/>Material Requests &<br/>Study Groups<br/>(FR-10..FR-12)"))
    P5(("5.0<br/>Admin Operations &<br/>Security Audit Hub"))

    D1[("D1: app_user &<br/>user_session")]
    D2[("D2: course &<br/>core_material")]
    D3[("D3: contribution")]
    D4[("D4: request &<br/>study_group*")]
    D5[("D5: audit_log")]

    Guest -->|"Register"| P1
    Guest -->|"Search ?q= / Filter"| P2
    Guest -->|"Browse Requests"| P4

    Student -->|"Login / Refresh / /me"| P1
    Student -->|"Submit / Edit Pending"| P3
    Student -->|"Requests & Groups"| P4

    Admin -->|"Course & Core CRUD"| P2
    Admin -->|"Approve / Reject"| P3
    Admin -->|"User Mgmt / CSV Export"| P5

    P1 <--> D1
    P2 <--> D2
    P2 -->|"Approved Only"| D3
    P3 <--> D3
    P4 <--> D4
    P1 & P2 & P3 & P5 --> D5
    P5 <--> D1 & D3 & D4
```

### 4.3 DFD Level 2 (Authentication/Session Rotation & Contribution Moderation Processes)

```mermaid
flowchart LR
    subgraph AuthSub["Process 1.0 Decomposition: Auth & Refresh Rotation (FR-01, FR-02)"]
        P11(("1.1 Register &<br/>Argon2id Hash"))
        P12(("1.2 Verify Login &<br/>Lockout Check"))
        P13(("1.3 Rotate Refresh &<br/>Revoke Old Session"))
        D1a[("D1: app_user")]
        D1b[("D1: user_session")]

        P11 -->|"Insert role=student"| D1a
        P12 <-->|"Check hash & failed_attempts"| D1a
        P12 -->|"Store HMAC-SHA256 digest"| D1b
        P13 <-->|"Revoke old & insert new"| D1b
    end

    subgraph ModSub["Process 3.0 Decomposition: Contribution Lifecycle (FR-07, FR-08, FR-09)"]
        P31(("3.1 Validate URL &<br/>Create Pending"))
        P32(("3.2 Owner Edit /<br/>Withdraw Pending"))
        P33(("3.3 Admin Moderate<br/>Approve / Reject"))
        D3[("D3: contribution")]
        D5[("D5: audit_log")]

        P31 -->|"Insert status=pending"| D3
        P32 <-->|"Check author_id & pending"| D3
        P33 <-->|"Set approved / rejected"| D3
        P31 & P32 & P33 -->|"Record audit trail"| D5
    end
```

---

## 5. Behavioral Design â€” UML State Transition Diagrams

### 5.1 State Diagram A: `Contribution` Entity Lifecycle (`FR-07`, `FR-08`, `FR-09`)

```mermaid
stateDiagram-v2
    [*] --> pending : POST /api/v1/courses/{id}/contributions [contributions:write]

    state pending {
        [*] --> Hidden_Pending
        Hidden_Pending : Public Visibility = HIDDEN
        Hidden_Pending : Owner PUT/DELETE = ALLOWED
    }

    pending --> pending : PUT /api/v1/contributions/{id} [is_owner && status == pending]
    pending --> approved : PATCH /api/v1/contributions/{id}/status {"status":"approved"} [Admin]
    pending --> rejected : PATCH /api/v1/contributions/{id}/status {"status":"rejected"} [Admin]
    pending --> Deleted : DELETE /api/v1/contributions/{id} [is_owner || Admin]

    state approved {
        [*] --> Public_Visible
        Public_Visible : Public Visibility = VISIBLE (FR-05)
        Public_Visible : Student Edits = LOCKED
    }

    state rejected {
        [*] --> Hidden_Rejected
        Hidden_Rejected : Public Visibility = HIDDEN
        Hidden_Rejected : Student Edits = LOCKED
    }

    approved --> Deleted : DELETE /api/v1/contributions/{id} [Admin only]
    rejected --> Deleted : DELETE /api/v1/contributions/{id} [Admin only]
    Deleted --> [*]
```

### 5.2 State Diagram B: `MaterialRequest` Entity Lifecycle (`FR-10`, `FR-11`, `FR-12`)

```mermaid
stateDiagram-v2
    [*] --> open : POST /api/v1/courses/{id}/requests or /api/v1/requests [requests:write]

    state open {
        [*] --> Open_Public
        Open_Public : Public Visibility = VISIBLE
        Open_Public : Badge = OPEN
    }

    open --> open : PUT /api/v1/requests/{id} [is_owner || Admin]
    open --> fulfilled : PATCH /api/v1/requests/{id}/fulfill [is_owner || Admin]
    open --> Deleted : DELETE /api/v1/requests/{id} [is_owner || Admin]

    state fulfilled {
        [*] --> Fulfilled_Public
        Fulfilled_Public : Public Visibility = VISIBLE
        Fulfilled_Public : Badge = FULFILLED (never reopens)
    }

    fulfilled --> Deleted : DELETE /api/v1/requests/{id} [is_owner || Admin]
    Deleted --> [*]
```

### 5.3 State Diagram C: `UserSession` & Account Lockout Lifecycle (`FR-02`)

```mermaid
stateDiagram-v2
    [*] --> Active_Session : POST /api/v1/auth/login [valid Argon2id + not locked/banned]
    Active_Session --> Rotated_Revoked : POST /api/v1/auth/refresh [revokes old token, issues new Active_Session]
    Active_Session --> Logged_Out_Revoked : POST /api/v1/auth/logout [sets revoked_at]
    Active_Session --> User_Or_Admin_Revoked : DELETE /api/v1/me/sessions/{id} or Admin revoke-sessions
    Active_Session --> Expired : now() > expires_at (7 days)
    Rotated_Revoked --> [*]
    Logged_Out_Revoked --> [*]
    User_Or_Admin_Revoked --> [*]
    Expired --> [*]
```

---

## 6. Relational Database Schema & ER Diagram (10 SQLAlchemy ORM Tables)

### 6.1 Entity-Relationship Diagram

```mermaid
erDiagram
    APP_USER ||--o{ USER_SESSION : "holds sessions"
    APP_USER ||--o{ CONTRIBUTION : "authors (author_id)"
    APP_USER ||--o{ REQUEST : "posts (author_id)"
    APP_USER ||--o{ STUDY_GROUP : "owns (owner_id)"
    APP_USER ||--o{ STUDY_GROUP_MEMBER : "joins (user_id)"
    APP_USER ||--o{ AUDIT_LOG : "triggers (user_id)"

    COURSE ||--o{ CORE_MATERIAL : "contains (course_id)"
    COURSE ||--o{ CONTRIBUTION : "receives (course_id)"
    COURSE ||--o{ REQUEST : "tracks (course_id)"

    STUDY_GROUP ||--o{ STUDY_GROUP_MEMBER : "has members"
    STUDY_GROUP ||--o{ STUDY_GROUP_RESOURCE : "shares resources"

    APP_USER {
        int id PK
        string name
        string email UK
        string password_hash "Argon2id + pepper"
        string role "student | admin"
        bool is_active
        string ban_reason
        int failed_attempts
        datetime locked_until
        datetime created_at
        datetime updated_at
    }
    USER_SESSION {
        int id PK
        int user_id FK
        string token_hash "HMAC-SHA256"
        string ip_address
        string browser
        datetime created_at
        datetime last_used_at
        datetime expires_at
        datetime revoked_at
    }
    COURSE {
        int id PK
        string code UK
        string title
        string department
        string semester_offered
        datetime created_at
        datetime updated_at
    }
    CORE_MATERIAL {
        int id PK
        int course_id FK
        string title
        string type "slides|notes|past_paper|book|other"
        string url "HTTP(S) validated"
        text description
        datetime created_at
        datetime updated_at
    }
    CONTRIBUTION {
        int id PK
        int course_id FK
        int author_id FK
        string author_name
        string title
        string type
        string url "HTTP(S) validated"
        text description
        string status "pending|approved|rejected"
        datetime created_at
        datetime updated_at
    }
    REQUEST {
        int id PK
        int course_id FK "nullable"
        int author_id FK
        string author_name
        string title "5-200 chars"
        text description
        string status "open|fulfilled"
        datetime created_at
        datetime updated_at
    }
    STUDY_GROUP {
        int id PK
        string name
        text description
        string course_code
        int owner_id FK
        datetime created_at
        datetime updated_at
    }
    STUDY_GROUP_MEMBER {
        int id PK
        int group_id FK
        int user_id FK
        bool can_create
        bool can_edit
        bool can_assign
        datetime added_at
    }
    STUDY_GROUP_RESOURCE {
        int id PK
        int group_id FK
        string title
        string url
        string resource_type
        text notes
        string status "open|done"
        int created_by_id FK
        int assigned_to_id FK
        datetime created_at
        datetime updated_at
    }
    AUDIT_LOG {
        int id PK
        int user_id FK
        string user_email
        string action
        text details
        string ip_address
        string user_agent
        bool is_security_event
        datetime created_at
    }
```

### 6.2 Production Persistence & Connection Design (`backend/core/database.py`)
- **Engine Configuration:** Uses `psycopg[binary]` (`postgresql+psycopg://`) over Supabase's IPv4 **Session Pooler** with `QueuePool(pool_size=5, max_overflow=5, pool_pre_ping=True, pool_recycle=300)` and `prepare_threshold=None` for PgBouncer compatibility.
- **Schema Safety & Seeding:** On cold start, `lifespan()` runs `init_db()`, `ensure_ban_reason_column()`, and idempotent `ensure_final_demo_data()` (seeding 9 users, 11 IUB courses across 5 departments, core materials, contributions, requests, and 4 study groups without duplicating existing rows).

---

## 7. UI Design & Jakob Nielsen's 10 Usability Heuristics

### 7.1 Frontend Route Map & Swiss Academic Archive Design System
- **Visual System:** Warm Archival Stone (`#f5f4f0`) light surface, Carbon (`#0b0c0e`) dark surface, Forest Emerald (`#0f5338`) accent, `Plus Jakarta Sans` UI typography, and `JetBrains Mono` for course codes and counts.
- **Core Routes:** `/` (Course Catalog), `/courses/:id` (Course Detail), `/login`, `/register`, `/dashboard` (Profile, Sessions, Own Submissions), `/groups` (Collaborative Study Groups), `/admin/*` (Moderation, Courses, Core Materials, Users, Audit Logs, Security), and `/about`.

### 7.2 Nielsen's 10 Usability Heuristics Compliance Matrix

| # | Nielsen Usability Heuristic | Concrete Design Implementation in PassDown |
|---|---|---|
| **1** | **Visibility of System Status** | Live `Online`/`Offline` API health pill in navbar, loading skeletons, status badges (`Pending`, `Approved`, `Rejected`, `Open`, `Fulfilled`), and toast notifications. |
| **2** | **Match Between System & Real World** | Authentic IUB academic terminology (`Course Code`, `Department`, `Semester Offered`, `Past Papers`, `Study Groups`). |
| **3** | **User Control and Freedom** | One-click filter resets, pending contribution edit/withdrawal (`FR-09`), individual session revocation (`/me/sessions`), and Light/Dark theme toggle. |
| **4** | **Consistency and Standards** | Shared CSS custom properties across all pages, consistent button hierarchy, and safe external-link affordances. |
| **5** | **Error Prevention** | Client + Pydantic v2 validation for `http(s)://` URLs and field lengths, submit-button locks, and server-side Admin self-demotion/ban protection (`403`). |
| **6** | **Recognition Rather Than Recall** | Sidebar Department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`) and Level (`100`â€“`400`) filters, material type pills, and `/` search shortcut hint. |
| **7** | **Flexibility and Efficiency of Use** | Instant `?q=` search, Card Grid vs. Table toggle, bulk admin operations, and one-click CSV exports. |
| **8** | **Aesthetic and Minimalist Design** | Editorial whitespace with zero clutter; Admin navigation and CRUD buttons are hidden from Guests and Students. |
| **9** | **Recognize, Diagnose & Recover from Errors** | Specific, actionable messages for `401` expired session, `403` permission denied, `409` duplicate email/code, and `422` validation errors, plus Retry button on network failure. |
| **10** | **Help and Documentation** | Helpful empty states on filtered lists, `/about` platform guide, inline form hints, and live `/api/docs` OpenAPI Swagger UI. |

---
