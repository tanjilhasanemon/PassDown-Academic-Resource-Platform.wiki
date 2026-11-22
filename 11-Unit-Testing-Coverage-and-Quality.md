# PassDown
## Unit Testing â€” Test Coverage and Quality

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Testing & Coverage Report |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | Tanjil Hasan Emon (`THE`, ID: `2331024`) & Md Jawad Abdullah (`MJA`, ID: `2230325`) |
| Test Framework | **Pytest `>=8.3.3`**, **pytest-cov `>=5.0.0`**, **FastAPI `TestClient` (`httpx`)** |
| Automated Suite Size | **21 Automated Tests Passing** across 3 Suites (`100.0%` Docstring Coverage Gate) |

---

## 1. Testing Strategy & Architecture

PassDown enforces automated regression and security testing on every push through **GitHub Actions** (`.github/workflows/ci.yml`) against an isolated ephemeral SQLite test database (`DATABASE_URL=sqlite:///./test_ci.db`), guaranteeing zero side effects on production Supabase data.

### Test Suite Organization (`backend/tests/`)

| Test File | Scope & Responsibility | Test Count |
|---|---|---:|
| `backend/tests/test_full_platform_api.py` | End-to-end unit and API integration tests covering health, Argon2id hashing, course catalogue `?q=`, registration + `/api/v1/me`, Admin CRUD, contribution moderation, material requests, boundary searches, invalid `422` inputs, and `403`/`404`/`409` exceptions. | 15 |
| `backend/tests/test_security_rbac.py` | Security & authorization suite verifying JWT issuance, refresh-token rotation, stale-token rejection, logout revocation, `401` token checks, Student-vs-Admin `403`, Study Group per-member RBAC (`can_create`/`can_edit`/`can_assign`), and Admin self-demotion/ban protection. | 5 |
| `backend/tests/test_docstring_coverage.py` | Automated Python AST quality gate verifying `100.0%` Google-style docstring coverage across all `349` backend modules, classes, and functions. | 1 |
| **Total** | **Full-Stack Backend Verification Suite** | **21** |

### Local & CI Execution Command
```powershell
cd backend
$env:PYTHONPATH = "."
.\.venv\Scripts\python.exe -m pytest -v --cov=. --cov-report=term-missing --cov-report=html
```

---

## 2. Four-Category Test Quality Matrix

To prove genuine test quality beyond simple "happy-path" checks, PassDown's 21 automated tests systematically cover all four CSE 451 test categories:

### 2.1 Normal Cases (Expected Happy-Path Workflows)

| Test Function | SRS Scope | Verified Behavior |
|---|---|---|
| `test_normal_health_endpoint_returns_ok` | System | `GET /api/health` returns `200 OK` with `{"status": "ok"}`. |
| `test_normal_password_hashing_and_verification` | `FR-01` / `NFR-01` | Argon2id produces a non-plaintext digest; `verify_password()` returns `True` for correct password and `False` for wrong password. |
| `test_normal_public_course_catalog_and_search` | `FR-03` | Unauthenticated Guest lists courses and filters accurately via `GET /api/v1/courses?q=<code>`. |
| `test_normal_register_and_view_me_profile_without_password_hash` | `FR-01` | Public signup creates `role="student"` (`201`) and `GET /api/v1/me` strictly omits `password_hash`. |
| `test_normal_admin_course_and_material_lifecycle` | `FR-04`, `FR-06` | Admin creates a course (`201`), attaches a Core Material (`201`), verifies public listing (`200`), and deletes both (`204`). |
| `test_normal_contribution_submission_and_request_flow` | `FR-07`â€“`FR-12` | Student submits `pending` Contribution (`201`), Admin approves it via `PATCH /status` (`200`), Student posts a Material Request (`201`), and Admin cleans up. |
| `test_login_refresh_and_logout_flow` | `FR-02` / `NFR-02` | Login issues access + refresh tokens; `/auth/refresh` rotates token and invalidates old token (`401`); `/auth/logout` revokes session (`204`) so subsequent refresh returns `401`. |

### 2.2 Boundary Conditions (Edge Limits & Fine-Grained Permission Boundaries)

| Test Function | SRS Scope | Verified Boundary |
|---|---|---|
| `test_boundary_empty_search_returns_empty_list` | `FR-03` | Querying `GET /api/v1/courses?q=NONEXISTENT_COURSE_99999` returns `200 OK` with `items == []` instead of crashing or returning unfiltered records. |
| `test_rbac_group_fine_grained_permissions` | `FR-12` | Member `student3@passdown.edu` (`can_assign=True`, `can_create=False`, `can_edit=False`) receives `403` when attempting to rename the group (`PATCH /groups/{id}`) or add a resource (`POST /groups/{id}/resources`). |
| `test_rbac_admin_safety_rules` | `FR-12` / Security | Authenticated Admin receives `403` when trying to demote own role (`PATCH /admin/users/{me.id}/role`) or ban another Admin (`POST /admin/users/{other_admin}/ban`). |
| `test_hundred_percent_backend_docstring_coverage` | `NFR-09` / `NFR-12` | AST traversal enforces an exact `100.0%` (`349/349`) docstring boundary with zero tolerance for undocumented modules, classes, or functions. |

### 2.3 Invalid Inputs (Schema Validation, XSS Defense & Malformed Auth)

| Test Function | SRS Scope | Verified Rejection |
|---|---|---|
| `test_invalid_registration_payloads_rejected` *(3 parametrized cases)* | `FR-01` | Short name (`"A"`), malformed emails (`"not-an-email"`, `"invalid-email"`), and short passwords (`"short"`, `"123"`) are rejected with `422 Unprocessable Entity`. |
| `test_invalid_non_https_material_url_rejected` | `FR-06` / Security | Submitting XSS payload `"javascript:alert(1)"` as a Core Material URL is blocked by `validate_http_url()` with `422 Unprocessable Entity`. |
| `test_token_rejection_401` | `FR-02` | Missing `Authorization` header and malformed `"Bearer invalid.jwt.token"` on `GET /api/v1/me` return `401 Unauthorized`. |

### 2.4 Exceptional Situations (Conflicts, Missing Resources, Escalation & Corrupted State)

| Test Function | SRS Scope | Verified Handling |
|---|---|---|
| `test_exception_unknown_course_returns_404` | `FR-03` | Requesting `GET /api/v1/courses/999999` returns clean `404 Not Found`. |
| `test_exception_duplicate_email_registration_returns_409` | `FR-01` | Re-registering existing `student@passdown.edu` returns `409 Conflict` without creating duplicates. |
| `test_exception_verify_password_corrupted_hash_returns_false` | `NFR-01` / `NFR-08` | Passing `"corrupted-hash-value"` into `verify_password()` catches Argon2 `InvalidHashError` and returns `False` instead of crashing with `500`. |
| `test_exception_student_cannot_create_course_returns_403` | `FR-04` / `NFR-03` | Student calling `POST /api/v1/courses` is denied with `403 Forbidden`. |
| `test_rbac_student_cannot_access_admin` | `FR-02` / `NFR-03` | Student calling `GET /api/v1/admin/stats` is denied with `403 Forbidden`. |

---

## 3. Representative Automated Test Code (All 4 Categories)

```python
# 1. NORMAL CASE â€” Refresh Token Rotation & Server-Side Logout (test_security_rbac.py)
def test_login_refresh_and_logout_flow():
    tokens = _login("student@passdown.edu", "Student1234")
    ref = client.post("/api/v1/auth/refresh", json={"refresh_token": tokens["refresh_token"]})
    assert ref.status_code == 200
    rotated = ref.json()
    assert rotated["refresh_token"] != tokens["refresh_token"]

    # Old refresh token is invalidated immediately after rotation
    stale = client.post("/api/v1/auth/refresh", json={"refresh_token": tokens["refresh_token"]})
    assert stale.status_code == 401

    # Logout revokes current session server-side
    out = client.post("/api/v1/auth/logout", json={"refresh_token": rotated["refresh_token"]})
    assert out.status_code == 204
    assert client.post("/api/v1/auth/refresh", json={"refresh_token": rotated["refresh_token"]}).status_code == 401

# 2. BOUNDARY CONDITION â€” Empty Search Result (test_full_platform_api.py)
def test_boundary_empty_search_returns_empty_list() -> None:
    """Verifies searching for a nonexistent course returns 200 with empty items list."""
    res = client.get("/api/v1/courses?q=NONEXISTENT_COURSE_99999")
    assert res.status_code == 200
    assert res.json()["items"] == []

# 3. INVALID INPUT â€” XSS URL Rejection (test_full_platform_api.py)
def test_invalid_non_https_material_url_rejected() -> None:
    """Verifies non-HTTPS or malformed URLs are rejected when adding materials."""
    admin_headers = _auth_header("admin@passdown.edu", "Admin1234")
    course_id = _ensure_seed_course()
    res = client.post(
        f"/api/v1/courses/{course_id}/core-materials",
        json={"title": "Invalid URL Material", "type": "slides", "url": "javascript:alert(1)"},
        headers=admin_headers,
    )
    assert res.status_code == 422

# 4. EXCEPTIONAL SITUATION â€” Corrupted Argon2id Hash Resilience (test_full_platform_api.py)
def test_exception_verify_password_corrupted_hash_returns_false() -> None:
    """Verifies verify_password handles corrupted password hashes without crashing."""
    assert verify_password("AnyPassword123!", "corrupted-hash-value") is False
```

---

## 4. Test Execution & Coverage Evidence Screenshots


![Figure 11.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/11.1_pytest_terminal.png)

> **Figure 11.1 (`11.1_pytest_terminal.png`):** *Pytest terminal output showing all **21 automated tests passing** alongside per-module statement coverage via `pytest-cov`.*


![Figure 11.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/11.2_pytest_htmlcov.png)

> **Figure 11.2 (`11.2_pytest_htmlcov.png`):** *Interactive HTML coverage report (`backend/htmlcov/index.html`) detailing line-by-line coverage across PassDown's Entity, Control, and Boundary modules.*

---

## 5. References
1. Pytest Official Documentation: https://docs.pytest.org/en/stable/
2. FastAPI Testing with `TestClient`: https://fastapi.tiangolo.com/tutorial/testing/
3. `pytest-cov` Coverage Plugin Documentation: https://pytest-cov.readthedocs.io/

---
