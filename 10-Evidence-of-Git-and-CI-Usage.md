# PassDown
## Evidence of Usage of Git and Continuous Integration (CI/CD)

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Version Control & CI/CD Evidence |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Author | Tanjil Hasan Emon (`THE`, ID: `2331024`) |
| Main Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |
| Live Deployment | `https://passdown-academic-resource-platform.vercel.app/` |
| CI/CD & Security Workflows | `.github/workflows/ci.yml`, `.github/workflows/codeql.yml`, `vercel.json` |

---

## 1. Git Version Control & Branching Strategy

PassDown uses **Git** and **GitHub** to maintain a clean, auditable, reversible engineering history across all 4 team members:

### 1.1 Branching & Integration Model
* **`main` (Production Integration Branch):** Always kept in a deployable, CI-verified state. Every push to `main` automatically triggers GitHub Actions quality gates, CodeQL security scans, and Vercel Services deployment.
* **Feature & Documentation Branches (`feat/*`, `docs/*`, `develop`):** Used to isolate new features, refactoring passes, and documentation updates before merging via Pull Request.
* **Dedicated GitHub Wiki Repository (`.wiki.git`):** All 12 CSE 451 documentation sections (`01-...` through `12-...`, `Home.md`, `_Sidebar.md`) are version-controlled cleanly in Git alongside the main codebase.

### 1.2 Conventional Commit Standard
Every commit follows the **Conventional Commits** specification so version history is immediately scannable and traceable to SRS requirements and code-review fixes:

| Prefix | Purpose | Real PassDown Commit Examples |
|---|---|---|
| `feat:` | New user-facing feature or UI enhancement | `feat: expand IUB demo seed data, update README, and clean scratch dirs`<br/>`feat(ui): add orientation strip, filter chips, copy link, and confirm modals` |
| `fix:` | Bug fix, security patch, or deployment repair | `fix: resolve Ruff, Bandit, Pytest, and Node 22 CI checks`<br/>`fix: remove backend/pyproject.toml so Vercel installs requirements.txt`<br/>`fix(security): use HMAC-SHA256 for refresh token digest (CodeQL #1)` |
| `test:` | Automated test additions or fixes | `test: seed default course on fresh CI database`<br/>`test: use q query parameter for course search tests` |
| `docs:` | SRS, SDS, Wiki, and README updates | `docs: revise GitHub Wiki with complete 12 CSE 451 sections` |
| `chore:` | Repo hygiene & legacy cleanup | `chore: remove legacy files and sync clean PassDown build` |

### 1.3 Pull Request Governance (`.github/pull_request_template.md`)
Every Pull Request uses a standardized repository template requiring:
1. Summary of changes and linked SRS requirement ID (`FR-01`â€“`FR-12`).
2. Confirmation that local Ruff, Bandit, Pytest, and `npm run typecheck` checks passed.
3. Security and UI verification (no committed `.env` secrets, responsive desktop/mobile check).

---

## 2. Automated CI/CD & Security Pipeline Architecture

```mermaid
flowchart LR
    Dev["Developer Push / PR<br/>(main, develop, feat/**, docs/**)"] --> GHA["GitHub Actions Trigger"]

    subgraph CI["PassDown CI Pipeline (.github/workflows/ci.yml)"]
        BE["Backend Job (Python 3.11)<br/>1. Ruff Lint (--select E9,F)<br/>2. Bandit Security (-ll)<br/>3. Pytest + Coverage (21 tests, 100% docstrings)<br/>4. Sphinx HTML Docs Build"]
        FE["Frontend Job (Node.js 22)<br/>1. npm install<br/>2. TypeScript Strict (tsc)<br/>3. Vite 8 Production Bundle"]
    end

    subgraph Sec["CodeQL Security (.github/workflows/codeql.yml)"]
        CQL1["CodeQL Analyze (Python)"]
        CQL2["CodeQL Analyze (JavaScript/TypeScript)"]
    end

    GHA --> BE & FE & CQL1 & CQL2
    BE & FE & CQL1 & CQL2 -->|"All 4 Checks Green"| Deploy["Vercel Services Deployment (vercel.json)<br/>FastAPI (/api/*) + Vite SPA (/*) + Supabase PostgreSQL"]
```

### CI/CD Pipeline Verification Summary

| Workflow / Job | Runtime | Verification Commands | Typical Duration |
|---|---|---|---|
| **Backend Code Review, Unit Tests & Sphinx Docs** | `ubuntu-latest` / Python `3.11` | `ruff check --select E9,F .` Â· `bandit -r ... -ll` Â· `pytest -v --cov=.` Â· `sphinx-build -b html` | ~41s |
| **Frontend TypeScript Check & Vite Build** | `ubuntu-latest` / Node.js `22` | `npm install` Â· `npm run build` (`tsc && vite build`) | ~11s |
| **CodeQL Automated Code Review (Python)** | GitHub Security Runner | Semantic vulnerability & taint analysis across `backend/` | ~58s |
| **CodeQL Automated Code Review (JS/TS)** | GitHub Security Runner | Semantic XSS, injection & client security scan across `frontend/` | ~60s |
| **Vercel Services Production Build** | Vercel `iad1` (`vercel.json`) | Builds `backend` (FastAPI `main:app`) + `frontend` (Vite) onto one HTTPS URL | ~45s |

---

## 3. Git & CI/CD Evidence Screenshots


![Figure 10.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/10.1_git_commits.png)

> **Figure 10.1 (`10.1_git_commits.png`):** *GitHub commit log on `main` demonstrating Conventional Commits (`feat:`, `fix:`, `test:`, `chore:`), clear engineering progression, and verified green checkmarks.*


![Figure 10.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/10.2_git_branches_prs.png)

> **Figure 10.2 (`10.2_git_branches_prs.png`):** *GitHub repository branch and Pull Request history demonstrating collaborative version control.*


![Figure 10.3](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/10.3_ci_all_green.png)

> **Figure 10.3 (`10.3_ci_all_green.png`):** *GitHub Actions run confirming all automated CI/CD jobs (Backend Ruff/Bandit/Pytest/Sphinx, Frontend `tsc`/Vite, CodeQL Python, and CodeQL JS/TS) passing cleanly.*

---

## 4. References
1. Conventional Commits v1.0.0 Specification: https://www.conventionalcommits.org/
2. GitHub Actions Workflow Documentation: https://docs.github.com/en/actions
3. Vercel Services & Multi-Service Configuration: https://vercel.com/docs

---
