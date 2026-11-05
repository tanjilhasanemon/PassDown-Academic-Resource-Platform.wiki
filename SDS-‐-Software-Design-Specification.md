# PassDown — Software Design Specification (SDS)

**Final submission draft — Version 1.0**  
* **Course:** Software Engineering (`CSE 451`)  
* **Institution:** Independent University, Bangladesh (IUB)  
* **Project:** PassDown — Academic Resource-Sharing Platform  
* **Baseline Reference:** PassDown Software Requirements Specification (SRS v1.0)  

## Team Information

| Role | Full Name | Initials | Student ID | Assigned Functional Scope |
| :--- | :--- | :---: | :---: | :--- |
| **Member 1 (Team Lead)** | Tanjil Hasan Emon | `THE` | 2331024 | FR-01, FR-02, FR-03 (Auth, RBAC & Course Search) |
| **Member 2** | Tanjil Sarkar | `TS` | 2312026 | FR-04, FR-05, FR-06 (Course Admin & Core Materials) |
| **Member 3** | Md Jawad Abdullah | `MJA` | 2230325 | FR-07, FR-08, FR-09 (Contributions & Moderation) |
| **Member 4** | S M Mashraful Islam | `SMMI` | 2230836 | FR-10, FR-11, FR-12 (Resource Requests & Fulfillment) |

## 1. Introduction & Design Overview

### 1.1 Purpose
This Software Design Specification (SDS) translates the requirements baseline defined in the **PassDown SRS v1.0** into concrete architectural, behavioral, data-flow, relational, and user-interface models:
1. **Architectural Pattern Design:** Entity–Control–Boundary (ECB) 4-layer full-stack architecture.
2. **UML Use Case Model:** Actor permissions and system boundary mapping across `FR-01` through `FR-12`.
3. **Hierarchical Data Flow Diagrams (DFD Level 0, Level 1, and Level 2):** Process decomposition across the 4 functional subsystems and 5 PostgreSQL data stores.
4. **UML State Transition Diagrams:** Formal state machines and guard conditions for `Contribution` (`pending -> approved | rejected`) and `Request` (`open -> fulfilled`) entities.
5. **Entity-Relationship (ER) & Database Schema:** Relational tables, PK/FK constraints, and `409 Conflict` course deletion protection.
6. **UI Design & Jakob Nielsen's 10 Usability Heuristics:** Screen routing and usability compliance matrix (`NFR-06`, `NFR-07`).

## 2. Architectural Design — Entity–Control–Boundary (ECB) Pattern

```mermaid
flowchart TB
    subgraph Boundary["BOUNDARY LAYER (Presentation & HTTP Transport)"]
        UI["React 18 + TypeScript SPA<br/>(Public Views, AuthContext In-Memory JWT, Route Guards & 401 Interceptor)"]
        Routers["FastAPI Routers (/api/v1/*) + Pydantic v2 Schemas<br/>(HTTP Status Codes 200/201/401/403/404/409 & Input Validation)"]
        UI -->|"HTTPS JSON + Bearer JWT"| Routers
    end

    subgraph Control["CONTROL LAYER (Business Logic, RBAC Scopes & Ownership Rules)"]
        AuthSvc["Auth & Security Service<br/>(bcrypt Hashing, JWT Signing, SecurityScopes)"]
        CourseSvc["Course & Material Service<br/>(Course CRUD, 409 Dependency Check, Type Filtering)"]
        ContribReqSvc["Contribution & Request Service<br/>(Moderation State Machine, Service-Layer Ownership Checks)"]
    end

    subgraph Entity["ENTITY LAYER (Repositories, SQLAlchemy 2.0 ORM & PostgreSQL)"]
        Repos["Repositories (repositories/*.py)<br/>(Parameterized Queries, Search, Filters)"]
        Models["SQLAlchemy ORM Models & Supabase PostgreSQL<br/>(User, Course, CoreMaterial, Contribution, Request)"]
        Repos --> Models
    end

    Routers --> AuthSvc
    Routers --> CourseSvc
    Routers --> ContribReqSvc
    AuthSvc --> Repos
    CourseSvc --> Repos
    ContribReqSvc --> Repos
```

## 3. UML Use Case Diagram (`FR-01` to `FR-12`)

```mermaid
flowchart LR
    Guest(["Guest<br/>(Unauthenticated)"])
    Student(["Student<br/>(Authenticated)"])
    Admin(["Admin<br/>(Curator)"])

    subgraph PassDown["PassDown Academic Resource-Sharing Platform"]
        UC03(["FR-03: Browse & Search Courses (?search=)"])
        UC05(["FR-05: Browse & Filter Public Materials"])
        UC11(["FR-11: Browse Course Requests"])
        UC01a(["FR-01a: Register Student Account"])
        UC02(["FR-02: Log In & Receive Scoped JWT"])
        UC01b(["FR-01b: View Safe Profile (/auth/me)"])
        UC07(["FR-07: Submit Pending Contribution"])
        UC09(["FR-09: Edit / Withdraw Own Pending Contribution"])
        UC10(["FR-10: Submit Missing Material Request"])
        UC12(["FR-12: Fulfill / Delete Open Request"])
        UC04(["FR-04: Manage Courses (CRUD + 409 Check)"])
        UC06(["FR-06: Manage Core Materials (CRUD)"])
        UC08(["FR-08: Moderate Contributions (Approve/Reject)"])
    end

    Guest --> UC03
    Guest --> UC05
    Guest --> UC11
    Guest --> UC01a

    Student --> UC03
    Student --> UC05
    Student --> UC11
    Student --> UC02
    Student --> UC01b
    Student --> UC07
    Student --> UC09
    Student --> UC10
    Student --> UC12

    Admin --> UC02
    Admin --> UC01b
    Admin --> UC04
    Admin --> UC06
    Admin --> UC07
    Admin --> UC08
    Admin --> UC09
    Admin --> UC10
    Admin --> UC12
```

## 4. Data Flow Diagrams (DFD Level 0, Level 1, and Level 2)

### 4.1 DFD Level 0 (Context Diagram)

```mermaid
flowchart LR
    Guest["GUEST<br/>(Unauthenticated Visitor)"]
    Student["STUDENT<br/>(Registered User)"]
    Admin["ADMIN<br/>(Platform Curator)"]
    System(("0.0<br/>PassDown<br/>Academic Resource-Sharing<br/>Platform"))

    Guest -->|"Search/Filter Queries & Registration Data"| System
    System -->|"Public Courses, Core Materials, Approved Contributions & Requests"| Guest

    Student -->|"Login Credentials, Pending Contributions, Own Edits & Requests"| System
    System -->|"Signed JWT, Safe Profile (/me), Submission & Fulfillment Status"| Student

    Admin -->|"Course/Material CRUD, Approve/Reject Decisions & Request Fulfillment"| System
    System -->|"Pending Moderation Queue, Catalogue State & Audit Responses"| Admin
```

### 4.2 DFD Level 1 (System Decomposition into 4 Subsystems & 5 Data Stores)

```mermaid
flowchart LR
    Guest["Guest"]
    Student["Student"]
    Admin["Admin"]

    P1(("1.0<br/>Authentication &<br/>RBAC Session Mgmt<br/>(FR-01, FR-02)"))
    P2(("2.0<br/>Course & Core Material<br/>Catalogue Mgmt<br/>(FR-03..FR-06)"))
    P3(("3.0<br/>Contribution Submission<br/>& Moderation<br/>(FR-07..FR-09)"))
    P4(("4.0<br/>Resource Request &<br/>Fulfillment Workflow<br/>(FR-10..FR-12)"))

    D1[("D1: Users")]
    D2[("D2: Courses")]
    D3[("D3: CoreMaterials")]
    D4[("D4: Contributions")]
    D5[("D5: Requests")]

    Guest -->|"Register"| P1
    Guest -->|"Browse / Search / Filter"| P2
    Guest -->|"Browse Requests"| P4

    Student -->|"Login / GET /me"| P1
    Student -->|"Submit / Edit / Withdraw Pending"| P3
    Student -->|"Submit / Fulfill Own Request"| P4

    Admin -->|"Course & Core Material CRUD"| P2
    Admin -->|"Approve / Reject Pending"| P3
    Admin -->|"Fulfill / Delete Request"| P4

    P1 <-->|"Password Hash & Role"| D1
    P2 <-->|"Course Metadata"| D2
    P2 <-->|"Curated Links"| D3
    P2 -->|"Read Approved Only"| D4
    P3 <-->|"Pending / Approved / Rejected"| D4
    P4 <-->|"Open / Fulfilled Requests"| D5
```

### 4.3 DFD Level 2 (Contribution Moderation & Request Fulfillment Processes)

```mermaid
flowchart LR
    subgraph Process3["Process 3.0 Decomposition: Contribution Lifecycle (FR-07, FR-08, FR-09)"]
        P31(("3.1 Validate &<br/>Create Pending<br/>(FR-07)"))
        P32(("3.2 Owner Edit /<br/>Withdraw Pending<br/>(FR-09)"))
        P33(("3.3 Admin Queue &<br/>Approve/Reject<br/>(FR-08)"))
        D4[("D4: Contributions")]

        P31 -->|"Insert status=pending"| D4
        P32 <-->|"Verify owner & status==pending"| D4
        P33 <-->|"Transition pending -> approved/rejected"| D4
    end

    subgraph Process4["Process 4.0 Decomposition: Request Lifecycle (FR-10, FR-11, FR-12)"]
        P41(("4.1 Validate &<br/>Create Open Request<br/>(FR-10)"))
        P42(("4.2 Public Course<br/>Request Query<br/>(FR-11)"))
        P43(("4.3 Owner/Admin<br/>Fulfill or Delete<br/>(FR-12)"))
        D5[("D5: Requests")]

        P41 -->|"Insert status=open"| D5
        D5 -->|"Read open & fulfilled"| P42
        P43 <-->|"Verify Owner/Admin -> fulfilled"| D5
    end
```

## 5. Behavioral Design — State Transition Diagrams

### 5.1 State Diagram A: `Contribution` Entity Lifecycle (`FR-07`, `FR-08`, `FR-09`)

```mermaid
stateDiagram-v2
    [*] --> pending : POST /courses/{id}/contributions [scope: contributions:write]
    
    state pending {
        [*] --> Hidden_From_Public
        Hidden_From_Public : Public Visibility = HIDDEN
        Hidden_From_Public : Owner Edit/Delete = ALLOWED
    }

    pending --> pending : PUT /contributions/{id} [is_owner && status == pending]
    pending --> Deleted : DELETE /contributions/{id} [is_owner || role == admin]
    pending --> approved : PATCH /contributions/{id}/approve [scope: contributions:moderate]
    pending --> rejected : PATCH /contributions/{id}/reject [scope: contributions:moderate]

    state approved {
        [*] --> Publicly_Visible
        Publicly_Visible : Public Visibility = VISIBLE (FR-05)
        Publicly_Visible : Student Edits = LOCKED (400/409)
    }

    state rejected {
        [*] --> Permanently_Hidden
        Permanently_Hidden : Public Visibility = HIDDEN
        Permanently_Hidden : Student Edits = LOCKED (400/409)
    }

    approved --> Deleted : DELETE /contributions/{id} [Admin policy only]
    rejected --> Deleted : DELETE /contributions/{id} [Admin policy only]
    Deleted --> [*]
```

### 5.2 State Diagram B: `Request` Entity Lifecycle (`FR-10`, `FR-11`, `FR-12`)

```mermaid
stateDiagram-v2
    [*] --> open : POST /courses/{id}/requests [scope: requests:write]

    state open {
        [*] --> Open_Public
        Open_Public : Public Visibility = VISIBLE (FR-11)
        Open_Public : Status Badge = OPEN
    }

    open --> fulfilled : PATCH /requests/{id}/fulfill [is_owner || role == admin]
    open --> Deleted : DELETE /requests/{id} [is_owner || role == admin]

    state fulfilled {
        [*] --> Fulfilled_Public
        Fulfilled_Public : Public Visibility = VISIBLE (FR-11)
        Fulfilled_Public : Status Badge = FULFILLED
    }

    fulfilled --> fulfilled : Repeated PATCH /fulfill [Idempotent / 409 Conflict; never reopens]
    fulfilled --> Deleted : DELETE /requests/{id} [is_owner || role == admin]
    Deleted --> [*]
```

## 6. Relational Database Schema & ER Diagram (SRS §3.3.3)

```mermaid
erDiagram
    USERS ||--o{ CONTRIBUTIONS : "submits (submitted_by)"
    USERS ||--o{ REQUESTS : "submits (submitted_by)"
    COURSES ||--o{ CORE_MATERIALS : "contains (409 on delete)"
    COURSES ||--o{ CONTRIBUTIONS : "receives (409 on delete)"
    COURSES ||--o{ REQUESTS : "tracks (409 on delete)"

    USERS {
        int id PK
        string name
        string email UK
        string password_hash
        enum role "student | admin"
        datetime created_at
    }
    COURSES {
        int id PK
        string code UK
        string title
        string department
        string semester_offered
        datetime created_at
    }
    CORE_MATERIALS {
        int id PK
        int course_id FK
        string title
        enum type "slides | notes | past_paper | book | other"
        string url "HTTPS validated"
        text description
        datetime created_at
    }
    CONTRIBUTIONS {
        int id PK
        int course_id FK
        int submitted_by FK
        string title
        enum type "slides | notes | past_paper | book | other"
        string url "HTTPS validated"
        text description
        enum status "pending | approved | rejected"
        datetime created_at
    }
    REQUESTS {
        int id PK
        int course_id FK
        int submitted_by FK
        text description "Non-empty trimmed"
        enum status "open | fulfilled"
        datetime created_at
    }
```

## 7. UI Design & Jakob Nielsen's 10 Usability Heuristics Evaluation

| # | Nielsen Usability Heuristic | Concrete UI Implementation in PassDown (`NFR-06` & `NFR-07`) |
| :--- | :--- | :--- |
| **1** | **Visibility of System Status** | Skeleton loading states, status pills (`Pending`, `Approved`, `Open`, `Fulfilled`), and active role indicator in the navbar. |
| **2** | **Match Between System and the Real World** | Uses academic terms (`Course Code`, `Semester Offered`, `Past Papers`, `Lecture Slides`) familiar to IUB students. |
| **3** | **User Control and Freedom** | Students can edit or withdraw their own `pending` Contributions (`FR-09`) and clear search/type filters in one click. |
| **4** | **Consistency and Standards** | Uniform Tailwind button styles, status colors, and external link indicators (`rel="noopener noreferrer"`). |
| **5** | **Error Prevention** | Client/server validation for `https://` URLs, disabled buttons during submission, and confirmation modals before deletion. |
| **6** | **Recognition Rather Than Recall** | Segmented filter bar and dropdowns for allowed material types (`slides`, `notes`, `past_paper`, `book`, `other`). |
| **7** | **Flexibility and Efficiency of Use** | Instant `?search=` filtering by course code or title and single-click Admin moderation queue actions (`FR-08`). |
| **8** | **Aesthetic and Minimalist Design** | Role-guarded UI hides Admin-only CRUD controls from Guests and Students (`SRS §3.3.1`). |
| **9** | **Help Users Recognize, Diagnose, and Recover from Errors** | Clear, actionable error banners for `401` (expired session), `409` (course has dependencies / duplicate email), and `422` validation errors. |
| **10** | **Help and Documentation** | Clear empty-state guidance when no materials match a selected filter (`FR-05`) and inline form tooltips. |
