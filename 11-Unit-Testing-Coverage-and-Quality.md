# Section 11: Unit Testing — Test Coverage and Quality

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 11.1 Test Architecture & Execution
PassDown uses **Pytest** with `pytest-cov` and FastAPI `TestClient` across three dedicated test suites in `backend/tests/`:
* `backend/tests/test_full_platform_api.py` — End-to-end unit and API integration tests covering normal flows, boundary conditions, invalid inputs, and exceptional situations.
* `backend/tests/test_security_rbac.py` — Security suite verifying JWT login, refresh token rotation, stale token rejection, session logout revocation, RBAC `401`/`403` enforcement, study group fine-grained permissions, and admin safety rules.
* `backend/tests/test_docstring_coverage.py` — Automated AST audit enforcing `100.0%` docstring coverage across all `349` backend modules, classes, and functions.

```powershell
cd backend
python -m pytest -v --cov=. --cov-report=term-missing --cov-report=html
```

## 11.2 Test Categorization (Normal, Boundary, Invalid & Exceptional Cases)

| Category | Representative Automated Tests | Verified Behavior |
| :--- | :--- | :--- |
| **Normal Cases** | `test_normal_health_endpoint_returns_ok`, `test_normal_password_hashing_and_verification`, `test_normal_public_course_catalog_and_search`, `test_normal_register_and_view_me_profile_without_password_hash`, `test_normal_admin_course_and_material_lifecycle`, `test_normal_contribution_submission_and_request_flow`, `test_login_refresh_and_logout_flow` | Full CRUD lifecycles, Argon2id hash/verify, safe `/api/v1/me` response, contribution `pending -> approved` moderation, and refresh rotation work as specified. |
| **Boundary Conditions** | `test_boundary_empty_search_returns_empty_list`, `test_rbac_group_fine_grained_permissions`, `test_rbac_admin_safety_rules`, `test_hundred_percent_backend_docstring_coverage` | Unknown `?q=` search cleanly returns `items: []`; group member with `can_assign=True, can_create=False` gets `403` on resource creation; admin cannot self-demote or ban another admin; `349/349` docstring coverage passes. |
| **Invalid Inputs** | `test_invalid_registration_payloads_rejected` (3 parametrized cases), `test_invalid_non_https_material_url_rejected`, `test_token_rejection_401` | Malformed emails, short passwords, and `javascript:alert(1)` XSS URLs return `422`; missing or malformed Bearer JWTs return `401`. |
| **Exceptional Situations** | `test_exception_unknown_course_returns_404`, `test_exception_duplicate_email_registration_returns_409`, `test_exception_verify_password_corrupted_hash_returns_false`, `test_exception_student_cannot_create_course_returns_403`, `test_rbac_student_cannot_access_admin` | Unknown course returns `404`; duplicate email returns `409`; corrupted Argon2id hash returns `False` without crashing; student privilege escalation returns `403`. |

## 11.3 Representative Test Code Snippets

```python
# Invalid Input Test (Parametrized Validation)
@pytest.mark.parametrize(
    "bad_payload",
    [
        {"name": "A", "email": "not-an-email", "password": "short"},
        {"name": "Valid Name", "email": "invalid-email", "password": "ValidPassword123!"},
        {"name": "Valid Name", "email": "valid_short_pw@iub.edu.bd", "password": "123"},
    ],
)
def test_invalid_registration_payloads_rejected(bad_payload: dict[str, str]) -> None:
    """Verifies invalid email formats and short passwords return 422."""
    res = client.post("/api/v1/auth/register", json=bad_payload)
    assert res.status_code == 422

# Exceptional Situation Test (Corrupted Hash Resilience)
def test_exception_verify_password_corrupted_hash_returns_false() -> None:
    """Verifies verify_password handles corrupted password hashes without crashing."""
    assert verify_password("AnyPassword123!", "corrupted-hash-value") is False
```

> **[INSERT SCREENSHOT 11.1: Pytest terminal output showing all 21 tests passing with coverage summary]**

> **[INSERT SCREENSHOT 11.2: Pytest HTML Coverage Report (`backend/htmlcov/index.html`)]**
