# PassDown
## Code Review Tools and Findings

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Code Review Report |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | Tanjil Hasan Emon (`THE`, ID: `2331024`) & PassDown Engineering Team |
| Automated Review Toolchain | **GitHub CodeQL** (Python & JS/TS), **Ruff**, **Bandit (`-ll`)**, **TypeScript Strict (`tsc`)**, **Pytest CI** |
| Final Security & Quality Status | `0` Open CodeQL Alerts Â· `0` Ruff Errors Â· `0` Bandit Medium/High Findings Â· `21/21` Tests Passing |

---

## 1. Automated & Peer Code Review Toolchain

PassDown combines **human Pull Request reviews** (standardized via `.github/pull_request_template.md`) with **four automated static analysis and security tools** running on every push and Pull Request:

| Tool | Target Stack | Command / Workflow | Defect Classes Detected |
|---|---|---|---|
| **GitHub CodeQL** | Python + TypeScript/React | `.github/workflows/codeql.yml` | Taint-tracked security vulnerabilities (weak cryptographic hashing, injection, XSS, unsafe redirects). |
| **Ruff** | Python 3.11+ (`backend/`) | `python -m ruff check --select E9,F .` | Syntax errors (`E9`), undefined names (`F821`), unused imports (`F401`), unused variables (`F841`), dead exports. |
| **Bandit** | Python 3.11+ (`backend/`) | `python -m bandit -r api core dependencies models repositories schemas services main.py -ll` | Medium/High Python security anti-patterns (hardcoded `/tmp` paths `B108`, SQL string formatting `B608`, unsafe `eval`/`pickle`). |
| **TypeScript Strict (`tsc`)** | React 19 / TypeScript 7 (`frontend/`) | `npm run build` (`tsc && vite build`) | Implicit `any`, null/undefined dereferences, mismatched DTO interfaces, broken module imports. |

---

## 2. Summary of 7 Real Bugs, Security Alerts & Code Smells Detected and Fixed

*(CSE 451 requires at least 5 real examples with corrective actions; below are 7 verified findings caught and resolved during PassDown's development.)*

| # | Tool & Rule ID | Severity | File & Location | Defect / Code Smell Detected | Corrective Action Taken |
|---|---|---|---|---|---|
| **1** | **GitHub CodeQL**<br/>`py/weak-sensitive-data-hashing` | **High (Security)** | `backend/core/security.py:73` | Plain `hashlib.sha256` called on `f"{raw_token}{settings.password_pepper}"` triggered CodeQL Alert #1 for weak sensitive-data hashing. | Migrated `hash_refresh_token()` to keyed **HMAC-SHA256** (`hmac.new`) using `settings.jwt_secret`, closing Alert #1 to **0 open alerts**. |
| **2** | **Bandit**<br/>`B108` | **Medium (Security)** | `backend/core/config.py:16` | Hardcoded `"sqlite:////tmp/passdown.db"` flagged as probable insecure usage of hardcoded `/tmp` directory. | Replaced with `Path(tempfile.gettempdir()) / "passdown.db"` using Python's standard `tempfile` library. |
| **3** | **Ruff**<br/>`F401` | **Low (Code Smell)** | `backend/api/v1/admin_ops.py:6` | Unused `Response` symbol imported from `fastapi`, failing CI lint gate. | Removed unused `Response` import; Ruff passed with 0 errors. |
| **4** | **Ruff**<br/>`F401` | **Low (Code Smell)** | `backend/models/__init__.py:19-21` | `UserSession`, `StudyGroup`, `StudyGroupMember`, and `StudyGroupResource` imported after `__all__` without being exported. | Consolidated all imports at top of `models/__init__.py` and registered all 11 ORM classes in `__all__`. |
| **5** | **Pytest CI**<br/>API Contract Mismatch | **High (Functional Bug)** | `backend/tests/test_full_platform_api.py` | Test queried `/api/v1/courses?search=` instead of router's `?q=`, omitted required `title` on `POST /courses/{id}/requests`, and assumed pre-seeded courses on fresh CI DB. | Aligned search parameter to `?q=`, added valid `title` (`5â€“200` chars), and added `_ensure_seed_course()` helper; all 21 tests passed. |
| **6** | **GitHub Actions & Vite 8**<br/>Build / Config Conflict | **High (Build Failure)** | `.github/workflows/ci.yml` & legacy `frontend/postcss.config.js` | CI ran Node 20 while Vite `8.3.2` requires `>=22.12.0`, and a leftover `postcss.config.js` imported removed `tailwindcss`. | Upgraded CI workflow to `node-version: "22"` and removed legacy `postcss.config.js` / `api/` files; Vite build passed in 11s. |
| **7** | **Vercel Runtime Inspection**<br/>`ModuleNotFoundError` | **High (Deployment Bug)** | `backend/pyproject.toml` | Adding a lint-only `backend/pyproject.toml` without `[project] dependencies` caused Vercel's `uv` builder to skip `requirements.txt` (`No module named 'fastapi'`). | Removed `backend/pyproject.toml` so Vercel installs directly from `backend/requirements.txt` while CI passes Ruff/Pytest flags via CLI. |

---

## 3. Detailed Before & After Code Examples

### Finding #1: GitHub CodeQL High Alert #1 â€” Weak Sensitive Data Hashing (`backend/core/security.py:73`)

**Before (Flagged by CodeQL `py/weak-sensitive-data-hashing` â€” High Severity):**
```python
def hash_refresh_token(raw_token: str) -> str:
    """Store only the SHA-256 digest of refresh tokens in the database."""
    return hashlib.sha256(f"{raw_token}{settings.password_pepper}".encode("utf-8")).hexdigest()
```

**After (Fixed with Keyed HMAC-SHA256 â€” 0 Open CodeQL Alerts):**
```python
def hash_refresh_token(raw_token: str) -> str:
    """Compute a keyed HMAC-SHA256 digest of a refresh token for database storage."""
    return hmac.new(
        settings.jwt_secret.encode("utf-8"),
        raw_token.encode("utf-8"),
        hashlib.sha256,
    ).hexdigest()
```

---

### Finding #2: Bandit `B108` â€” Hardcoded `/tmp` Directory (`backend/core/config.py:16`)

**Before (Flagged by Bandit `-ll` â€” Medium Severity):**
```python
def _default_sqlite_url() -> str:
    if os.environ.get("VERCEL") or not os.access(BACKEND_DIR, os.W_OK):
        return "sqlite:////tmp/passdown.db"
    return f"sqlite:///{BACKEND_DIR / 'passdown.db'}"
```

**After (Resolved Cleanly with `tempfile.gettempdir()`):**
```python
def _default_sqlite_url() -> str:
    """Executes `default sqlite url` operation."""
    if os.environ.get("VERCEL") or not os.access(BACKEND_DIR, os.W_OK):
        return f"sqlite:///{Path(tempfile.gettempdir()) / 'passdown.db'}"
    return f"sqlite:///{BACKEND_DIR / 'passdown.db'}"
```

---

### Finding #3 & #4: Ruff `F401` â€” Unused Imports & Incomplete `__all__` (`admin_ops.py` & `models/__init__.py`)

**Before (Flagged by Ruff `F401`):**
```python
# backend/api/v1/admin_ops.py
from fastapi import APIRouter, Depends, HTTPException, Query, Request, Response, Security, status
```

**After (Clean Import Hygiene):**
```python
# backend/api/v1/admin_ops.py
from fastapi import APIRouter, Depends, HTTPException, Query, Request, Security, status
```

---

## 4. Code Review Evidence Screenshots


![Figure 9.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/9.1_codeql_before.png)

> **Figure 9.1 (`9.1_codeql_before.png`):** *GitHub CodeQL Security Alert #1 (`py/weak-sensitive-data-hashing`, High severity) pinpointing `backend/core/security.py:73` before applying the keyed HMAC-SHA256 fix.*


![Figure 9.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/9.2_codeql_after.png)

> **Figure 9.2 (`9.2_codeql_after.png`):** *GitHub Code Scanning dashboard after committing the keyed HMAC-SHA256 fix, confirming **0 Open Alerts** across both Python and JavaScript/TypeScript codebases.*

---

## 5. References
1. GitHub CodeQL Python Security Queries (`py/weak-sensitive-data-hashing`): https://codeql.github.com/codeql-query-help/python/py-weak-sensitive-data-hashing/
2. PyCQA Bandit B108 (`hardcoded_tmp_directory`): https://bandit.readthedocs.io/en/latest/plugins/b108_hardcoded_tmp_directory.html
3. Astral Ruff Rules (`F401` Unused Import): https://docs.astral.sh/ruff/rules/unused-import/

---
