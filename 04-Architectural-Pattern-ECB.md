# Section 4: Architectural Pattern — Entity–Control–Boundary (ECB)

**Project:** PassDown — Academic Resource-Sharing Platform  
**Author:** Tanjil Hasan Emon (`THE`, 2331024)

## 4.1 Selected Pattern & Rationale
PassDown adopts the **Entity–Control–Boundary (ECB)** architectural pattern implemented as a strict 4-tier full-stack architecture:

1. **Boundary Layer (Frontend SPA + Backend HTTP Routers & Schemas):**
   * *Frontend (`frontend/src/`):* React 19 + TypeScript 7 + Vite 8 Single-Page Application handling user interaction, routing, light/dark theming, and Axios API transport.
   * *Backend HTTP (`backend/api/v1/`, `backend/schemas/`):* FastAPI routers and Pydantic v2 schemas responsible strictly for HTTP parsing, query parameters, status codes (`200`, `201`, `204`, `401`, `403`, `404`, `409`, `422`), and safe JSON serialization.
2. **Control Layer (`backend/services/`, `backend/core/`, `backend/dependencies/`):**
   * Encapsulates all domain business rules: Argon2id password hashing + pepper (`core/security.py`), JWT + rotating refresh tokens (`services/auth.py`, `services/session.py`), OAuth2 scope enforcement (`dependencies/auth.py`), ownership verification (`services/contribution.py`, `services/request.py`), study group permission enforcement (`api/v1/groups.py`), and audit trail recording (`core/audit.py`).
3. **Entity Layer (`backend/models/`, `backend/repositories/`):**
   * SQLAlchemy 2.0 ORM models (`AppUser`, `Course`, `CoreMaterial`, `Contribution`, `MaterialRequest`, `StudyGroup`, `StudyGroupMember`, `StudyGroupResource`, `UserSession`, `AuditLog`) and parameterized repository classes persisting to **Supabase PostgreSQL** (with SQLite fallback for local/CI runs).

## 4.2 Why ECB Fits PassDown
* **Zero-Trust Security Boundary:** Hiding a UI button is never treated as security. Every RBAC scope and ownership rule lives in the **Control Layer**, guaranteeing unauthorized HTTP calls are blocked before reaching the **Entity Layer**.
* **High Unit Testability:** Business logic in `services/` and `core/` can be tested directly with `pytest` and `TestClient` against an isolated SQLite database without launching a browser.
* **Parallel Team Development:** Four team members could work simultaneously on separate routers, services, models, and pages without merge collisions.

## 4.3 Concrete Repository Mapping

| ECB Layer | Exact Repository Paths | Key Modules |
| :--- | :--- | :--- |
| **Boundary (UI)** | `frontend/src/pages/`, `frontend/src/components/`, `frontend/src/api/` | `CourseListPage.tsx`, `CourseDetailPage.tsx`, `GroupsPage.tsx`, `AdminHubPage.tsx`, `client.ts` |
| **Boundary (HTTP)** | `backend/api/v1/`, `backend/schemas/` | `auth.py`, `courses.py`, `core_materials.py`, `contributions.py`, `requests.py`, `groups.py`, `admin.py`, `admin_ops.py` |
| **Control (Logic)** | `backend/services/`, `backend/core/`, `backend/dependencies/` | `services/auth.py`, `services/contribution.py`, `core/security.py`, `core/config.py`, `core/audit.py`, `dependencies/auth.py` |
| **Entity (Data)** | `backend/models/`, `backend/repositories/`, `backend/alembic/` | `models/app_user.py`, `models/course.py`, `models/study_group.py`, `repositories/course.py`, `repositories/contribution.py` |
