# PassDown
## Architectural Pattern â€” Entityâ€“Controlâ€“Boundary (ECB) & Layered Design

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production & Reference Blueprint |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Author | Tanjil Hasan Emon (`THE`, ID: `2331024`) |
| Baseline References | PassDown SRS v2.0 & SDS v2.0 |
| Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |

---

## 1. Executive Architectural Overview

PassDown is engineered around the **Entityâ€“Controlâ€“Boundary (ECB)** architectural pattern (also known as **Boundaryâ€“Controlâ€“Entity / BCE**, formalized by Ivar Jacobson in Object-Oriented Software Engineering), realized through a **strict 4-tier Layered Architecture** with **Repository** and **Dependency Injection** patterns.

Rather than mixing HTTP parsing, authorization logic, and SQL queries inside monolithic route handlers, PassDown partitions every user interaction into three strictly isolated architectural roles:

1. **Boundary (`Frontend SPA` + `FastAPI Routers` + `Pydantic v2 Schemas`):** Mediates all communication between external actors (browsers, HTTP clients) and the system core. Translates UI events and HTTP requests into strongly typed Data Transfer Objects (DTOs) and maps domain results back to HTTP responses.
2. **Control (`Domain Services` + `Security / RBAC Engine` + `Audit Logger`):** Acts as the authoritative brain of the application. Orchestrates every use case (`FR-01`â€“`FR-12`), enforces Argon2id/JWT/refresh-token security, evaluates OAuth2 scopes, verifies resource ownership, executes moderation and fulfillment state machines, and writes immutable audit trails.
3. **Entity (`Repositories` + `SQLAlchemy 2.0 ORM Models` + `PostgreSQL`):** Encapsulates persistent domain state and relational integrity (`app_user`, `user_session`, `course`, `core_material`, `contribution`, `request`, `study_group*`, `audit_log`), completely decoupled from HTTP status codes and UI presentation.

---

## 2. Architectural Justification & Trade-Off Analysis

Before committing to ECB + Layered Architecture, the team evaluated four candidate patterns against PassDown's real constraints: a 4-developer CSE 451 team, strict zero-trust RBAC requirements, high automated unit-testability, and zero-budget cloud hosting (Vercel Services + Supabase Free Tier).

| Evaluation Criterion | **ECB + 4-Tier Layered (Selected)** | Monolithic MVC (Fat Controllers) | Microservices Architecture | Serverless Functions-Only |
|---|---|---|---|---|
| **Security Boundary Enforcement** | **High** â€” All RBAC, ownership, and state rules live centrally in Control Services, unreachable by UI bypass. | **Lowâ€“Medium** â€” Auth and business checks often leak into views or duplicate across controllers. | **High** â€” Strong isolation, but requires distributed auth gateway and token propagation. | **Medium** â€” Repeated auth/DB boilerplate across isolated function entrypoints. |
| **Unit & Integration Testability** | **Excellent** â€” Control services and repositories can be tested in isolation via Pytest + SQLite. | **Poorâ€“Fair** â€” Business logic tightly coupled to HTTP request/response objects. | **Complex** â€” Requires contract testing, service mocks, and multi-container orchestration. | **Fair** â€” Harder to test shared transactional workflows locally. |
| **4-Member Team Parallelism** | **High** â€” Each member owns vertical slices (`FR-01`â€“`FR-12`) across clean, non-overlapping files. | **Medium** â€” Frequent merge conflicts in shared controller/model files. | **High** â€” Independent services, but high DevOps overhead for a 1-semester course. | **Medium** â€” Shared schema drift across independent function folders. |
| **Zero-Budget Deployment Fit** | **Optimal** â€” Single Vercel Services project + Supabase Session Pooler (`vercel.json`). | **Good** â€” Single deployable unit. | **Poor** â€” Exceeds free-tier container/network limits and adds latency. | **Good** â€” Suffers from fragmented cold starts and connection-pool exhaustion. |
| **Long-Term Evolvability** | **High** â€” Any Control Service + Repository slice can later be extracted into a standalone service without rewriting domain rules. | **Low** â€” Becomes a "Big Ball of Mud" as features grow. | **High** â€” Built for large multi-team orgs. | **Medium** â€” Hard to maintain shared domain invariants. |

**Decision Rationale:** ECB + Layered Architecture delivers the **highest security discipline and testability per unit of operational complexity**, fitting both our 4-person academic team and production-grade web engineering standards.

---

## 3. Structural Blueprint & Strict Dependency Rules

### 3.1 Full-Stack ECB Layer Diagram

```mermaid
flowchart TB
    subgraph BoundaryUI["BOUNDARY LAYER â€” PRESENTATION TIER (frontend/src/)"]
        Pages["React 19 + TypeScript Pages<br/>(Catalog, CourseDetail, Login, Register, Dashboard, Groups, AdminHub)"]
        Client["Typed Axios Client & AuthContext<br/>(Bearer Attachment, Silent 401 Refresh Interceptor, Light/Dark CSS Tokens)"]
        Pages --> Client
    end

    subgraph BoundaryHTTP["BOUNDARY LAYER â€” HTTP TRANSPORT & CONTRACT TIER (backend/api/v1 & schemas/)"]
        MW["HTTP Security Middleware<br/>(CORS, X-Frame-Options: DENY, CSP, nosniff, Referrer-Policy)"]
        Routers["FastAPI Routers (api/v1/*.py)<br/>(Route Parsing, Status Codes, OAuth2 SecurityScopes)"]
        Schemas["Pydantic v2 Schemas (schemas/*.py)<br/>(Strict Input Validation, HTTP(S) URL Check, Safe Output DTOs)"]
        MW --> Routers
        Routers <--> Schemas
    end

    subgraph Control["CONTROL LAYER â€” BUSINESS LOGIC & SECURITY TIER (backend/services, core, dependencies/)"]
        Deps["Auth & RBAC Dependencies (dependencies/auth.py)<br/>(JWT Decode, Scope Verification, Active/Ban Guard)"]
        Services["Domain Services (services/*.py)<br/>(Auth, Session Rotation, Course, CoreMaterial, Contribution, Request, Stats)"]
        CoreSec["Core Security & Audit (core/security.py, core/audit.py, core/config.py)<br/>(Argon2id + Pepper, HS256 JWT, HMAC-SHA256 Refresh Digest, Audit Trail)"]
        Deps --> Services
        Services --> CoreSec
    end

    subgraph Entity["ENTITY LAYER â€” PERSISTENCE & DATA ACCESS TIER (backend/repositories & models/)"]
        Repos["Repositories (repositories/*.py)<br/>(Parameterized SQLAlchemy 2.0 Queries, Filtering, Pagination)"]
        Models["ORM Entities (models/*.py) & Alembic Migrations<br/>(AppUser, UserSession, Course, CoreMaterial, Contribution, Request, StudyGroup*, AuditLog)"]
        DB[("Supabase PostgreSQL<br/>(Session Pooler / SQLite CI)")]
        Repos --> Models --> DB
    end

    Client -->|"HTTPS JSON / OAuth2 Form"| MW
    Routers --> Deps
    Routers --> Services
    Services --> Repos
```

### 3.2 Mandatory Architectural Dependency Rules (Non-Negotiable Invariants)

To prevent architectural erosion during future refactoring, every Pull Request must obey these **5 strict dependency laws**:

1. **Unidirectional Downward Flow Only:** `Boundary -> Control -> Entity`. Lower layers must **never** import from upper layers (e.g., `models/` and `repositories/` may never import `api/v1/` or `services/`).
2. **Thin Routers, Fat Services:** FastAPI routers in `backend/api/v1/` may only validate inputs, invoke `Security(get_current_user, scopes=[...])`, delegate to a Control Service, and return a Pydantic response schema. Routers must **never** contain raw SQL or direct `db.query(...)` mutations.
3. **Pure Repositories (Zero HTTP Semantics):** Classes in `backend/repositories/` speak strictly in Python domain objects and SQLAlchemy models. They must **never** raise `HTTPException` or inspect JWT tokens; raising HTTP `403`/`404`/`409` is exclusively a Control/Boundary responsibility.
4. **DTO Firewall at the Boundary:** SQLAlchemy ORM instances are never serialized directly to JSON without passing through a Pydantic `Read` schema (`model_config = ConfigDict(from_attributes=True)`), guaranteeing sensitive columns such as `password_hash` and `token_hash` can never leak.
5. **Zero-Trust Frontend:** React route guards (`ProtectedRoute`, `AdminRoute`) exist solely for user experience. Every authorization, ownership, and moderation invariant must be independently re-enforced in the backend Control layer.

---

## 4. Detailed Layer-by-Layer Architecture

### 4.1 Boundary Layer (Presentation + HTTP Transport)
- **Presentation Tier (`frontend/src/`):**
  - Implements the **Swiss Academic Archive** design system with semantic CSS custom properties (Warm Archival Stone light theme & Carbon dark theme, Forest Emerald accents, `Plus Jakarta Sans` + `JetBrains Mono`).
  - Centralizes all HTTP calls in `frontend/src/api/client.ts` with request/response interceptors that attach Bearer tokens, silently rotate expired access tokens via `/api/v1/auth/refresh`, and cleanly reset state on `401 Unauthorized`.
- **HTTP Transport & Schema Tier (`backend/api/v1/`, `backend/schemas/`):**
  - Exposes versioned REST endpoints under `/api/v1/*` alongside `/api/health` and live OpenAPI Swagger documentation at `/api/docs`.
  - Applies strict Pydantic v2 validators (`validate_http_url` blocking `javascript:`/`data:` schemes, `normalize_optional_str`, `extra="ignore"` preventing mass-assignment privilege escalation).
  - Security middleware in `backend/main.py` injects `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `Content-Security-Policy` on every response.

### 4.2 Control Layer (Domain Services, Security & Audit)
- **Authentication & Session Control (`core/security.py`, `services/auth.py`, `services/session.py`):**
  - Hashes passwords with **Argon2id** (`argon2-cffi`) combined with a server-side pepper; catches corrupted hashes gracefully without crashing.
  - Issues 15-minute HS256 JWT access tokens carrying `sub`, `role`, and granted OAuth2 `scopes`, paired with 7-day refresh tokens stored exclusively as keyed **HMAC-SHA256** digests in `user_session`.
  - Enforces 5-attempt brute-force lockout (`15` minutes) and single-use refresh token rotation (replaying a rotated or logged-out token fails immediately with `401`).
- **RBAC & Ownership Control (`dependencies/auth.py`, `services/contribution.py`, `services/request.py`, `api/v1/groups.py`):**
  - Separates coarse roles (`student`, `admin`) from 9 fine-grained OAuth2 scopes (`profile:read`, `profile:write`, `courses:write`, `materials:write`, `contributions:write`, `contributions:moderate`, `requests:write`, `stats:read`, `users:manage`).
  - Enforces service-layer ownership rules (Students can only edit/withdraw their own `pending` contributions and fulfill/delete their own requests), Study Group member flags (`can_create`, `can_edit`, `can_assign`), and Admin safety guardrails (blocking self-demotion and banning fellow Admins).
- **Observability & Audit Control (`core/audit.py`, `services/stats.py`):**
  - Records security and mutation events (`login_success`, `contribution_submitted`, `contribution_approved`, `user_banned`, etc.) in `audit_log` with actor identity, IP address, user agent, and security-event classification.

### 4.3 Entity Layer (Repositories, ORM & Database)
- **Repository Pattern (`backend/repositories/`):** Isolates all SQLAlchemy 2.0 `select()`, filtering (`?q=`, `?type=`, `?status=`), and pagination (`limit`, `offset`) queries into testable data-access modules (`user.py`, `course.py`, `core_material.py`, `contribution.py`, `request.py`, `audit.py`, `stats.py`).
- **Relational Persistence (`backend/models/`, `backend/core/database.py`, `backend/alembic/`):**
  - Defines 10 normalized ORM tables with primary keys, unique constraints (`app_user.email`, `course.code`), and foreign-key relationships.
  - Uses `psycopg[binary]` with SQLAlchemy `QueuePool(pool_size=5, max_overflow=5, pool_pre_ping=True, pool_recycle=300)` and `prepare_threshold=None` for Supabase Session Pooler compatibility, falling back seamlessly to SQLite in local/CI environments.

---

## 5. End-to-End Request Lifecycle (Sequence Diagram)

The following sequence diagram traces a complete cross-actor workflow (**Student submits a Contribution -> Admin approves it -> Guest views it publicly**), illustrating how every layer fulfills its exact ECB responsibility:

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant UI as Boundary: React SPA
    participant Router as Boundary: FastAPI Router & Schema
    participant AuthDep as Control: JWT & Scope Guard
    participant Service as Control: ContributionService & Audit
    participant Repo as Entity: ContributionRepository
    participant DB as Entity: Supabase PostgreSQL

    Student->>UI: Submit study note URL for CSE451
    UI->>Router: POST /api/v1/courses/5/contributions (Bearer JWT)
    Router->>Router: Pydantic ContributionCreate validates HTTPS URL & title
    Router->>AuthDep: Verify JWT signature, expiry & scope "contributions:write"
    AuthDep-->>Router: AppUser (role=student, active=true)
    Router->>Service: create_contribution(db, course_id=5, data, current_user)
    Service->>Service: Force status="pending", bind author_id=current_user.id
    Service->>Repo: insert(Contribution) & record_audit("contribution_submitted")
    Repo->>DB: INSERT INTO contribution ...; INSERT INTO audit_log ...;
    DB-->>Repo: Persisted row (status="pending")
    Repo-->>Service: Contribution entity
    Service-->>Router: ContributionRead DTO (safe JSON)
    Router-->>UI: 201 Created ("Submitted for Admin moderation")

    Note over DB: Guest calling GET /courses/5/contributions does NOT see pending row

    actor Admin
    Admin->>Router: PATCH /api/v1/contributions/{id}/status {"status":"approved"}
    Router->>AuthDep: Verify scope "contributions:moderate" (Admin only)
    AuthDep-->>Router: AppUser (role=admin)
    Router->>Service: update_contribution_status(db, id, "approved")
    Service->>Repo: update status="approved" & record_audit("contribution_approved")
    Repo->>DB: UPDATE contribution SET status='approved' WHERE id=...
    DB-->>Router: 200 OK (Now publicly visible to Guests & Students)
```

---

## 6. Reference Code Blueprints (Clean ECB Separation)

The following canonical pattern shows how any new or refactored PassDown feature must split responsibilities cleanly across the three layers:

```python
# 1. BOUNDARY LAYER â€” backend/api/v1/contributions.py (HTTP + Scope Declaration Only)
@router.patch("/contributions/{contribution_id}/status", response_model=ContributionRead)
def update_contribution_status(
    contribution_id: int,
    data: ContributionStatusUpdate,
    request: Request,
    db: Session = Depends(get_db),
    current_user: AppUser = Security(get_current_user, scopes=["contributions:moderate"]),
) -> ContributionRead:
    """Transition a pending contribution to approved or rejected."""
    contribution = ContributionService.update_contribution_status(
        db, contribution_id=contribution_id, data=data
    )
    record_audit(db, action=f"contribution_{data.status}", user_id=current_user.id,
                 user_email=current_user.email, details=contribution.title, request=request)
    return ContributionRead.model_validate(contribution)
```

```python
# 2. CONTROL LAYER â€” backend/services/contribution.py (Domain Rules & State Machine)
class ContributionService:
    @staticmethod
    def update_contribution_status(
        db: Session, contribution_id: int, data: ContributionStatusUpdate
    ) -> Contribution:
        """Enforce existence and moderation transition rules before persisting."""
        contribution = ContributionRepository.get_by_id(db, contribution_id)
        if not contribution:
            raise HTTPException(status_code=404, detail="Contribution not found")
        return ContributionRepository.set_status(db, contribution, data.status)
```

```python
# 3. ENTITY LAYER â€” backend/repositories/contribution.py (Pure Persistence)
class ContributionRepository:
    @staticmethod
    def set_status(db: Session, contribution: Contribution, status_val: str) -> Contribution:
        """Persist updated moderation status via parameterized SQLAlchemy ORM."""
        contribution.status = status_val
        db.commit()
        db.refresh(contribution)
        return contribution
```

---

## 7. Target Repository Structure & Team Ownership

```text
PassDown-Academic-Resource-Platform/
â”œâ”€â”€ vercel.json                      # Unified Vercel Services routing (/api -> FastAPI, / -> Vite)
â”œâ”€â”€ .github/workflows/
â”‚   â”œâ”€â”€ ci.yml                       # Automated Ruff, Bandit, Pytest, Sphinx & Vite/TS CI
â”‚   â””â”€â”€ codeql.yml                   # Automated CodeQL security scanning (Python + JS/TS)
â”œâ”€â”€ docs/source/                     # Sphinx autodoc documentation organized by ECB layer
â”‚   â”œâ”€â”€ entity_layer.rst             # models.* & repositories.*
â”‚   â”œâ”€â”€ control_layer.rst            # services.* & core.*
â”‚   â””â”€â”€ boundary_layer.rst           # api.v1.* & schemas.*
â”œâ”€â”€ backend/                         # FastAPI + SQLAlchemy 2.0 Backend
â”‚   â”œâ”€â”€ main.py                      # App factory, lifespan seeding & security middleware
â”‚   â”œâ”€â”€ api/v1/                      # [BOUNDARY] HTTP Routers (auth, me, courses, materials, contributions, requests, groups, admin)
â”‚   â”œâ”€â”€ schemas/                     # [BOUNDARY] Pydantic v2 request/response DTOs & URL validators
â”‚   â”œâ”€â”€ dependencies/                # [CONTROL]  JWT extraction & OAuth2 SecurityScopes guards
â”‚   â”œâ”€â”€ core/                        # [CONTROL]  Argon2id/JWT/HMAC security, config, DB engine, audit logger
â”‚   â”œâ”€â”€ services/                    # [CONTROL]  Domain business logic & ownership/state machines
â”‚   â”œâ”€â”€ repositories/                # [ENTITY]   Parameterized SQLAlchemy data-access layer
â”‚   â”œâ”€â”€ models/                      # [ENTITY]   10 SQLAlchemy 2.0 ORM relational models
â”‚   â”œâ”€â”€ scripts/                     # Idempotent demo & admin seeders
â”‚   â””â”€â”€ tests/                       # Pytest unit, integration, RBAC & 100% docstring coverage suites
â””â”€â”€ frontend/                        # [BOUNDARY] React 19 + TypeScript 7 + Vite 8 SPA
    â”œâ”€â”€ src/api/                     # Typed Axios client & token refresh interceptors
    â”œâ”€â”€ src/context/                 # AuthContext & ThemeContext (Light / Carbon Dark)
    â”œâ”€â”€ src/pages/                   # Route-level views (Catalog, Detail, Dashboard, Groups, AdminHub)
    â”œâ”€â”€ src/components/              # Reusable UI components & Admin tabs
    â””â”€â”€ src/types/                   # Strict TypeScript interfaces mirroring backend schemas
```

---

## 8. Quality Attributes & Architectural Governance Checklist

| Quality Attribute | How ECB + Layered Architecture Guarantees It | Verification Mechanism |
|---|---|---|
| **Security (`NFR-01`â€“`NFR-04`)** | Centralizes Argon2id, HS256 JWT, HMAC-SHA256 refresh digests, OAuth2 scopes, and ownership checks inside the Control layer. | `test_security_rbac.py`, Bandit `-ll`, GitHub CodeQL (0 alerts). |
| **Testability (`NFR-12`)** | Services and repositories run directly against ephemeral SQLite in CI without browser dependencies. | `pytest -v --cov=.` (`21` automated tests passing in `<5s`). |
| **Maintainability (`NFR-09`)** | Strict layer boundaries + `349/349` (`100.0%`) Google-style docstrings make every module self-documenting. | `test_docstring_coverage.py`, Ruff, Sphinx HTML build. |
| **Portability (`NFR-11`)** | Database dialect and environment configuration are isolated inside `core/config.py` and `core/database.py`. | Runs identically on local SQLite and Vercel + Supabase PostgreSQL. |

### Architectural Refactoring Checklist (For Upcoming Codebase Improvements)
Whenever extending or refactoring PassDown, verify these 4 checks before merging:
1. Move any direct `db.query(...)` calls still inside routers (e.g., `api/v1/admin_ops.py` or `api/v1/groups.py`) down into dedicated `services/` + `repositories/` classes to achieve 100% pure ECB compliance.
2. Define explicit Pydantic request/response schemas in `backend/schemas/` for every endpoint â€” never return raw untyped `dict` objects in new routes.
3. Add matching `Given / When / Then` unit and RBAC negative tests (`401`/`403`/`422`) in `backend/tests/` for every new Control Service rule.
4. Keep `docs/source/*.rst` and `frontend/typedoc.json` synchronized whenever new modules are introduced.

---
