# Coding Standard 01: Python & FastAPI Backend
**Author:** Tanjil Hasan Emon (THE) - 2331024

## 1. Consistency & Style Guide
PassDown's backend strictly adheres to **PEP 8** and the **Google Python Style Guide**, enforced automatically on every Pull Request using **Ruff**.

## 2. Naming Conventions
* **Packages & Modules:** Lowercase `snake_case` (`auth_router.py`, `course_service.py`, `contribution_repo.py`).
* **Classes, ORM Models & Schemas:** `PascalCase` (`User`, `Course`, `CoreMaterialCreate`, `ContributionResponse`).
* **Functions & Methods:** `snake_case` starting with an active verb (`register_user()`, `authenticate_session()`, `approve_contribution()`).
* **Variables:** Descriptive `snake_case` (`password_hash`, `semester_offered`, `submitted_by`).
* **Constants & Security Scopes:** `UPPER_SNAKE_CASE` defined once in `app/core/security.py` (`SCOPE_COURSES_WRITE = "courses:write"`).

## 3. Code Layout & Formatting
* **Indentation:** 4 spaces per level.
* **Maximum Line Length:** 88 characters.
* **Type Hints:** All function arguments and return values must include explicit Python 3.11+ type annotations (`def get_course_by_id(db: Session, course_id: int) -> Course | None:`).

## 4. Comments & Google-Style Docstrings
Every router, service, repository, and ORM model class/method must include a Google-style docstring with `Args:`, `Returns:`, and `Raises:` sections so **Sphinx** can auto-generate HTML documentation.

## 5. Error Handling & Security Rules
* Never expose `password_hash` in any API response schema (`NFR-01`).
* Always raise FastAPI `HTTPException` with consistent status codes (`401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`).
