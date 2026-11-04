# Unit Testing Documentation (Pytest & FastAPI TestClient)

**Author:** Tanjil Hasan Emon (`THE`) — ID: 2331024  
**Course:** CSE 451 — Software Engineering  
**Institution:** Independent University, Bangladesh (IUB)  
**Project:** PassDown — Academic Resource-Sharing Platform  

## 1. Introduction

### 1.1 What is Pytest?
**Pytest** is the industry-standard testing framework for Python applications. Combined with **FastAPI `TestClient`** (powered by `HTTPX`) and **`pytest-cov`**, it enables automated unit testing of isolated service-layer business rules as well as full HTTP integration testing of REST API endpoints, security scopes, and database constraints.
* **Official Pytest Documentation:** https://docs.pytest.org/
* **FastAPI Testing Guide:** https://fastapi.tiangolo.com/tutorial/testing/

### 1.2 Why Pytest for PassDown's ECB Architecture?
PassDown is structured around the **Entity–Control–Boundary (ECB)** / 4-Layer Architectural Pattern (`Routers [Boundary] -> Services [Control] -> Repositories & ORM Models [Entity]`). Pytest directly supports this separation:
1. **Control Layer Isolation (Unit Tests):** Service functions enforcing password hashing (`NFR-01`), JWT expiry and scope encoding (`NFR-02`), course deletion dependency protection (`FR-04`), contribution state transitions (`FR-08`), and record ownership (`FR-09`, `FR-12`) can be tested directly as pure Python functions.
2. **Boundary & Entity Verification (Integration Tests):** Using `pytest` fixtures and FastAPI's dependency override system (`app.dependency_overrides[get_db]`), every endpoint under `/api/v1` is tested against an isolated, transactional test database across `Guest`, `Student`, and `Admin` callers (`NFR-03`, `NFR-12`).

## 2. Multi-Level Test Strategy (SRS §4.1)

| Verification Level | Target ECB Layer | Scope & Responsibilities | Tools Used |
| :--- | :--- | :--- | :--- |
| **1. Unit Tests** | **Control Layer** (`app/services/`, `app/core/`) | Password hashing (`bcrypt`), JWT generation/decoding, role-to-scope mapping, ownership validation helpers, status-transition guards (`pending -> approved/rejected`, `open -> fulfilled`), and course dependency conflict checks. | `pytest` |
| **2. API Integration Tests** | **Boundary + Control + Entity** (`app/routers/`, `app/schemas/`) | End-to-end request/response validation across all 16 REST endpoints, verifying `200`/`201` success flows, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, and `422 Unprocessable Entity` boundaries. | `pytest`, `fastapi.testclient.TestClient`, `httpx` |
| **3. Data Integrity & Constraint Tests** | **Entity Layer** (`app/repositories/`, `app/models/`) | Unique email and course code constraints, foreign-key enforcement, allowed material type enums (`slides`, `notes`, `past_paper`, `book`, `other`), and prevention of partial/orphaned records (`NFR-08`, `NFR-10`). | `pytest`, `SQLAlchemy` (in-memory SQLite) |
| **4. Coverage & CI Verification** | **Entire Backend** (`backend/app/`) | Automated line and branch coverage measurement on every push and Pull Request before merging to `main`. | `pytest-cov`, `GitHub Actions` |

## 3. Installation & Test Environment Configuration

### 3.1 Installing Testing Dependencies
All testing packages are declared in `backend/requirements.txt` and installed via `pip`:

```bash
cd backend
pip install pytest pytest-cov httpx
```

### 3.2 Test Directory Structure
```text
backend/
├── app/
│   ├── core/
│   ├── models/
│   ├── schemas/
│   ├── repositories/
│   ├── services/
│   ├── routers/
│   └── main.py
└── tests/
    ├── __init__.py
    ├── conftest.py                  # Shared DB session, TestClient & role token fixtures
    ├── test_health.py               # API health check smoke test
    ├── test_unit_security.py        # Unit tests for password hashing, JWT & RBAC scopes
    ├── test_fr01_fr02_auth.py       # Member 1 (THE): Registration, /me & Login/RBAC tests
    ├── test_fr03_fr04_courses.py    # Member 1 & 2 (THE/TS): Course browse, search & Admin CRUD
    ├── test_fr05_fr06_materials.py  # Member 2 (TS): Public materials filter & Core Materials CRUD
    ├── test_fr07_fr08_fr09_contrib.py # Member 3 (MJA): Contributions submit, moderate & owner edit
    └── test_fr10_fr11_fr12_requests.py # Member 4 (SMMI): Requests submit, browse & fulfill/delete
```

### 3.3 Shared Pytest Fixtures (`backend/tests/conftest.py`)
To guarantee test independence and zero pollution of production data, `conftest.py` provisions a fresh in-memory SQLite database for each test function and pre-generates `Student` and `Admin` JWT headers:

```python
"""Shared Pytest Fixtures for PassDown Unit and Integration Tests."""

from collections.abc import Generator
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import Session, sessionmaker
from sqlalchemy.pool import StaticPool

from app.main import app
from app.core.security import ROLE_ADMIN, ROLE_STUDENT, ROLE_SCOPES
# Once database & auth modules are added in FR-01/FR-02:
# from app.core.database import Base, get_db
# from app.core.jwt import create_access_token

SQLALCHEMY_TEST_DATABASE_URL = "sqlite:///:memory:"

engine = create_engine(
    SQLALCHEMY_TEST_DATABASE_URL,
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


@pytest.fixture()
def client() -> Generator[TestClient, None, None]:
    """Provides a FastAPI TestClient instance for HTTP integration tests."""
    with TestClient(app) as test_client:
        yield test_client
```

## 4. Traceability: Test Cases Mapped to All 12 Functional Requirements

Every functional requirement in SRS §3.1 and §3.5 is verified by dedicated positive and negative `pytest` test cases:

| FR ID | Requirement Name | Owner | Primary Pytest Test Cases | Expected HTTP / Unit Outcome |
| :--- | :--- | :---: | :--- | :--- |
| **FR-01** | Register and view a user profile | `THE` | `test_register_student_success`<br>`test_register_duplicate_email_conflict`<br>`test_register_ignores_admin_role_escalation`<br>`test_get_me_excludes_password_hash` | `201 Created` (`role="student"`)<br>`409 Conflict` / `400 Bad Request`<br>`201 Created` (forced `student`)<br>`200 OK` (no `password_hash`) |
| **FR-02** | Authenticate and authorize protected sessions | `THE` | `test_login_valid_credentials_returns_jwt`<br>`test_login_invalid_password_returns_401`<br>`test_protected_route_missing_or_expired_token`<br>`test_student_calling_admin_scope_returns_403` | `200 OK` (signed JWT + scopes)<br>`401 Unauthorized`<br>`401 Unauthorized`<br>`403 Forbidden` |
| **FR-03** | Browse and search courses | `THE` | `test_guest_list_courses`<br>`test_search_courses_by_code_or_title`<br>`test_get_course_detail_valid_id`<br>`test_get_course_detail_unknown_id_returns_404` | `200 OK` (course list)<br>`200 OK` (filtered list)<br>`200 OK` (course metadata)<br>`404 Not Found` |
| **FR-04** | Manage courses | `TS` | `test_admin_create_and_update_course`<br>`test_admin_delete_empty_course_succeeds`<br>`test_admin_delete_course_with_dependencies_409`<br>`test_student_or_guest_course_mutation_denied` | `201 Created` / `200 OK`<br>`200 OK` / `204 No Content`<br>`409 Conflict` (data preserved)<br>`401` / `403 Forbidden` |
| **FR-05** | Browse and filter public materials | `TS` | `test_public_materials_returns_core_and_approved`<br>`test_pending_and_rejected_excluded_from_public`<br>`test_filter_public_materials_by_type` | `200 OK` (visible links only)<br>`200 OK` (unreviewed hidden)<br>`200 OK` (`slides`, `notes`, etc.) |
| **FR-06** | Manage Core Materials | `TS` | `test_admin_crud_core_material`<br>`test_create_core_material_invalid_url_or_course`<br>`test_student_core_material_mutation_denied` | `201 Created` / `200 OK`<br>`404 Not Found` / `422`<br>`403 Forbidden` |
| **FR-07** | Submit a Contribution | `MJA` | `test_student_submit_contribution_defaults_pending`<br>`test_guest_submit_contribution_returns_401`<br>`test_submit_contribution_invalid_url_rejected` | `201 Created` (`status="pending"`)<br>`401 Unauthorized`<br>`422 Unprocessable Entity` |
| **FR-08** | Moderate Contributions | `MJA` | `test_admin_view_pending_moderation_queue`<br>`test_admin_approve_makes_contribution_public`<br>`test_admin_reject_keeps_contribution_hidden`<br>`test_student_moderation_attempt_returns_403` | `200 OK` (pending list)<br>`200 OK` (`status="approved"`)<br>`200 OK` (`status="rejected"`)<br>`403 Forbidden` |
| **FR-09** | Manage one's own pending Contribution | `MJA` | `test_owner_edit_and_delete_pending_contribution`<br>`test_non_owner_edit_or_delete_denied`<br>`test_owner_cannot_edit_approved_or_rejected` | `200 OK` / `204 No Content`<br>`403 Forbidden` / `404`<br>`400` / `409 Conflict` |
| **FR-10** | Submit a Request | `SMMI` | `test_student_create_request_defaults_open`<br>`test_create_request_blank_description_rejected`<br>`test_guest_create_request_returns_401` | `201 Created` (`status="open"`)<br>`422 Unprocessable Entity`<br>`401 Unauthorized` |
| **FR-11** | Browse Requests | `SMMI` | `test_guest_browse_course_requests`<br>`test_browse_requests_unknown_course_returns_404` | `200 OK` (`open` & `fulfilled`)<br>`404 Not Found` |
| **FR-12** | Fulfill a Request | `SMMI` | `test_owner_fulfill_open_request`<br>`test_admin_fulfill_open_request`<br>`test_non_owner_student_fulfill_returns_403`<br>`test_repeated_fulfillment_idempotent_or_409` | `200 OK` (`status="fulfilled"`)<br>`200 OK` (`status="fulfilled"`)<br>`403 Forbidden`<br>`200 OK` / `409 Conflict` |

## 5. Minimum Role / Permission Test Matrix (SRS §4.2)

Our automated test suite explicitly verifies every cell in the SRS role/permission matrix:

| Operation | Guest (No Token) | Student (`student`) | Admin (`admin`) |
| :--- | :---: | :---: | :---: |
| **View courses and public materials** | `200 OK` (Allow) | `200 OK` (Allow) | `200 OK` (Allow) |
| **Register / Login** | `201` / `200` (Allow) | `200 OK` (Allow) | Allow login; no public Admin registration |
| **Create / Edit / Delete Courses** | `401 Unauthorized` | `403 Forbidden` | `201` / `200` / `409` (Allow) |
| **Create / Edit / Delete Core Materials** | `401 Unauthorized` | `403 Forbidden` | `201` / `200` (Allow) |
| **Submit Contribution** | `401 Unauthorized` | `201 Created` (Allow) | `201 Created` (Allow per §2.7) |
| **Approve / Reject Contribution** | `401 Unauthorized` | `403 Forbidden` | `200 OK` (Allow) |
| **Edit / Delete Own Pending Contribution** | `401 Unauthorized` | `200 OK` (Owner only; `403` others) | Allow Delete per policy |
| **Submit Request** | `401 Unauthorized` | `201 Created` (Allow) | `201 Created` (Allow per §2.7) |
| **View Requests** | `200 OK` (Allow) | `200 OK` (Allow) | `200 OK` (Allow) |
| **Fulfill / Delete Own Request** | `401 Unauthorized` | `200 OK` (Owner only; `403` others) | `200 OK` (Allow) |

## 6. Sample Unit & Integration Test Code in PassDown

### 6.1 Unit Test: RBAC Role & Security Scope Mapping (`tests/test_unit_security.py`)
```python
"""Unit tests for RBAC roles and fine-grained security scopes (SRS §3.4)."""

from app.core.security import (
    ROLE_ADMIN,
    ROLE_GUEST,
    ROLE_SCOPES,
    ROLE_STUDENT,
    SCOPE_CONTRIBUTIONS_MODERATE,
    SCOPE_CONTRIBUTIONS_WRITE,
    SCOPE_COURSES_WRITE,
    SCOPE_MATERIALS_WRITE,
    SCOPE_REQUESTS_WRITE,
)


def test_admin_has_all_five_scopes() -> None:
    """Verifies that the admin role grants all 5 required security scopes."""
    admin_scopes = ROLE_SCOPES[ROLE_ADMIN]
    assert SCOPE_COURSES_WRITE in admin_scopes
    assert SCOPE_MATERIALS_WRITE in admin_scopes
    assert SCOPE_CONTRIBUTIONS_MODERATE in admin_scopes
    assert SCOPE_CONTRIBUTIONS_WRITE in admin_scopes
    assert SCOPE_REQUESTS_WRITE in admin_scopes


def test_student_has_only_contribution_and_request_write_scopes() -> None:
    """Verifies that student role cannot mutate courses, core materials, or moderate."""
    student_scopes = ROLE_SCOPES[ROLE_STUDENT]
    assert student_scopes == [SCOPE_CONTRIBUTIONS_WRITE, SCOPE_REQUESTS_WRITE]
    assert SCOPE_COURSES_WRITE not in student_scopes
    assert SCOPE_MATERIALS_WRITE not in student_scopes
    assert SCOPE_CONTRIBUTIONS_MODERATE not in student_scopes


def test_guest_has_no_write_scopes() -> None:
    """Verifies that unauthenticated Guests receive zero write scopes."""
    assert ROLE_SCOPES[ROLE_GUEST] == []
```

### 6.2 API Integration Smoke Test (`tests/test_health.py`)
```python
"""Smoke test for the PassDown API health endpoint."""

from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_health_check_returns_ok() -> None:
    """Verifies that GET /api/v1/health returns HTTP 200 and status ok."""
    response = client.get("/api/v1/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok", "service": "PassDown API v1.0"}
```

## 7. Running Tests & Generating Coverage Reports

### 7.1 Run All Unit & Integration Tests
```bash
cd backend
python -m pytest -v
```

### 7.2 Generate Terminal & HTML Coverage Reports (`pytest-cov`)
```bash
cd backend
# Display line coverage and missing line numbers in terminal:
python -m pytest --cov=app --cov-report=term-missing

# Generate an interactive HTML coverage report in backend/htmlcov/index.html:
python -m pytest --cov=app --cov-report=html
```

### 7.3 Sample Pytest Output
```text
============================= test session starts ==============================
platform linux -- Python 3.11.10, pytest-8.3.3, pluggy-1.5.0
collected 4 items

tests/test_health.py::test_health_check_returns_ok PASSED                [ 25%]
tests/test_unit_security.py::test_admin_has_all_five_scopes PASSED       [ 50%]
tests/test_unit_security.py::test_student_has_only_contribution_and_request_write_scopes PASSED [ 75%]
tests/test_unit_security.py::test_guest_has_no_write_scopes PASSED       [100%]

---------- coverage: platform linux, python 3.11.10-final-0 ----------
Name                   Stmts   Miss  Cover   Missing
----------------------------------------------------
app/__init__.py            0      0   100%
app/core/__init__.py       0      0   100%
app/core/security.py       9      0   100%
app/main.py                8      0   100%
----------------------------------------------------
TOTAL                     17      0   100%
============================== 4 passed in 0.42s ===============================
```
