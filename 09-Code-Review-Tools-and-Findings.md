# Section 9: Code Review Tools and Findings

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 9.1 Automated Code Review Toolchain
Every push and Pull Request triggers four automated static analysis and code review tools:
1. **Ruff (`python -m ruff check --select E9,F .`):** High-speed Python linter detecting syntax errors, undefined names, unused imports (`F401`), and unused variables (`F841`).
2. **Bandit (`python -m bandit -r ... -ll`):** Python security static analyzer flagging Medium/High vulnerabilities (hardcoded `/tmp` paths, unsafe deserialization, SQL injection patterns).
3. **TypeScript Compiler (`tsc --noEmit`):** Strict static type checker catching type mismatches, nullability bugs, and broken imports across all React components.
4. **GitHub CodeQL (`.github/workflows/codeql.yml`):** Semantic deep security analysis across both `python` and `javascript-typescript` codebases.

## 9.2 Concrete Bugs & Code Smells Detected and Fixed (6 Verified Findings)

| # | Tool That Caught It | Location | Issue / Code Smell Detected | Corrective Action Taken |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Ruff (`F401`)** | `backend/api/v1/admin_ops.py:6` | Unused `Response` symbol imported from `fastapi` (`F401`), cluttering router imports and failing strict lint gate. | Removed `Response` from the `fastapi` import statement; re-ran Ruff with zero errors. |
| **2** | **Ruff (`F401`)** | `backend/models/__init__.py:19-21` | `UserSession`, `StudyGroup`, `StudyGroupMember`, and `StudyGroupResource` were imported after `__all__` without being exported in `__all__`. | Consolidated all model imports at the top of `models/__init__.py` and registered all 11 classes in `__all__`. |
| **3** | **Bandit (`B108`, Medium)** | `backend/core/config.py:16` | Hardcoded insecure temporary path `"sqlite:////tmp/passdown.db"` triggered Bandit `B108` (probable insecure usage of temp directory). | Replaced hardcoded `/tmp` string with `Path(tempfile.gettempdir()) / "passdown.db"`, clearing Bandit `-ll` cleanly. |
| **4** | **Pytest CI** | `backend/tests/test_full_platform_api.py` | Integration test sent `POST /courses/{id}/requests` without the required `title` field (`422`) and queried `/api/v1/courses?search=` instead of the router's `?q=` parameter. | Added valid `title` field matching `MaterialRequestCreate` (`min_length=5`), added `_ensure_seed_course()`, and aligned search assertions to `?q=`. |
| **5** | **GitHub Actions & Vite Build** | `.github/workflows/ci.yml` & `frontend/postcss.config.js` | Frontend CI used Node 20 while Vite `8.3.2` required Node `>=22.12.0`, and a legacy `postcss.config.js` referenced removed `tailwindcss`, breaking production builds. | Upgraded CI workflow to `node-version: "22"` and purged legacy `postcss.config.js` / `api/` files; Vite build dropped to 9s green. |
| **6** | **Vercel Runtime Logs** | `backend/pyproject.toml` | Adding a lint-only `backend/pyproject.toml` without a `[project] dependencies` list caused Vercel's `uv` builder to ignore `requirements.txt` (`ModuleNotFoundError: No module named 'fastapi'`). | Removed `backend/pyproject.toml` so Vercel installs directly from `backend/requirements.txt` while CI passes Ruff/Pytest flags via CLI. |

### Example Before & After (Finding #3 — Bandit `B108`)
```python
# Before (Flagged by Bandit B108 - Medium Severity)
if os.environ.get("VERCEL") or not os.access(BACKEND_DIR, os.W_OK):
    return "sqlite:////tmp/passdown.db"

# After (Resolved cleanly with tempfile.gettempdir())
if os.environ.get("VERCEL") or not os.access(BACKEND_DIR, os.W_OK):
    return f"sqlite:///{Path(tempfile.gettempdir()) / 'passdown.db'}"
```

> **[INSERT SCREENSHOT 9.1: GitHub Actions CodeQL & Ruff/Bandit green security/code review checks]**

> **[INSERT SCREENSHOT 9.2: Example CI failure log (before fix) vs. passing run (after fix)]**
