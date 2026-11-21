# Section 10: Evidence of Usage of Git and CI/CD

**Project:** PassDown — Academic Resource-Sharing Platform  
**Repository:** [github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform](https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform)

## 10.1 Git Branching & Commit Workflow
* **Protected Integration Branch (`main`):** Always deployable; automatically synced to Vercel Services on every green push.
* **Feature & Fix Commits:** Conventional Commit prefixes (`feat:`, `fix:`, `test:`, `docs:`, `chore:`) keep version history readable and traceable to SRS requirements.
* **Pull Request Template (`.github/pull_request_template.md`):** Standardizes PR descriptions with linked SRS requirement IDs, testing checklist, and code review verification.

## 10.2 Automated CI/CD & Security Pipelines
Every push triggers **5 automated checks** visible directly on GitHub commits and PRs:

1. **PassDown CI Pipeline — Backend (`ci.yml`):** Installs `requirements-dev.txt`, runs **Ruff**, **Bandit (`-ll`)**, **Pytest with coverage (`--cov=.`)**, and builds **Sphinx HTML docs**.
2. **PassDown CI Pipeline — Frontend (`ci.yml`):** Sets up **Node.js 22**, installs npm packages, and runs strict **TypeScript (`tsc`) + Vite 8 production build**.
3. **CodeQL Automated Code Review — Python (`codeql.yml`):** Static security analysis on all Python source files.
4. **CodeQL Automated Code Review — JavaScript/TypeScript (`codeql.yml`):** Static security analysis on all React/TypeScript files.
5. **Vercel Services Deployment (`vercel.json`):** Builds and deploys both the FastAPI backend (`/api/*`) and Vite frontend (`/*`) onto a single production HTTPS domain backed by Supabase PostgreSQL.

> **[INSERT SCREENSHOT 10.1: GitHub repository commit history showing Conventional Commits and team activity]**

> **[INSERT SCREENSHOT 10.2: GitHub Branches / Pull Requests view]**

> **[INSERT SCREENSHOT 10.3: All 5 Green Checks on GitHub (Backend CI, Frontend CI, CodeQL Python, CodeQL JS/TS, Vercel Deployment)]**
