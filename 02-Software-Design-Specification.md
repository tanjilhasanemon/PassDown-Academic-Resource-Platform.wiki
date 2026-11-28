<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PassDown</h1>
<h2>Software Design Specification (SDS)</h2>

Document field | Value
-- | --
Document version | 2.1 — Final Submission (updated to match the final code and report)
Course | CSE 451 — Software Engineering
Institution | Independent University, Bangladesh (IUB)
Project | PassDown — Academic Resource-Sharing Platform
Baseline reference | PassDown Software Requirements Specification (SRS v2.0)
Repository | https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform
Submission date | November 2026

</body></html><!--EndFragment-->
</body>
</html># PassDown
## Software Design Specification (SDS)

| Document field | Value |
|---|---|
| Document version | 2.1 — Final Submission (updated to match the final code and report) |
| Course | CSE 451 — Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown — Academic Resource-Sharing Platform |
| Baseline reference | PassDown Software Requirements Specification (SRS v2.0) |
| Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |
| Submission date | November 2026 |

### Team information

| Role | Full name | Initials | Student ID | Assigned functional scope |
|---|---|---|---|---|
| Team Leader (Member 1) | Tanjil Hasan Emon | `THE` | `2331024` | `FR-01`, `FR-02`, `FR-03` (Auth, Sessions, Security and Course Discovery) |
| Member 2 | Tanjil Sarkar | `TS` | `2312026` | `FR-04`, `FR-05`, `FR-06` (Course Catalogue Admin and Core Materials) |
| Member 3 | Md Jawad Abdullah | `MJA` | `2230325` | `FR-07`, `FR-08`, `FR-09` (Contributions and Moderation) |
| Member 4 | S M Mashraful Islam | `SMMI` | `2230836` | `FR-10`, `FR-11`, `FR-12` (Material Requests, Study Groups and Admin Hub) |

### Revision history

| Version | What changed |
|---|---|
| 2.0 | First complete SDS: ECB architecture, 14 use cases, DFD 0/1/2, three state diagrams, ER diagram, Nielsen matrix. |
| 2.1 | Use case model rebuilt with **20 use cases** and actor generalization (same IDs as the final report). Added a **User Account** state diagram. Corrected the Contribution, Login Session and token-refresh rules to match the code. Added lockout (`429`) and ban (`403`) behaviour. Added draw.io diagram images, a data flow dictionary and a traceability table. |

---

## 1. Introduction and Design Overview

### 1.1 Purpose
This document turns the requirements in **PassDown SRS v2.0** into a design that matches the live code. It has six parts:

1. **Architecture (§2):** Entity-Control-Boundary (ECB) layers, deployed as one Vercel project (FastAPI backend and Vite frontend) with Supabase PostgreSQL.
2. **Use case model (§3):** a UML use case diagram and a narrative for each of the 20 use cases (`UC-01` to `UC-20`), linked to `FR-01` to `FR-12`.
3. **Data flow diagrams (§4):** DFD Level 0 (context), Level 1 and Level 2.
4. **State diagrams (§5):** `Contribution`, `MaterialRequest`, `UserAccount` and `LoginSession`.
5. **Database design (§6):** the 10-table SQLAlchemy 2.0 schema and ER diagram.
6. **UI design (§7):** the route map, the design system and the Nielsen heuristics table. §8 links requirements, use cases, diagrams and tests.

### 1.2 Design Goals and Principles
- **Defense in depth.** The UI hides controls for convenience, but the backend checks every login, OAuth2 scope, owner rule and Study Group permission.
- **Safe storage of secrets.** Passwords use **Argon2id** with a server-side pepper. Refresh tokens are stored only as keyed **HMAC-SHA256** digests in `user_session`, and the digest is replaced every time the token is used.
- **One origin in production.** The root `vercel.json` sends `/api/(.*)` to FastAPI (`backend/main.py`) and everything else to the React 19 + Vite 8 app (`frontend/dist`).
- **Easy to test.** ECB layers can be tested one by one: 21 Pytest tests, 349 of 349 docstrings (100%), and automatic Ruff, Bandit, `tsc`, CodeQL and Sphinx checks.

---

## 2. Architectural Design — Entity-Control-Boundary (ECB)

### 2.1 System Architecture Diagram

```mermaid
flowchart TB
    subgraph Boundary["BOUNDARY LAYER (React app and HTTP/REST transport)"]
        UI["React 19 + TypeScript 7 + Vite 8<br/>(Swiss Academic Archive UI, light and dark themes, AuthContext, Axios client)"]
        Routers["FastAPI routers (backend/api/v1/*.py) + Pydantic v2 schemas (backend/schemas/*.py)<br/>(HTTP codes 200/201/204/401/403/404/409/422/429, URL and length checks, security headers)"]
        UI -->|"HTTPS JSON + Bearer JWT / refresh token"| Routers
    end

    subgraph Control["CONTROL LAYER (business rules, security, RBAC, audit)"]
        AuthCtrl["Auth and session services (services/auth.py, services/session.py, core/security.py)<br/>(Argon2id + pepper, 15-min HS256 JWT, 7-day HMAC-SHA256 refresh token, 5-attempt lockout)"]
        CourseCtrl["Course and material services (services/course.py, services/core_material.py)<br/>(search with ?q=, department and level filters, Core Material CRUD)"]
        ModCtrl["Contribution, request and group logic (services/contribution.py, services/request.py, api/v1/groups.py)<br/>(moderation, owner checks, group permissions)"]
        AdminCtrl["Admin, stats and audit (services/user.py, services/stats.py, api/v1/admin.py, api/v1/admin_ops.py, core/audit.py)<br/>(ban and role safety rules, CSV export, audit trail)"]
    end

    subgraph Entity["ENTITY LAYER (repositories, SQLAlchemy 2.0 models, PostgreSQL)"]
        Repos["Repositories (backend/repositories/*.py)<br/>(parameterized queries, paging, filters)"]
        Models["SQLAlchemy 2.0 models (backend/models/*.py) on Supabase PostgreSQL (session pooler)<br/>(app_user, user_session, course, core_material, contribution, request, study_group*, audit_log)"]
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

### 2.2 Component-to-Code Mapping

| ECB layer | Folder | Main files | What it does |
|---|---|---|---|
| **Boundary (UI)** | `frontend/src/` | `pages/CourseListPage.tsx`, `CourseDetailPage.tsx`, `LoginPage.tsx`, `RegisterPage.tsx`, `DashboardPage.tsx`, `GroupsPage.tsx`, `AdminDashboardPage.tsx`, `AdminCoursesPage.tsx`, `AdminMaterialsPage.tsx`, `AdminModerationPage.tsx`, `api/client.ts` | Shows the pages, keeps the login state, refreshes the access token after a `401`, and shows loading, empty and error states. |
| **Boundary (HTTP)** | `backend/api/v1/`, `backend/schemas/` | `auth.py`, `me.py`, `courses.py`, `core_materials.py`, `contributions.py`, `requests.py`, `groups.py`, `admin.py`, `admin_ops.py`, `schemas/*.py` | Reads HTTP requests, checks URL, text and enum fields with Pydantic v2, declares OAuth2 scopes and returns safe responses. |
| **Control (logic)** | `backend/services/`, `backend/core/`, `backend/dependencies/` | `services/auth.py`, `session.py`, `course.py`, `contribution.py`, `request.py`, `user.py`, `stats.py`, `core/security.py`, `core/audit.py`, `dependencies/auth.py` | Checks passwords and tokens, lockout, owner rules and audit logging. |
| **Entity (data)** | `backend/models/`, `backend/repositories/`, `backend/alembic/` | `models/app_user.py`, `user_session.py`, `course.py`, `core_material.py`, `contribution.py`, `request.py`, `study_group.py`, `audit_log.py`, `repositories/*.py` | Maps tables, enforces unique and foreign keys, and runs parameterized queries on PostgreSQL (SQLite in tests). |

---

## 3. UML Use Case Model and Narratives

### 3.1 UML Use Case Diagram

PassDown has three actors. **Student inherits every Guest use case, and Admin inherits every Student use case**, because the Admin role holds all 9 scopes. **UC-06 Lock Account** extends **UC-02 Log In**. **UC-20 Record Audit Event** is included by the admin actions that are written to the audit log.

![[UML use case diagram](https://claude.ai/chat/images/usecase-diagram.png)](images/usecase-diagram.png)

*Figure 3.1 — Use case diagram drawn in draw.io. The same model is shown below in Mermaid so it can be edited in the wiki.*

```mermaid
flowchart LR
    Guest(["Guest"])
    Student(["Student"])
    Admin(["Admin"])
    Student -->|"inherits all Guest use cases"| Guest
    Admin -->|"inherits all Student use cases"| Student

    subgraph PassDown["PassDown System"]
        subgraph Pub["Public access"]
            UC01(["UC-01 Register Account"])
            UC02(["UC-02 Log In"])
            UC06(["UC-06 Lock Account"])
            UC03(["UC-03 Browse and Search Courses"])
            UC04(["UC-04 View Course Materials"])
            UC05(["UC-05 View Material Requests"])
        end
        subgraph Stu["Authenticated student features"]
            UC07(["UC-07 View Dashboard and Manage Profile"])
            UC08(["UC-08 Manage Login Sessions"])
            UC09(["UC-09 Submit Contribution"])
            UC10(["UC-10 Edit or Delete Contribution"])
            UC11(["UC-11 Post Material Request"])
            UC12(["UC-12 Manage Material Request"])
            UC13(["UC-13 Manage Study Groups"])
            UC14(["UC-14 Manage Group Resources"])
        end
        subgraph Adm["Administration"]
            UC15(["UC-15 Manage Courses"])
            UC16(["UC-16 Moderate Contributions"])
            UC17(["UC-17 Manage Users"])
            UC18(["UC-18 Manage Core Materials"])
            UC19(["UC-19 View Statistics and Audit Logs"])
            UC20(["UC-20 Record Audit Event"])
        end
    end

    Guest --- UC01
    Guest --- UC02
    Guest --- UC03
    Guest --- UC04
    Guest --- UC05
    Student --- UC07
    Student --- UC08
    Student --- UC09
    Student --- UC10
    Student --- UC11
    Student --- UC12
    Student --- UC13
    Student --- UC14
    Admin --- UC15
    Admin --- UC16
    Admin --- UC17
    Admin --- UC18
    Admin --- UC19
    UC06 -.->|"extend"| UC02
    UC15 -.->|"include"| UC20
    UC16 -.->|"include"| UC20
    UC17 -.->|"include"| UC20
```

### 3.2 Use Case Narratives (`UC-01` to `UC-20`)

> Rules for every protected use case: the caller needs a valid Bearer JWT (otherwise `401`) and the right scope (otherwise `403`). A failed request never changes data.

#### UC-01: Register Account *(FR-01 — owner `THE`)*
- **Primary actor:** Guest.
- **Preconditions:** The email is not yet in `app_user`.
- **Main success scenario:**
  1. The visitor opens `/register` and enters name, email and password.
  2. The frontend sends `POST /api/v1/auth/register`.
  3. The backend validates the data, hashes the password with Argon2id and the pepper, sets `role="student"`, saves the user and writes an audit entry (`register`).
  4. The backend returns `201 Created` with the user data, never including `password_hash`.
- **Alternative and exception flows:**
  - Email already used: `409 Conflict`.
  - Bad email or password shorter than 8 characters: `422`.
  - A `role` field in the request is ignored. The account is always a `student`.
- **Postcondition:** A new active Student account exists.

#### UC-02: Log In *(FR-02 — owner `THE`)*
- **Primary actor:** Guest with an account (Student or Admin).
- **Preconditions:** The account exists and is active.
- **Main success scenario:**
  1. The user sends the email and password to `POST /api/v1/auth/login` (OAuth2 form).
  2. The backend checks whether the account is locked, then verifies the Argon2id hash, and resets `failed_attempts`.
  3. The backend saves a `user_session` row (with the HMAC-SHA256 digest of the refresh token) and returns a **15-minute HS256 JWT** and a **7-day refresh token**.
  4. The frontend keeps the tokens in browser session storage. When the access token expires, it calls `POST /api/v1/auth/refresh`. The backend **replaces the digest on the same session row** and returns a new pair. The old refresh token stops working.
  5. On sign out, the frontend calls `POST /api/v1/auth/logout` and the session is revoked (`204`).
- **Alternative and exception flows:**
  - Wrong password: generic `401` message and `failed_attempts` goes up. The 5th failure starts UC-06.
  - Account is locked: `429 Too Many Requests` with the minutes left.
  - Account is banned: `403 Forbidden` ("Account is deactivated").
  - Refresh token reused after rotation, revoked or expired: `401`. If the user was banned, the session is revoked and the answer is `401`.
- **Postcondition:** An active session exists, or it is revoked after logout.

#### UC-03: Browse and Search Courses *(FR-03 — owner `THE`)*
- **Primary actor:** Guest (also Student and Admin).
- **Preconditions:** None (public).
- **Main success scenario:**
  1. The visitor opens `/` (`GET /api/v1/courses`) and sees courses, counts and the live API health status.
  2. The visitor presses `/` or types a code or title (`?q=CSE451`), picks a department or level, or switches between grid and table view.
  3. The visitor opens a course (`GET /api/v1/courses/{id}`).
- **Alternative and exception flows:**
  - No match: `200 OK` with `items: []` and an empty state with a reset action.
  - Unknown course id: `404 Not Found`.
- **Postcondition:** Nothing is changed.

#### UC-04: View Course Materials *(FR-05 — owner `TS`)*
- **Primary actor:** Guest (also Student and Admin).
- **Preconditions:** The course exists.
- **Main success scenario:**
  1. The user opens `/courses/{id}`. The frontend loads `GET .../core-materials` and `GET .../contributions`.
  2. The user picks a type pill (`slides`, `notes`, `past_paper`, `book`, `other`).
  3. The user opens a link, which opens in a new tab.
- **Alternative and exception flows:**
  - `pending` and `rejected` Contributions are never returned.
  - No result after filtering: empty state. Unknown course: `404`.
- **Postcondition:** Nothing is changed.

#### UC-05: View Material Requests *(FR-11 — owner `SMMI`)*
- **Primary actor:** Guest (also Student and Admin).
- **Preconditions:** None (public).
- **Main success scenario:**
  1. The visitor opens the Requests tab of a course (`GET /api/v1/courses/{id}/requests`) or the global list (`GET /api/v1/requests?status=open`).
  2. The UI shows the title, description, author and an `Open` or `Fulfilled` badge. Guests see no write controls.
- **Alternative and exception flows:** Unknown course: `404`. No Requests: empty state.
- **Postcondition:** Nothing is changed.

#### UC-06: Lock Account *(FR-02 — extends UC-02, system)*
- **Trigger:** A login attempt fails.
- **Main success scenario:**
  1. The backend adds 1 to `failed_attempts` for each wrong password.
  2. At the 5th failure it sets `locked_until` to now plus 15 minutes.
  3. Login attempts return `429` until the time ends or an Admin unlocks the user (UC-17).
- **Alternative flow:** A successful login before the 5th failure resets the counter to 0.
- **Postcondition:** The account is locked for 15 minutes.

#### UC-07: View Dashboard and Manage Profile *(FR-01 — owner `THE`)*
- **Primary actor:** Student or Admin.
- **Preconditions:** A valid JWT with `profile:read` and `profile:write`.
- **Main success scenario:**
  1. The user opens `/dashboard`. The frontend loads `GET /me`, `/me/summary`, `/me/contributions` and `/me/requests`.
  2. The user changes the display name (`PATCH /me`) or the password (`POST /me/password`).
  3. The backend checks the current password, saves the change, writes an audit entry and returns `204`.
- **Alternative and exception flows:** Wrong current password: `400` and a `password_change_failed` audit entry. Expired token: `401`.
- **Postcondition:** The profile or password is updated.

#### UC-08: Manage Login Sessions *(FR-01, FR-02 — owner `THE`)*
- **Primary actor:** Student or Admin.
- **Preconditions:** Logged in.
- **Main success scenario:**
  1. The user opens the sessions list (`GET /me/sessions`) and sees browser, IP address, last use and expiry.
  2. The user revokes one session (`DELETE /me/sessions/{id}`, `204`).
  3. The backend sets `revoked_at`, so that refresh token stops working.
- **Alternative and exception flows:** A session that does not belong to the user: `404`.
- **Postcondition:** The chosen session is revoked.

#### UC-09: Submit Contribution *(FR-07 — owner `MJA`)*
- **Primary actor:** Student or Admin.
- **Preconditions:** A valid JWT with `contributions:write`. The course exists.
- **Main success scenario:**
  1. The user enters title, type, URL and description on `/courses/{id}` and sends `POST /api/v1/courses/{id}/contributions`.
  2. The backend checks the title (3–200 characters) and the URL (`http` or `https`), sets `status="pending"` and the author, saves it and writes `contribution_submitted` to `audit_log`.
  3. The backend returns `201 Created`.
- **Alternative and exception flows:** Guest: `401`. Bad input: `422`. Unknown course: `404`.
- **Postcondition:** A hidden `pending` Contribution waits for review.

#### UC-10: Edit or Delete Contribution *(FR-09 — owner `MJA`)*
- **Primary actor:** The author (Student). An Admin can delete.
- **Preconditions:** To edit, the user is the author and the status is `pending`.
- **Main success scenario (edit):**
  1. The author opens a pending item on `/dashboard` and sends `PUT /api/v1/contributions/{id}`.
  2. The service checks the author and the `pending` status, saves the change and writes an audit entry. The status stays `pending`.
- **Main success scenario (delete):** The author or an Admin sends `DELETE /api/v1/contributions/{id}`. The item is removed in **any** status (`204`).
- **Alternative and exception flows:** Edit by another user: `403`. Edit after approval or rejection: `409`. Unknown id: `404`. An Admin cannot edit someone else’s Contribution.
- **Postcondition:** The item is updated or removed.

#### UC-11: Post Material Request *(FR-10 — owner `SMMI`)*
- **Primary actor:** Student or Admin.
- **Preconditions:** A valid JWT with `requests:write`.
- **Main success scenario:**
  1. The user enters a title (5–200 characters), an optional description and an optional course (`POST /courses/{id}/requests`, or `POST /requests` with no course for a new-course request).
  2. The backend checks the input, sets `status="open"`, saves it and returns `201`.
- **Alternative and exception flows:** Guest: `401`. Short title: `422`. Unknown course: `404`.
- **Postcondition:** The Request is public with an `Open` badge.

#### UC-12: Manage Material Request *(FR-12 — owner `SMMI`)*
- **Primary actor:** The author, or an Admin.
- **Preconditions:** A valid JWT with `requests:write`. The user is the author or an Admin.
- **Main success scenario:**
  1. The user chooses Edit (`PUT /requests/{id}`), Mark as fulfilled (`PATCH /requests/{id}/fulfill`) or Delete (`DELETE /requests/{id}`, `204`).
  2. The service checks the author or Admin rule and saves the change.
- **Alternative and exception flows:** Another Student: `403`. Fulfilling again keeps the status `fulfilled`. Unknown id: `404`.
- **Postcondition:** The Request is updated, fulfilled or removed.

#### UC-13: Manage Study Groups *(FR-12 — owner `SMMI`)*
- **Primary actor:** Student.
- **Preconditions:** Logged in.
- **Main success scenario:**
  1. The student creates a group on `/groups` (`POST /groups`) and becomes its owner.
  2. The owner adds members by email (`POST /groups/{id}/members`) and sets `can_create`, `can_edit` and `can_assign`.
  3. The owner changes permissions, removes members, renames or deletes the group.
- **Alternative and exception flows:** Not the owner: `403`. Email not found: `404`. An Admin can view and delete any group.
- **Postcondition:** The group and its members are up to date.

#### UC-14: Manage Group Resources *(FR-12 — owner `SMMI`)*
- **Primary actor:** A group member.
- **Preconditions:** The user is a member of the group.
- **Main success scenario:**
  1. A member with `can_create` adds a resource (title, link, type, notes) with `POST /groups/{id}/resources`.
  2. A member with `can_assign` assigns it to a member.
  3. A member with `can_edit` edits it or changes its status between `open` and `done`.
- **Alternative and exception flows:** Missing permission: `403`. User not in the group: refused.
- **Postcondition:** The shared resource list is updated.

#### UC-15: Manage Courses *(FR-04 — owner `TS`)*
- **Primary actor:** Admin (`courses:write`).
- **Main success scenario:**
  1. The Admin opens `/admin/courses` and creates (`POST /courses`), edits (`PUT /courses/{id}`) or deletes (`DELETE /courses/{id}`) a course.
  2. The backend trims and upper-cases the code, saves the change, writes an audit entry (`course_created`, `course_updated` or `course_deleted`) and returns `201`, `200` or `204`.
- **Alternative and exception flows:** Repeated code: `409`. Student or Guest: `403` or `401`.
- **Rule:** Deleting a course also deletes its Core Materials, Contributions and Requests (foreign keys use `ON DELETE CASCADE`).
- **Postcondition:** The public catalogue shows the change.

#### UC-16: Moderate Contributions *(FR-08 — owner `MJA`)*
- **Primary actor:** Admin (`contributions:moderate`).
- **Main success scenario:**
  1. The Admin opens `/admin/moderation` and loads the queue (`GET /contributions?status=pending`).
  2. The Admin opens the external link and chooses Approve or Reject (`PATCH /contributions/{id}/status` with `approved` or `rejected`).
  3. The backend saves the status and writes an audit entry.
- **Alternative and exception flows:** Student: `403`. Any other status value: `422`. The Admin can change a decision later. Bulk delete and CSV export are in `/admin/contributions/*`.
- **Postcondition:** Approved items are public. Rejected items stay hidden.

#### UC-17: Manage Users *(FR-12 — owner `THE` and `SMMI`)*
- **Primary actor:** Admin (`users:manage`).
- **Main success scenario:**
  1. The Admin searches users (`GET /admin/users/search`) and opens one (`/admin/users/{id}/detail`).
  2. The Admin bans or unbans, changes the role, unlocks the account, revokes all sessions, bans in bulk or exports a CSV.
  3. The backend applies the action and writes an audit entry.
- **Alternative and exception flows:** An Admin cannot change their own role, ban themselves or ban another Admin: `403`. Non-admin: `403`.
- **Postcondition:** The user’s status, role or sessions are changed.

#### UC-18: Manage Core Materials *(FR-06 — owner `TS`)*
- **Primary actor:** Admin (`materials:write`).
- **Preconditions:** The course exists.
- **Main success scenario:**
  1. The Admin creates (`POST /courses/{id}/core-materials`), edits (`PUT /core-materials/{id}`) or deletes (`DELETE /core-materials/{id}`) a link.
  2. `validate_http_url()` checks that the URL starts with `http://` or `https://`.
  3. The backend saves the change.
- **Alternative and exception flows:** `javascript:alert(1)` or another scheme: `422`. Unknown course: `404`. Non-admin: `403`.
- **Postcondition:** The public course page shows the updated list.

#### UC-19: View Statistics and Audit Logs *(FR-12 — owner `THE` and `SMMI`)*
- **Primary actor:** Admin (`stats:read`).
- **Main success scenario:**
  1. The Admin opens `/admin`. The hub loads `/admin/stats`, `/admin/overview-extended` and `/admin/security`.
  2. The Admin filters the activity log (`/admin/activity`, `/admin/activity/filters`), exports it as CSV (`/admin/activity/export`) or purges old entries (`DELETE /admin/activity/purge`).
  3. The Admin also lists study groups (`/admin/groups`) and can delete them in bulk.
- **Alternative and exception flows:** Non-admin: `403`. No entries: empty state.
- **Postcondition:** Nothing is changed, except after a purge or a bulk delete.

#### UC-20: Record Audit Event *(system — included by UC-15, UC-16, UC-17)*
- **Trigger:** An audited action finishes.
- **Main success scenario:**
  1. `core/audit.py` writes a row to `audit_log` with the user, email, action, details, IP address, user agent, a security flag and the time.
  2. The Admin reads it later in UC-19.
- **Note:** The same helper also records register, login, failed login, logout, password changes, session revocations and group events.
- **Alternative flow:** If the user is deleted later, the entry stays and `user_id` becomes empty.

---

## 4. Data Flow Diagrams (Level 0, Level 1, Level 2)

### 4.1 [DFD Level 0](https://claude.ai/chat/images/dfd-level0.png) (Context Diagram)

The whole system is one process. The three actors are the only external entities. The database is inside the system, so it is not shown here.

![DFD Level 0](images/dfd-level0.png)

*Figure 4.1 — DFD Level 0 drawn in draw.io, with the same data flows as the Mermaid version below.*

```mermaid
flowchart LR
    Guest["GUEST"]
    Student["STUDENT"]
    Admin["ADMIN"]
    System(("0<br/>PassDown<br/>System"))

    Guest -->|"F01 Registration details"| System
    Guest -->|"F02 Browse and search queries and filters"| System
    System -->|"F03 Public catalogue data"| Guest
    System -->|"F04 Registration result and errors"| Guest

    Student -->|"F05 Login credentials"| System
    Student -->|"F06 Contributions, Requests, profile and session changes"| System
    Student -->|"F07 Study group data"| System
    System -->|"F08 Access and refresh tokens"| Student
    System -->|"F09 Dashboard, profile and group workspace"| Student
    System -->|"F10 Confirmations and errors"| Student

    Admin -->|"F11 Login credentials"| System
    Admin -->|"F12 Course, Core Material and moderation decisions"| System
    Admin -->|"F13 User management and audit or statistics queries"| System
    System -->|"F14 Access and refresh tokens"| Admin
    System -->|"F15 Moderation queue, users, statistics and audit logs"| Admin
    System -->|"F16 Confirmations and errors"| Admin
```

#### Data flow dictionary

| ID | Data flow | Direction | Contents |
|---|---|---|---|
| F01 | Registration details | Guest → System | Name, email, password |
| F02 | Browse and search queries and filters | Guest → System | Search text, department and level, material type |
| F03 | Public catalogue data | System → Guest | Courses, Core Materials, approved Contributions, Requests with status |
| F04 | Registration result and errors | System → Guest | Account-created message, or validation or duplicate-email error |
| F05 | Login credentials | Student → System | Email, password |
| F06 | Contributions, Requests, profile and session changes | Student → System | Contribution and Request details, edit, fulfill and delete commands, display name, new password, session revocation |
| F07 | Study group data | Student → System | Group name and course, member emails and permissions, group resources |
| F08 | Access and refresh tokens | System → Student | 15-minute JWT with role and scopes, 7-day refresh token |
| F09 | Dashboard, profile and group workspace | System → Student | Own summary, Contributions, Requests, sessions, groups |
| F10 | Confirmations and errors | System → Student | Success messages, `401`, `403`, `404`, `409`, `422`, `429` |
| F11 | Login credentials | Admin → System | Email, password |
| F12 | Course, Core Material and moderation decisions | Admin → System | Course and material data, approve or reject, delete commands |
| F13 | User management and audit or statistics queries | Admin → System | Search, ban, unban, role change, unlock, session revocation, exports, audit filters and purge |
| F14 | Access and refresh tokens | System → Admin | 15-minute JWT with all scopes, 7-day refresh token |
| F15 | Moderation queue, users, statistics and audit logs | System → Admin | Pending Contributions, user data, statistics, activity log, security overview, CSV files |
| F16 | Confirmations and errors | System → Admin | Success messages, `403` and validation errors |

### 4.2 DFD Level 1 (Subsystems and Data Stores)

```mermaid
flowchart LR
    Guest["Guest"]
    Student["Student"]
    Admin["Admin"]

    P1(("1.0<br/>Auth, Sessions<br/>and Profile<br/>(FR-01, FR-02)"))
    P2(("2.0<br/>Course and Core<br/>Material Catalogue<br/>(FR-03 to FR-06)"))
    P3(("3.0<br/>Contributions<br/>and Moderation<br/>(FR-07 to FR-09)"))
    P4(("4.0<br/>Requests and<br/>Study Groups<br/>(FR-10 to FR-12)"))
    P5(("5.0<br/>Admin Operations<br/>and Audit Hub<br/>(FR-12)"))

    D1[("D1: app_user<br/>and user_session")]
    D2[("D2: course<br/>and core_material")]
    D3[("D3: contribution")]
    D4[("D4: request and<br/>study_group tables")]
    D5[("D5: audit_log")]

    Guest -->|"Register"| P1
    Guest -->|"Search and filter"| P2
    Guest -->|"Browse Requests"| P4

    Student -->|"Login, refresh, /me"| P1
    Student -->|"Submit, edit, delete"| P3
    Student -->|"Requests and groups"| P4

    Admin -->|"Course and Core Material CRUD"| P2
    Admin -->|"Approve or reject"| P3
    Admin -->|"User management, CSV export"| P5

    P1 <--> D1
    P2 <--> D2
    P2 -->|"Read approved items"| D3
    P3 <--> D3
    P4 <--> D4
    P1 & P2 & P3 & P4 & P5 --> D5
    P5 <--> D1 & D3 & D4
```

### 4.3 DFD Level 2 (Auth and Contribution Processes)

```mermaid
flowchart LR
    subgraph AuthSub["Process 1.0: Auth and Session Rotation (FR-01, FR-02)"]
        P11(("1.1 Register and<br/>hash password"))
        P12(("1.2 Check lock and<br/>verify login"))
        P13(("1.3 Rotate refresh<br/>token"))
        D1a[("D1: app_user")]
        D1b[("D1: user_session")]

        P11 -->|"Insert role=student"| D1a
        P12 <-->|"Check hash and failed_attempts"| D1a
        P12 -->|"Insert session with HMAC-SHA256 digest"| D1b
        P13 <-->|"Replace digest, last_used_at and expires_at on the same row"| D1b
    end

    subgraph ModSub["Process 3.0: Contribution Life Cycle (FR-07, FR-08, FR-09)"]
        P31(("3.1 Validate URL and<br/>create pending"))
        P32(("3.2 Owner edit<br/>or delete"))
        P33(("3.3 Admin approve<br/>or reject"))
        D3[("D3: contribution")]
        D5[("D5: audit_log")]

        P31 -->|"Insert status=pending"| D3
        P32 <-->|"Check author and pending"| D3
        P33 <-->|"Set approved or rejected"| D3
        P31 & P32 & P33 -->|"Write audit entry"| D5
    end
```

---

## 5. Behavioral Design — UML State Diagrams

Each arrow reads *event [guard] / action*. Four objects have rules that depend on their state.

### 5.1 State Diagram A: `Contribution` (FR-07, FR-08, FR-09)

![[Contribution state diagram](https://claude.ai/chat/images/state-contribution.png)](images/state-contribution.png)

```mermaid
stateDiagram-v2
    [*] --> Pending : submit [contributions:write, valid input]
    Pending --> Pending : edit [owner]
    Pending --> Approved : approve [Admin]
    Pending --> Rejected : reject [Admin]
    Approved --> Rejected : reject [Admin]
    Rejected --> Approved : approve [Admin]
    Pending --> [*] : delete [owner or Admin]
    Approved --> [*] : delete [owner or Admin]
    Rejected --> [*] : delete [owner or Admin]

    Pending : hidden from the public, owner may edit
    Approved : public, owner may not edit
    Rejected : hidden, owner may not edit
```

- Only the owner can edit, and only in `Pending` (other states give `409`). An Admin cannot edit.
- The status endpoint accepts `approved` or `rejected` at any time, so an Admin can reverse a decision.
- The owner or an Admin can delete in every state.

### 5.2 State Diagram B: `MaterialRequest` (FR-10, FR-11, FR-12)

![[Material Request state diagram](https://claude.ai/chat/images/state-material-request.png)](images/state-material-request.png)

```mermaid
stateDiagram-v2
    [*] --> Open : post [requests:write, title 5 to 200]
    Open --> Open : edit [owner or Admin]
    Open --> Fulfilled : fulfill [owner or Admin]
    Fulfilled --> Fulfilled : edit or fulfill again
    Open --> [*] : delete [owner or Admin]
    Fulfilled --> [*] : delete [owner or Admin]

    Open : public, badge OPEN
    Fulfilled : public, badge FULFILLED, never reopens
```

### 5.3 State Diagram C: `UserAccount` (FR-02)

![[User Account state diagram](https://claude.ai/chat/images/state-user-account.png)](images/state-user-account.png)

```mermaid
stateDiagram-v2
    [*] --> Active : register [role = student]
    Active --> Active : login fails [below 5 attempts]
    Active --> Locked : login fails [5th attempt]
    Locked --> Active : 15 minutes pass or Admin unlocks
    Locked --> Locked : login attempt [429]
    Active --> Banned : ban [Admin, not self, not another Admin]
    Banned --> Active : unban [Admin]
    Banned --> Banned : login attempt [403]

    Active : login allowed, failed attempts counted
    Locked : locked_until is in the future
    Banned : is_active is false
```

### 5.4 State Diagram D: `LoginSession` (FR-02)

![[Login Session state diagram](https://claude.ai/chat/images/state-login-session.png)](images/state-login-session.png)

```mermaid
stateDiagram-v2
    [*] --> Active : login [valid credentials]
    Active --> Active : refresh [valid token] / replace digest, extend 7 days
    Active --> Revoked : logout or revoke [user or Admin], or refresh by a banned user
    Active --> Expired : 7 days without refresh
    Revoked --> Revoked : refresh attempt [401]
    Expired --> Expired : refresh attempt [401]
```

---

## 6. Database Design and ER Diagram (10 Tables)

### 6.1 Entity-Relationship Diagram

```mermaid
erDiagram
    APP_USER ||--o{ USER_SESSION : "has sessions"
    APP_USER ||--o{ CONTRIBUTION : "writes (author_id)"
    APP_USER ||--o{ REQUEST : "posts (author_id)"
    APP_USER ||--o{ STUDY_GROUP : "owns (owner_id)"
    APP_USER ||--o{ STUDY_GROUP_MEMBER : "joins (user_id)"
    APP_USER ||--o{ AUDIT_LOG : "causes (user_id)"

    COURSE ||--o{ CORE_MATERIAL : "has (course_id)"
    COURSE ||--o{ CONTRIBUTION : "receives (course_id)"
    COURSE ||--o{ REQUEST : "is asked about (course_id)"

    STUDY_GROUP ||--o{ STUDY_GROUP_MEMBER : "has members"
    STUDY_GROUP ||--o{ STUDY_GROUP_RESOURCE : "shares resources"

    APP_USER {
        int id PK
        string name
        string email UK
        string password_hash "Argon2id + pepper"
        string role "student or admin"
        bool is_active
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
        string type "slides, notes, past_paper, book, other"
        string url "http or https"
        string description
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
        string url "http or https"
        string description
        string status "pending, approved, rejected"
        datetime created_at
        datetime updated_at
    }
    REQUEST {
        int id PK
        int course_id FK "can be empty"
        int author_id FK
        string author_name
        string title "5 to 200 characters"
        string description
        string status "open or fulfilled"
        datetime created_at
        datetime updated_at
    }
    STUDY_GROUP {
        int id PK
        string name
        string description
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
        string notes
        string status "open or done"
        int created_by_id FK
        int assigned_to_id FK
        datetime created_at
        datetime updated_at
    }
    AUDIT_LOG {
        int id PK
        int user_id FK "can be empty"
        string user_email
        string action
        string details
        string ip_address
        string user_agent
        bool is_security_event
        datetime created_at
    }
```

**Delete rules.** Deleting a `course` deletes its Core Materials, Contributions and Requests (`ON DELETE CASCADE`). Deleting a user sets `author_id` (and the audit `user_id`) to empty, so Contributions, Requests and audit entries are kept. Deleting a study group deletes its members and resources. The ban reason is kept in the audit log, and a `ban_reason` column is added at startup by `ensure_ban_reason_column()`.

### 6.2 Production Persistence (`backend/core/database.py`)
- **Engine:** `psycopg[binary]` (`postgresql+psycopg://`) through the Supabase IPv4 **session pooler**, with `pool_size=5`, `pool_recycle=300` and `prepare_threshold=None` for PgBouncer.
- **Startup:** `lifespan()` runs `init_db()`, `ensure_ban_reason_column()` and the safe, repeatable `ensure_final_demo_data()` seed (demo users, IUB courses, materials, Contributions, Requests and study groups).
- **Migrations:** Alembic (`backend/alembic/`).

---

## 7. UI Design and Nielsen’s 10 Usability Heuristics

### 7.1 Route Map and Design System
- **Look:** warm stone (`#f5f4f0`) in light mode, carbon (`#0b0c0e`) in dark mode, forest green (`#0f5338`) accent, `Plus Jakarta Sans` for text and `JetBrains Mono` for course codes and counts.
- **Routes:** `/` (course catalogue), `/courses/:id` (course detail), `/about`, `/login`, `/register`, `/dashboard` (profile, sessions, own work), `/groups` (study groups), `/admin` (hub with moderation, users, security, activity and groups tabs), `/admin/courses`, `/admin/materials` and `/admin/moderation`. Admin pages use role guards.

### 7.2 Nielsen’s 10 Heuristics

| # | Heuristic | How PassDown does it |
|---|---|---|
| **1** | Visibility of system status | Live `Online` or `Offline` API badge, top loading bar, status badges (`Pending`, `Approved`, `Rejected`, `Open`, `Fulfilled`) and toast messages. |
| **2** | Match between system and real world | IUB words: Course Code, Department, Semester Offered, Past Papers, Study Groups. |
| **3** | User control and freedom | Breadcrumbs, removable filter chips with Clear all, edit or withdraw pending items (FR-09), revoke a single session, light and dark theme. |
| **4** | Consistency and standards | Shared CSS tokens on all 11 pages, one button style set, safe external links (`rel="noopener noreferrer"`). |
| **5** | Error prevention | Confirm window before deleting, URL and length checks in the browser and in Pydantic, submit buttons lock while saving, and the Admin cannot demote or ban themselves (`403`). |
| **6** | Recognition rather than recall | Visible department and level filters, material type pills, the `/` search hint, visible group permission checkboxes. |
| **7** | Flexibility and efficiency | Instant `?q=` search, keyboard shortcuts, grid or table view, bulk admin actions and CSV export. |
| **8** | Aesthetic and minimalist design | Clean layout with white space. Admin controls are hidden from Guests and Students. |
| **9** | Help users recover from errors | `extractErrorMessage()` turns `401`, `403`, `409`, `422` and `429` into plain sentences, with Retry and Sign In actions. |
| **10** | Help and documentation | Quick Help and Shortcuts window, About page, helpful empty states, inline form hints and live `/api/docs` (Swagger UI). |

---

## 8. Traceability

| FR | Use cases | DFD process | State diagram | Main code |
|---|---|---|---|---|
| FR-01 | UC-01, UC-07, UC-08 | 1.0 | C, D | `api/v1/auth.py`, `me.py`, `services/auth.py` |
| FR-02 | UC-02, UC-06, UC-08 | 1.0 | C, D | `core/security.py`, `services/session.py`, `dependencies/auth.py` |
| FR-03 | UC-03 | 2.0 | — | `api/v1/courses.py`, `services/course.py` |
| FR-04 | UC-15, UC-20 | 2.0, 5.0 | — | `api/v1/courses.py`, `repositories/course.py` |
| FR-05 | UC-04 | 2.0 | A | `contributions.py`, `core_materials.py` |
| FR-06 | UC-18 | 2.0 | — | `core_materials.py`, `schemas/common.py` |
| FR-07 | UC-09 | 3.0 | A | `services/contribution.py` |
| FR-08 | UC-16, UC-20 | 3.0 | A | `contributions.py`, `core/audit.py` |
| FR-09 | UC-10 | 3.0 | A | `services/contribution.py` |
| FR-10 | UC-11 | 4.0 | B | `api/v1/requests.py`, `schemas/request.py` |
| FR-11 | UC-05 | 4.0 | B | `requests.py` |
| FR-12 | UC-12, UC-13, UC-14, UC-17, UC-19 | 4.0, 5.0 | B, C | `requests.py`, `groups.py`, `admin.py`, `admin_ops.py` |