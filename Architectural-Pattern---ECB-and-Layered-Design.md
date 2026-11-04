# Architectural Pattern: Entity–Control–Boundary (ECB) & Layered Architecture
**Author:** Tanjil Hasan Emon (THE) - 2331024

## 1. Selected Pattern Overview
PassDown implements the **Entity–Control–Boundary (ECB)** architectural pattern across a strict 4-layer separation (`SRS §2.1` and `NFR-09`):

1. **Boundary Layer (`React SPA` + `FastAPI Routers`):**
   * Handles user interaction, forms, HTTP request parsing, status codes (`200`, `201`, `401`, `403`, `404`, `409`), and Pydantic schema validation.
2. **Control Layer (`FastAPI Services` + `RBAC Security Scopes`):**
   * Enforces all domain business rules: password hashing (`FR-01`), JWT scope validation (`FR-02`), course deletion conflict protection (`FR-04`), contribution moderation state transitions (`FR-08`), and owner-only checks (`FR-09`, `FR-12`).
3. **Entity Layer (`Repositories` + `SQLAlchemy ORM Models`):**
   * Manages persistence in PostgreSQL (`Supabase`) for `User`, `Course`, `CoreMaterial`, `Contribution`, and `Request`.

## 2. Justification
* **Security Boundary Enforcement:** Because the frontend is never trusted as a security boundary (`SRS §2.1`), placing all RBAC scope and ownership logic inside the **Control (Service)** layer guarantees that no unauthorized mutation can reach the **Entity** layer.
* **High Unit Testability:** Services and business rules can be unit-tested in isolation with `pytest` (`SRS §4.1`) without requiring a live browser.
