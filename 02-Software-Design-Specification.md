# Section 2: Software Design Specification (SDS)

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 2.1 UML Use Case Diagram

```mermaid
flowchart LR
    Guest(["Guest"])
    Student(["Student"])
    Admin(["Admin"])

    subgraph PassDown["PassDown Academic Resource-Sharing Platform"]
        UC01(["UC-01: Register Student Account"])
        UC02(["UC-02: Login, Refresh & Logout"])
        UC03(["UC-03: Browse & Search Courses (?q=)"])
        UC04(["UC-04: Manage Courses (CRUD)"])
        UC05(["UC-05: Browse & Filter Public Materials"])
        UC06(["UC-06: Manage Core Materials (CRUD)"])
        UC07(["UC-07: Submit Pending Contribution"])
        UC08(["UC-08: Moderate Contributions (Approve/Reject)"])
        UC09(["UC-09: Edit / Withdraw Own Pending Contribution"])
        UC10(["UC-10: Post Resource Request"])
        UC11(["UC-11: Browse Course Requests"])
        UC12(["UC-12: Fulfill / Delete Request"])
        UC13(["UC-13: Collaborate in Study Groups (RBAC)"])
        UC14(["UC-14: Admin User Management & Audit Hub"])
    end

    Guest --> UC01 & UC03 & UC05 & UC11
    Student --> UC02 & UC03 & UC05 & UC07 & UC09 & UC10 & UC11 & UC12 & UC13
    Admin --> UC02 & UC03 & UC04 & UC05 & UC06 & UC07 & UC08 & UC09 & UC10 & UC11 & UC12 & UC13 & UC14
```

## 2.2 Use Case Narratives (All Core Use Cases)

| Use Case ID & Name | Primary Actor(s) | Preconditions | Main Success Scenario | Exception / Alternate Flows |
| :--- | :--- | :--- | :--- | :--- |
| **UC-01: Register Student Account** | Guest | Visitor is on `/register` with unique email. | User enters name, email, and password (>=8 chars). Backend hashes password with Argon2id + pepper, assigns `role=student`, persists `AppUser`, and returns `201 Created` without `password_hash`. | Duplicate email returns `409 Conflict`; invalid email or short password returns `422 Unprocessable Entity`. |
| **UC-02: Login, Refresh & Logout** | Student, Admin | Account exists and is active (not banned or locked). | User submits OAuth2 form to `POST /api/v1/auth/login`. Backend verifies Argon2id hash, creates `UserSession`, and returns 15-min access JWT + 7-day refresh token. `POST /auth/refresh` rotates the token and revokes the old one; `POST /auth/logout` revokes the session (`204`). | Wrong credentials increment `failed_attempts` (lockout after 5 tries) and return `401`; stale/revoked refresh token returns `401`. |
| **UC-03: Browse & Search Courses** | Guest, Student, Admin | None (public read). | User opens `/`, searches via `?q=`, filters by department or course level (`100`–`400`), or clicks a course card (`GET /api/v1/courses/{id}`). | Empty search returns `200` with `items: []`; nonexistent course ID returns `404`. |
| **UC-04: Manage Courses** | Admin | Authenticated with `courses:write` scope. | Admin creates (`POST`), updates (`PUT`), or deletes (`DELETE`) a course in `/admin/courses`; action is recorded in `AuditLog`. | Non-admin receives `403`; duplicate course code returns `409`. |
| **UC-05: Browse & Filter Materials** | Guest, Student, Admin | Valid course ID. | User views Core Materials and `approved` Contributions on `/courses/{id}` and filters by `type` (`slides`, `notes`, `past_paper`, `book`, `other`). | Pending/rejected contributions are strictly filtered out; empty matches display an empty state. |
| **UC-06: Manage Core Materials** | Admin | Authenticated with `materials:write` scope. | Admin adds, edits, or deletes curated HTTP(S) material links for a course (`POST /courses/{id}/core-materials`, `PUT/DELETE /core-materials/{id}`). | Non-HTTP(S) URL (e.g., `javascript:`) returns `422`; Student/Guest receives `403`/`401`. |
| **UC-07: Submit Contribution** | Student, Admin | Authenticated with `contributions:write`. | User submits title, type, HTTPS URL, and description to `POST /courses/{id}/contributions`. Saved with forced `status=pending` and audit log entry. | Unauthenticated caller gets `401`; malformed URL gets `422`. |
| **UC-08: Moderate Contributions** | Admin | Authenticated with `contributions:moderate`. | Admin reviews pending items (`GET /api/v1/contributions?status=pending`) and calls `PATCH /api/v1/contributions/{id}/status` with `approved` or `rejected`. | Student caller receives `403`; approved items become public immediately while rejected items remain hidden. |
| **UC-09: Edit / Withdraw Pending Contribution** | Student (Owner), Admin | Contribution exists; Student must be owner and status must be `pending`. | Owner updates metadata (`PUT /contributions/{id}`) or deletes it (`DELETE /contributions/{id}`). | Non-owner receives `403`; editing an already-approved/rejected item is blocked. |
| **UC-10 & UC-11: Post & Browse Requests** | Student (Post), All (Browse) | Authenticated with `requests:write` to post. | Student posts a request (`title` 5–200 chars + `description`) with status `open`; all visitors browse requests on the course detail page or `/requests`. | Blank or <5-char title returns `422`; Guest posting returns `401`. |
| **UC-12: Fulfill / Delete Request** | Owner, Admin | Open request exists. | Request author or Admin marks request `fulfilled` (`PATCH /requests/{id}/fulfill`) or deletes it (`DELETE /requests/{id}`). | Another Student receives `403 Forbidden`. |
| **UC-13: Study Groups Collaboration** | Student, Admin | Authenticated user. | Owner creates a course-linked group (`/api/v1/groups`), adds members with granular flags (`can_create`, `can_edit`, `can_assign`), and manages shared study resources. | Non-owner cannot rename/delete group (`403`); members without `can_create` cannot post resources (`403`). |
| **UC-14: Admin User & Audit Hub** | Admin | Authenticated with `users:manage` / `stats:read`. | Admin searches/bans/unbans users, changes roles, revokes user sessions, exports CSV audit logs, and views platform security telemetry. | Admin cannot demote themselves (`403`) or ban another Admin (`403`). |

## 2.3 Data Flow Diagrams (DFD Level 0 & Level 1)

### DFD Level 0 (Context Diagram)
```mermaid
flowchart LR
    Guest["Guest"]
    Student["Student"]
    Admin["Admin"]
    Sys(("0.0<br/>PassDown<br/>Academic Resource<br/>Platform"))

    Guest -->|"Search (?q=), Filter, Register"| Sys
    Sys -->|"Public Courses, Core Materials, Approved Contributions & Requests"| Guest

    Student -->|"Login, Contributions, Requests, Study Groups"| Sys
    Sys -->|"JWT + Refresh Token, Dashboard, Group Boards"| Student

    Admin -->|"Course/Material CRUD, Moderation, User & Audit Actions"| Sys
    Sys -->|"Moderation Queue, Analytics, CSV Audit Exports"| Admin
```

### DFD Level 1 (Subsystem & Data Store Decomposition)
```mermaid
flowchart LR
    P1(("1.0 Auth &<br/>Session RBAC"))
    P2(("2.0 Course &<br/>Core Materials"))
    P3(("3.0 Contribution<br/>Moderation"))
    P4(("4.0 Requests &<br/>Study Groups"))
    P5(("5.0 Admin Ops<br/>& Audit Hub"))

    D1[("D1: app_user & user_session")]
    D2[("D2: course & core_material")]
    D3[("D3: contribution")]
    D4[("D4: request & study_group")]
    D5[("D5: audit_log")]

    P1 <--> D1
    P2 <--> D2
    P3 <--> D3
    P4 <--> D4
    P1 & P2 & P3 & P5 --> D5
    P5 <--> D1 & D3 & D4
```

## 2.4 UML State Transition Diagrams

### Contribution Lifecycle State Diagram
```mermaid
stateDiagram-v2
    [*] --> pending : POST /api/v1/courses/{id}/contributions
    pending --> pending : PUT /api/v1/contributions/{id} [owner only]
    pending --> approved : PATCH /api/v1/contributions/{id}/status {approved} [Admin]
    pending --> rejected : PATCH /api/v1/contributions/{id}/status {rejected} [Admin]
    pending --> Deleted : DELETE /api/v1/contributions/{id} [owner or Admin]
    approved --> Deleted : DELETE /api/v1/contributions/{id} [Admin]
    rejected --> Deleted : DELETE /api/v1/contributions/{id} [Admin]
    Deleted --> [*]
```

### Request Lifecycle State Diagram
```mermaid
stateDiagram-v2
    [*] --> open : POST /api/v1/courses/{id}/requests
    open --> fulfilled : PATCH /api/v1/requests/{id}/fulfill [owner or Admin]
    open --> Deleted : DELETE /api/v1/requests/{id} [owner or Admin]
    fulfilled --> Deleted : DELETE /api/v1/requests/{id} [owner or Admin]
    Deleted --> [*]
```

## 2.5 Relational Database Schema (ER Diagram)

```mermaid
erDiagram
    APP_USER ||--o{ USER_SESSION : "holds"
    APP_USER ||--o{ CONTRIBUTION : "authors"
    APP_USER ||--o{ MATERIAL_REQUEST : "posts"
    APP_USER ||--o{ STUDY_GROUP : "owns"
    APP_USER ||--o{ STUDY_GROUP_MEMBER : "joins"
    COURSE ||--o{ CORE_MATERIAL : "contains"
    COURSE ||--o{ CONTRIBUTION : "receives"
    COURSE ||--o{ MATERIAL_REQUEST : "tracks"
    STUDY_GROUP ||--o{ STUDY_GROUP_MEMBER : "has"
    STUDY_GROUP ||--o{ STUDY_GROUP_RESOURCE : "shares"
    APP_USER ||--o{ AUDIT_LOG : "triggers"
```
