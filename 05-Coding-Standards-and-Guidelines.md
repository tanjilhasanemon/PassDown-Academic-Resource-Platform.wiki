# PassDown
## Coding Standards and Guidelines

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Standard |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | Tanjil Hasan Emon (`THE`, ID: `2331024`) & Tanjil Sarkar (`TS`, ID: `2312026`) |
| Stack Covered | Python 3.11+ / FastAPI (Backend) & TypeScript 7 / React 19 (Frontend) |
| Enforcement Toolchain | Ruff, Bandit (`-ll`), Pytest Docstring Gate (`100%`), TypeScript Strict (`tsc`), GitHub CodeQL |

---

## 1. Purpose & Enforcement Philosophy

Consistent coding standards eliminate stylistic friction across a 4-developer team, prevent security defects before code review, and guarantee that automated documentation tools (**Sphinx** and **TypeDoc**) parse every module cleanly. In PassDown, coding standards are **not merely advisory guidelines** â€” they are enforced automatically on every push and Pull Request through **GitHub Actions** (`.github/workflows/ci.yml`) and **GitHub CodeQL** (`.github/workflows/codeql.yml`).

---

## 2. Backend Coding Standard â€” Python 3.11+ & FastAPI

PassDown's backend strictly follows **PEP 8** and the **Google Python Style Guide**, enforced via **Ruff** and **Bandit**.

### 2.1 Naming Conventions (Python)

#### 1. Modules, Packages & Variables (`snake_case`)
Use lowercase `snake_case` for filenames, variables, and function parameters. Start boolean variables with `is_`, `has_`, or `can_` for immediate clarity.

```python
# Good Practice (PassDown Backend)
course_code = "CSE451"
is_active = True
can_create = False

def fetch_approved_contributions(course_id: int) -> list[Contribution]:
    """Return all admin-approved contributions for a given course."""
    ...

# Bad Practice
CourseCode = "CSE451"          # PascalCase used for a variable
active = True                  # Ambiguous boolean name
def GetApprovedContribs(id):   # PascalCase function + abbreviated name + no type hints
    ...
```
**Enforced By:** Ruff `N802`, `N806`, `ANN` / Pyright & Code Review

#### 2. Constants & Security Scopes (`UPPER_SNAKE_CASE`)
Define module-level constants and OAuth2 scope keys in `UPPER_SNAKE_CASE` in a single authoritative location (`backend/core/security.py`).

```python
# Good Practice
GENERIC_LOGIN_ERROR = "Incorrect email or password"
MAX_LOGIN_ATTEMPTS = 5
ROLE_SCOPES: dict[str, list[str]] = {
    "student": ["profile:read", "profile:write", "contributions:write", "requests:write"],
}

# Bad Practice
genericLoginError = "Incorrect email or password"   # camelCase in Python
max_attempts = 5                                    # lowercase constant
```
**Enforced By:** PEP 8 Constant Convention / Ruff

#### 3. Classes, ORM Models & Pydantic Schemas (`PascalCase`)
Use `PascalCase` for all SQLAlchemy ORM models, Pydantic request/response schemas, and service/repository classes.

```python
# Good Practice
class AppUser(Base):
    """Represents a registered PassDown student or administrator."""

class ContributionCreate(BaseModel):
    """Validates incoming student contribution payloads."""

# Bad Practice
class app_user(Base):           # snake_case class name
    pass
class contribution_create:      # Missing PascalCase and BaseModel inheritance
    pass
```
**Enforced By:** Ruff `N801`

#### 4. Internal / Private Helpers (Leading Single Underscore `_`)
Prefix module-private helpers and internal state variables with a single leading underscore (`_`) to signal they are not part of the public module API.

```python
# Good Practice (backend/core/config.py)
_password_hasher = PasswordHasher()

def _default_sqlite_url() -> str:
    """Resolve a writable SQLite path for local or serverless fallback."""
    ...

# Bad Practice
passwordHasher = PasswordHasher()   # Exposes internal singleton with camelCase
```
**Enforced By:** PEP 8 / Google Python Style Guide

---

### 2.2 Layout, Imports & Type Safety Conventions (Python)

#### 1. Indentation, Line Length & Spacing
* **Indentation:** Strictly 4 spaces per level (never tabs).
* **Line Length:** Maximum `100â€“120` characters; wrap long function signatures cleanly across lines with trailing commas.
* **Blank Lines:** Two blank lines between top-level functions/classes; one blank line between methods inside a class; one trailing newline at EOF.
* **Spaces:** Single space around binary operators (`=`, `==`, `>=`) and after commas; no spaces inside parentheses/brackets.

```python
# Good Practice
def normalize_optional_str(
    value: str | None,
    max_length: int,
    field_label: str,
) -> str | None:
    """Trim optional string inputs and enforce maximum length bounds."""
    if value is None:
        return None
    cleaned = value.strip()
    return cleaned or None

# Bad Practice
def normalize_optional_str(value,max_length,field_label):
  if value==None:return None
  return value.strip()
```
**Enforced By:** Ruff `E`, `W`, `E711`

#### 2. Strict Import Hygiene & Grouping
Group imports in three alphabetically sorted blocks separated by one blank line: (1) Standard library, (2) Third-party packages, (3) Local PassDown modules. Never leave unused imports (`F401`).

```python
# Good Practice
import hashlib
import hmac
from datetime import datetime, timezone

from fastapi import APIRouter, Depends, Security
from sqlalchemy.orm import Session

from core.database import get_db
from models.app_user import AppUser

# Bad Practice
from fastapi import APIRouter, Response   # Response is unused -> Ruff F401 failure!
from models.app_user import *             # Wildcard import -> Ruff F403 failure!
```
**Enforced By:** Ruff `F401`, `F403`, `I001`

#### 3. Mandatory Python 3.11+ Type Annotations
Every function signature, parameter, and return type must use modern Python 3.11+ union syntax (`str | None`, `list[Course]`) rather than legacy `Optional` / `List` wrappers or untyped parameters.

---

### 2.3 Docstrings, Comments & Security Coding Rules (Python)

#### 1. Mandatory 100% Google-Style Docstrings (Sphinx Compatible)
Every module, class, and function inside `backend/` must include a concise Google-style docstring (`Args:`, `Returns:`, `Raises:` where applicable). PassDown enforces `100.0%` coverage automatically via `backend/tests/test_docstring_coverage.py` (`349/349` documented items).

```python
# Good Practice
def validate_http_url(value: str) -> str:
    """Validate that a submitted resource URL uses http or https.

    Args:
        value: Raw external resource URL submitted by a user or admin.

    Returns:
        Trimmed, validated HTTP(S) URL string.

    Raises:
        ValueError: If the URL is empty, exceeds 2048 chars, or uses a non-HTTP(S) scheme.
    """
    cleaned = value.strip()
    ...

# Bad Practice
def validate_http_url(value):
    # checks url
    return value.strip()
```
**Enforced By:** `backend/tests/test_docstring_coverage.py` (`100.0%` CI gate) & Sphinx `napoleon`

#### 2. Security-First Backend Coding Rules (Bandit & CodeQL Enforced)
* **Password & Token Hashing:** Always hash user passwords with **Argon2id** + pepper; hash opaque refresh tokens with keyed **HMAC-SHA256** (`hmac.new`) rather than raw `sha256` (satisfies CodeQL `py/weak-sensitive-data-hashing`).
* **No Hardcoded `/tmp` Paths:** Always resolve temporary directories via `Path(tempfile.gettempdir())` (satisfies Bandit `B108`).
* **Parameterized ORM Queries Only:** Never interpolate user input into raw SQL strings (satisfies Bandit `B608` & CodeQL SQLi checks).
* **Safe Output DTOs:** Never return raw ORM objects or `password_hash` from FastAPI routers; always serialize through Pydantic `*Read` schemas.

---

## 3. Frontend Coding Standard â€” TypeScript 7 & React 19

PassDown's frontend follows **TypeScript Strict Mode** and modern **Airbnb React/TypeScript** conventions, enforced automatically on every push via `tsc && vite build`.

### 3.1 Naming Conventions (TypeScript & React)

| Construct | Convention | Good Practice (`PassDown`) | Bad Practice |
|---|---|---|---|
| **Variables & Functions** | `camelCase` (verb-first functions) | `const courseCode = "CSE451";`<br>`function fetchCourseCatalog() {}` | `const CourseCode = "CSE451";`<br>`function course_catalog() {}` |
| **Constants** | `UPPER_SNAKE_CASE` | `const API_BASE_URL = "/api/v1";`<br>`const MAX_PAGE_SIZE = 100;` | `const apiBaseUrl = "/api/v1";` |
| **React Components & Interfaces** | `PascalCase` | `export function CourseListPage() {}`<br>`interface CourseRead { id: number; }` | `export function courseList() {}`<br>`interface course_read {}` |
| **Custom Hooks** | `use` + `PascalCase` | `export function useAuth() {}` | `export function getAuthHook() {}` |
| **Booleans** | `is` / `has` / `can` / `should` | `const isLoading = false;`<br>`const canCreate = member.can_create;` | `const loading = false;`<br>`const flag = true;` |

### 3.2 Layout, Strict Types & Component Structure (TypeScript & React)

#### 1. Formatting & Braces
* **Indentation:** 2 spaces per level.
* **Line Length:** Target `80â€“100` characters.
* **Semicolons & Braces:** Always terminate statements with semicolons; use One True Brace Style (`1tbs`) with curly braces even on single-line conditionals.

```tsx
// Good Practice
export function formatMaterialType(type: MaterialType): string {
  if (type === "past_paper") {
    return "Past Paper";
  }
  return type.charAt(0).toUpperCase() + type.slice(1);
}

// Bad Practice
export function formatMaterialType(type: any)
{
  if (type == "past_paper") return "Past Paper"
  return type
}
```
**Enforced By:** TypeScript `strict: true` (`noImplicitAny`) / ESLint `brace-style`, `curly`, `semi`, `eqeqeq`

#### 2. Strict TypeScript Configuration (`frontend/tsconfig.json`)
Zero `any` escapes in API types or props. All backend DTOs are mirrored in `frontend/src/types/` and verified via `"strict": true`, `"isolatedModules": true`, and `"noEmit": true`.

#### 3. Recommended React Component Member Order
1. Type/Interface definitions (`Props`, local state interfaces)
2. Context & Router hooks (`useAuth`, `useNavigate`, `useParams`)
3. Local state (`useState`) & memoized values (`useMemo`)
4. Side effects (`useEffect`)
5. Event handlers (`handleSubmit`, `handleDelete`)
6. Early return guards (`if (isLoading)`, `if (error)`)
7. Main JSX render tree

#### 4. TSDoc / JSDoc Comments (TypeDoc Compatible)
Document exported components, hooks, and API functions using TSDoc so `npm run docs` (TypeDoc) generates clean frontend HTML reference pages:

```tsx
/**
 * Fetches paginated courses matching an optional search query.
 *
 * @param q - Optional case-insensitive course code or title search term.
 * @param limit - Maximum number of courses to return (default: 50).
 * @returns Paginated list of matching course records from `/api/v1/courses`.
 */
export async function listCourses(q?: string, limit = 50): Promise<PaginatedResponse<CourseRead>> {
  const { data } = await apiClient.get<PaginatedResponse<CourseRead>>("/courses", {
    params: { q: q || undefined, limit },
  });
  return data;
}
```

#### 5. Frontend Security & UI Resilience Rules
* **Centralized API Client (`src/api/client.ts`):** All requests flow through one Axios instance with automatic Bearer header attachment and silent `401` refresh-token rotation / session cleanup.
* **Safe External Links:** Every external study material anchor uses `target="_blank" rel="noopener noreferrer"`.
* **Explicit UI States:** Every data screen renders explicit **Loading**, **Empty**, and **Error (with Retry)** states.
* **Theme Consistency:** Use CSS custom properties (`--bg`, `--surface`, `--accent`, `--text`) rather than hardcoded hex colors inside components so Light and Carbon Dark themes remain cohesive.

---

## 4. Comparison of Industry Coding Standards & Linters

### 4.1 Python Backend Standards Comparison

| Standard / Tool | Pros | Cons |
|---|---|---|
| **PEP 8 + Google Style + Ruff + Bandit *(Selected)*** | â€¢ Ultra-fast Rust-based linter (10â€“100Ã— faster than Flake8/Pylint).<br>â€¢ Combines syntax, unused imports (`F401`), bugbear, and auto-fix (`--fix`) in one tool.<br>â€¢ Pairs seamlessly with Bandit security scanning and Sphinx Google-style docstrings. | â€¢ Requires explicit rule selection (`--select E9,F`) to balance strictness during rapid sprints. |
| **Flake8 + isort + Black** | â€¢ Mature ecosystem with broad plugin support. | â€¢ Requires maintaining 3â€“4 separate tools and config files; slower in CI pipelines. |
| **Pylint** | â€¢ Deep semantic checks and numeric quality score. | â€¢ Slow execution and high false-positive rate on FastAPI/SQLAlchemy dynamic attributes. |

### 4.2 TypeScript / React Frontend Standards Comparison

| Standard / Tool | Pros | Cons |
|---|---|---|
| **TypeScript Strict (`tsc`) + Airbnb React/TS *(Selected)*** | â€¢ Catches type, nullability, and API contract bugs at compile time before runtime.<br>â€¢ Native Vite 8 + React 19 JSX support and zero runtime overhead.<br>â€¢ Pairs cleanly with TypeDoc and GitHub CodeQL JS/TS analysis. | â€¢ Slightly stricter upfront typing effort for beginners. |
| **JavaScript Standard Style** | â€¢ Zero-configuration setup; opinionated defaults. | â€¢ Rigid (no semicolons) and lacks native TypeScript type-checking depth. |
| **Google JavaScript Style Guide** | â€¢ Clean readability rules backed by Google's large codebase. | â€¢ Less widely adopted for modern React 19 + TypeScript component patterns. |

---

## 5. Integrating & Running Our Toolchain Locally & in CI

### Step 1: Backend Setup (Ruff, Bandit & Docstring Coverage)
```powershell
cd backend
python -m pip install --only-binary=:all: -r requirements-dev.txt

# 1. Check PEP 8 / Pyflakes lint errors
python -m ruff check --select E9,F .

# 2. Auto-fix safe formatting & unused import issues
python -m ruff check --fix --select E9,F .

# 3. Run Bandit Medium/High security static analysis
python -m bandit -r api core dependencies models repositories schemas services main.py -ll

# 4. Verify 100.0% Google-style docstring coverage
python -m pytest tests/test_docstring_coverage.py -v
```

### Step 2: Frontend Setup (TypeScript Strict Check & Vite Build)
```powershell
cd frontend
npm install

# Run strict TypeScript compiler check without emitting JS
npm run typecheck

# Run full strict TypeScript check + Vite 8 production bundle
npm run build
```

### Step 3: VS Code Real-Time Enforcement (Recommended Extensions)
Install these official VS Code extensions for instant inline squiggly diagnostics on save:
1. **Ruff** (`charliermarsh.ruff`) â€” live Python linting & auto-fix on save.
2. **Python / Pylance** (`ms-python.vscode-pylance`) â€” real-time type annotation verification.
3. **ESLint** (`dbaeumer.vscode-eslint`) & **Prettier** (`esbenp.prettier-vscode`) â€” live TypeScript/React checks.

```json
// .vscode/settings.json
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  },
  "typescript.tsdk": "frontend/node_modules/typescript/lib"
}
```

### Step 4: Automated CI Enforcement (`.github/workflows/ci.yml` & `codeql.yml`)
Every push to `main`, `develop`, or `feat/**` automatically executes Ruff, Bandit, Pytest (including `test_docstring_coverage.py`), Sphinx build, TypeScript `tsc && vite build`, and GitHub CodeQL (Python + JS/TS). Failing any check blocks merge approval.

---

## 6. Real Enforcement Examples in PassDown

### Example 1: Ruff Catching Unused Imports (`F401`)
```python
# Before (Flagged by Ruff F401 in CI â€” backend/api/v1/admin_ops.py:6)
from fastapi import APIRouter, Depends, HTTPException, Query, Request, Response, Security, status

# After (Clean â€” Passed Ruff with 0 warnings)
from fastapi import APIRouter, Depends, HTTPException, Query, Request, Security, status
```

### Example 2: Bandit Catching Insecure Temporary Path (`B108`)
```python
# Before (Flagged by Bandit B108 Medium Severity â€” backend/core/config.py:16)
return "sqlite:////tmp/passdown.db"

# After (Resolved with Python standard tempfile module)
return f"sqlite:///{Path(tempfile.gettempdir()) / 'passdown.db'}"
```

> **[INSERT SCREENSHOT 5.1: Terminal / VS Code output showing Ruff & Bandit catching a violation before fix]**

> **[INSERT SCREENSHOT 5.2: Clean passing Ruff, Bandit, and `npm run typecheck` output after applying fixes]**

---

## 7. References
1. PEP 8 â€” Style Guide for Python Code: https://peps.python.org/pep-0008/
2. Google Python Style Guide (Docstrings & Conventions): https://google.github.io/styleguide/pyguide.html
3. Astral Ruff Linter & Formatter Documentation: https://docs.astral.sh/ruff/
4. PyCQA Bandit Security Linter Documentation: https://bandit.readthedocs.io/
5. TypeScript Compiler Strict Mode Handbook: https://www.google.com/search?q=https://www.typescriptlang.org/tsconfig/%23strict
6. Airbnb JavaScript & React/TypeScript Style Guide: https://github.com/airbnb/javascript
7. GitHub CodeQL Security Scanning Documentation: https://codeql.github.com/docs/

---
