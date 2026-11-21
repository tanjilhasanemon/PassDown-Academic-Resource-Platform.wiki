# Section 5: Coding Standards and Guidelines

**Project:** PassDown — Academic Resource-Sharing Platform  
**Authors:** Tanjil Hasan Emon (`THE`, 2331024) & Tanjil Sarkar (`TS`, 2312026)

## 5.1 Python & FastAPI Backend Standards
All backend code adheres to **PEP 8** and the **Google Python Style Guide**, enforced automatically in GitHub Actions via **Ruff** (`python -m ruff check --select E9,F .`) and **Bandit** (`python -m bandit -r ... -ll`).

### Rules & Naming Conventions
* **Modules & Packages:** `snake_case` (`core_material.py`, `admin_ops.py`, `study_group.py`).
* **Classes, ORM Models & Pydantic Schemas:** `PascalCase` (`AppUser`, `ContributionCreate`, `MaterialRequestRead`).
* **Functions & Methods:** Active-verb `snake_case` with explicit Python 3.11+ type annotations (`def list_courses(db: Session, q: str | None = None) -> PaginatedResponse[CourseRead]:`).
* **Constants:** `UPPER_SNAKE_CASE` (`SCOPE_DESCRIPTIONS`, `ROLE_SCOPES`, `DEMO_USERS`).
* **100% Google-Style Docstrings:** Every module, class, and function in `backend/` carries a docstring verified automatically by `backend/tests/test_docstring_coverage.py` (`349/349` = `100.0%`).
* **Security Rules:** Use Argon2id (`argon2-cffi`) with pepper; never return `password_hash`; validate external URLs with `urllib.parse.urlparse` (`http`/`https` only); use `tempfile.gettempdir()` instead of hardcoded `/tmp`.

### Real Backend Code Example (`backend/schemas/common.py`)
```python
def validate_http_url(value: str) -> str:
    """Validate and normalize an external HTTP or HTTPS resource URL."""
    cleaned = value.strip()
    if not cleaned:
        raise ValueError("URL cannot be empty")
    if len(cleaned) > 2048:
        raise ValueError("URL must be at most 2048 characters")
    parsed = urlparse(cleaned)
    if parsed.scheme not in ("http", "https") or not parsed.netloc:
        raise ValueError("URL must be a valid http or https link")
    return cleaned
```

## 5.2 TypeScript & React Frontend Standards
All frontend code adheres to **TypeScript Strict Mode** (`"strict": true`, `"isolatedModules": true`, `"noEmit": true` in `frontend/tsconfig.json`) verified on every push via `npm run build` (`tsc && vite build`).

### Rules & Naming Conventions
* **Components & Pages:** `PascalCase` filenames and exports (`CourseListPage.tsx`, `AdminUsersTab.tsx`, `GroupsPage.tsx`).
* **Hooks, Services & Variables:** `camelCase` (`useAuth`, `apiClient`, `selectedDepartment`).
* **Types & Interfaces:** Explicit `interface` / `type` definitions in `frontend/src/types/` — no implicit `any`.
* **Design System Tokens:** All colors, spacing, and typography are defined once via CSS custom properties (`--bg`, `--surface`, `--accent`, `--text`) supporting Light and Dark themes consistently without inline hardcoded hex clutter.
* **Resilient UI States:** Every async page handles Loading, Empty, and Error states explicitly, and attaches Axios interceptors for automatic token refresh and `401` session cleanup.
