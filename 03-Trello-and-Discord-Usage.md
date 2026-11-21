# Section 3: Evidence of Trello and Discord Usage

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 3.1 Agile Task Management with Trello
The team used a shared **Trello Board** as the single source of truth for sprint planning, requirement traceability (`FR-01` through `FR-12`), and Definition of Done verification.

### Board Columns & Workflow
1. **Backlog / SRS Requirements:** All 12 functional requirements decomposed into granular backend, frontend, testing, and documentation cards.
2. **In Progress:** Active sprint tasks assigned to individual members (`THE`, `TS`, `MJA`, `SMMI`) with checklist items matching SRS acceptance criteria.
3. **In Review / Testing:** Tasks awaiting Pull Request review, Ruff/Bandit/CodeQL checks, and Pytest verification.
4. **Done:** Completed cards with linked GitHub commits/PRs and verified deployment screenshots.
5. **Deferred / Future:** Out-of-scope features (direct file uploads, live chat, ML search) isolated to prevent scope creep.

> **[INSERT SCREENSHOT 3.1: Full Trello Board showing Backlog, In Progress, Review, and Done columns with member labels]**

> **[INSERT SCREENSHOT 3.2: Sample Trello Card detail showing FR checklist, assigned member, due date, and linked GitHub PR]**

## 3.2 Team Communication & Decision Logs on Discord
The team maintained a dedicated **Discord Server** organized by functional channels to coordinate daily progress, debug integration issues, and document architectural decisions:

* **`#announcements-and-milestones`:** Submission deadlines, sprint goals, and deployment links.
* **`#backend-and-api`:** FastAPI schema contracts, Supabase Session Pooler setup, and RBAC scope alignment.
* **`#frontend-and-ui`:** Swiss Academic Archive theme decisions, responsive layout reviews, and Nielsen heuristic fixes.
* **`#code-review-and-ci`:** GitHub Actions CI alerts, Ruff/Bandit findings, and PR review approvals.

> **[INSERT SCREENSHOT 3.3: Discord server channel list and sprint planning discussion among team members]**

> **[INSERT SCREENSHOT 3.4: Discord technical debugging / PR review coordination thread]**
