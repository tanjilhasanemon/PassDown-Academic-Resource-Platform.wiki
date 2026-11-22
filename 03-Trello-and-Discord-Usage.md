# PassDown
## Evidence of Trello and Discord Usage

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Collaboration Evidence |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | S M Mashraful Islam (`SMMI`, ID: `2230836`) & Tanjil Hasan Emon (`THE`, ID: `2331024`) |
| Collaboration Tools | **Trello** (Kanban Sprint & FR Traceability) & **Discord** (Async Standups, Technical Reviews & Decisions) |
| Repository | `https://github.com/tanjilhasanemon/PassDown-Academic-Resource-Platform` |

---

## 1. Collaboration Methodology Overview

To coordinate a 4-developer full-stack team across parallel backend, frontend, QA, and documentation tracks without merge collisions or scope creep, PassDown adopted a lightweight **Agile Scrum / Kanban** workflow backed by two dedicated collaboration platforms:

* **Trello** serves as the **single source of truth for task status and SRS traceability** (`FR-01` through `FR-12`). No requirement is marked `Done` until its acceptance checklist, automated CI checks, and Pull Request links are attached to its card.
* **Discord** serves as the **real-time and asynchronous engineering communication hub** for daily standups, API contract alignment, bug triage, Nielsen usability critiques, and architectural decision logs.

---

## 2. Agile Task & Sprint Tracking with Trello

### 2.1 Kanban Board Architecture (5 Lists)

| Trello List | Purpose | Entry / Exit Policy |
|---|---|---|
| **1. Backlog / SRS Requirements** | Holds all decomposed user stories (`FR-01`â€“`FR-12`), NFR tasks, and documentation milestones. | Every card must cite its SRS ID, owner label (`THE`, `TS`, `MJA`, `SMMI`), and acceptance checklist. |
| **2. In Progress** | Active development tasks currently being implemented by a team member. | Maximum 2 active cards per member to prevent context-switching bottlenecks. |
| **3. In Review / Testing** | Completed implementations awaiting peer review, Ruff/Bandit/CodeQL checks, and Pytest verification. | Must include a linked GitHub commit or Pull Request URL. |
| **4. Done** | Verified, merged, and deployed deliverables. | Requires passing GitHub Actions CI + CodeQL and live verification on Vercel. |
| **5. Deferred / Future** | Explicitly out-of-scope ideas (direct file hosting, real-time chat, AI search, payments). | Prevents mid-semester scope creep while documenting future roadmap ideas. |

### 2.2 Sprint Execution & Requirement Ownership

| Sprint | Focus Area | Key Trello Deliverables Completed |
|---|---|---|
| **Sprint 1** | Requirements, Design & Auth Core | SRS v1.0 & SDS v1.0, ECB architecture setup, `FR-01`â€“`FR-03` (Argon2id, JWT, rotating refresh tokens, course catalogue search `?q=`). |
| **Sprint 2** | Catalogue Admin & Moderation | `FR-04`â€“`FR-09` (Course CRUD, Core Materials CRUD, pending Contributions workflow, Admin moderation queue, owner-only edit/withdraw). |
| **Sprint 3** | Requests, Study Groups & Admin Hub | `FR-10`â€“`FR-12` (Material Requests fulfillment, Collaborative Study Groups with `can_create`/`can_edit`/`can_assign` RBAC, Admin Audit Logs & Security Overview). |
| **Sprint 4** | CI/CD, Security, Usability & Final Docs | Ruff/Bandit/CodeQL zero-alert hardening, Vercel Services + Supabase PostgreSQL deployment, Nielsen's 10 Heuristics UI upgrade, 12-section Wiki & Final Report. |

### 2.3 Trello Evidence Screenshots


![Figure 3.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/3.1_trello_board.png)

> **Figure 3.1 (`3.1_trello_board.png`):** *PassDown Trello Kanban Board illustrating task progression from Backlog through In Progress, In Review / Testing, and Done with color-coded team member labels (`THE`, `TS`, `MJA`, `SMMI`).*


![Figure 3.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/3.2_trello_card.png)

> **Figure 3.2 (`3.2_trello_card.png`):** *Detailed view of an individual PassDown FR card displaying the SRS acceptance-criteria checklist, assigned member, due date, and linked GitHub Pull Request / commit evidence.*

---

## 3. Team Communication & Decision Logs on Discord

### 3.1 Structured Discord Server Architecture (4 Categories, 8 Channels)

| Category | Channel | Engineering Purpose |
|---|---|---|
| **ðŸ“Œ PROJECT HUB** | `#announcements-and-deadlines` | Team Lead milestone broadcasts, submission deadlines (Nov 28, 2026), live Vercel URL, and release sign-offs. |
| **ðŸ“Œ PROJECT HUB** | `#general-standups` | Concise async check-ins (*Done / Needs Modification / Next*) keeping all four members aligned. |
| **âš™ï¸ ENGINEERING & DEV** | `#backend-and-api` | FastAPI schema contracts (`/api/v1/*`), ECB layering reviews, Supabase Session Pooler configuration, and RBAC edge cases. |
| **âš™ï¸ ENGINEERING & DEV** | `#frontend-and-ui-ux` | Swiss Academic Archive Light/Carbon Dark design reviews, responsive mobile (`375px`) checks, and Nielsen's 10 Heuristics critiques. |
| **âš™ï¸ ENGINEERING & DEV** | `#code-review-and-ci` | GitHub Actions CI status updates, Ruff/Bandit/CodeQL findings, and PR review requests. |
| **ðŸ“‹ DOCUMENTATION & QA** | `#srs-sds-and-wiki` | Coordinating all 12 GitHub Wiki pages, Sphinx (`docs/build/html`), TypeDoc (`docs/frontend-docs`), and the Google Classroom Final Report. |
| **ðŸ“‹ DOCUMENTATION & QA** | `#testing-and-bug-reports` | Structured QA bug reports (Page/Endpoint, Role Tested, Expected vs. Actual, Screenshot) and Pytest coverage tracking. |
| **ðŸ—‚ï¸ TASK TRACKING** | `#trello-and-sprint-sync` | Linking Trello card updates to GitHub PRs and scheduling final live demonstration rehearsals. |

### 3.2 Key Engineering Decisions Coordinated on Discord
1. **Database Connectivity Decision (`#backend-and-api`):** Diagnosed Vercel's IPv6 connection failure with Supabase Direct URLs and standardized production `DATABASE_URL` on Supabase's IPv4 **Session Pooler** (port `5432`) with `prepare_threshold=None`.
2. **Security Hardening Decision (`#code-review-and-ci`):** Reviewed GitHub CodeQL High Alert #1 (`py/weak-sensitive-data-hashing` on `backend/core/security.py:73`) and agreed to migrate refresh-token digests to keyed **HMAC-SHA256**, closing the alert cleanly.
3. **Usability Upgrade Decision (`#frontend-and-ui-ux`):** Conducted a team walkthrough against Jakob Nielsen's 10 Heuristics and added Breadcrumbs (`H3`), Quick Orientation Strip & removable Active Filter Chips (`H1`/`H3`/`H6`), one-click Copy Link (`H7`), ConfirmModal dialogs before deletions (`H5`), plain-language error recovery (`H9`), and a `?` Help & Shortcuts modal (`H10`).

### 3.3 Discord Evidence Screenshots


![Figure 3.3](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/3.3_discord_channels.png)

> **Figure 3.3 (`3.3_discord_channels.png`):** *PassDown Discord server channel organization across 4 engineering categories alongside the Team Lead milestone coordination message in `#announcements-and-deadlines`.*


![Figure 3.4](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/3.4_discord_debug.png)

> **Figure 3.4 (`3.4_discord_debug.png`):** *Active technical discussion and improvement feedback thread among team members coordinating UI/API refinements and QA verification.*

---

## 4. Traceability Between Trello, Discord, and GitHub

| Workflow Stage | Trello Action | Discord Action | GitHub Action |
|---|---|---|---|
| **1. Planning** | Create FR card in `Backlog` with checklist | Align on API schema & UI wireframe | Open branch / PR from template |
| **2. Implementation** | Move card to `In Progress` | Post standup & debug blockers | Push Conventional Commits (`feat:`, `fix:`) |
| **3. Verification** | Move card to `In Review / Testing` | Request peer review in `#code-review-and-ci` | Pass Ruff, Bandit, Pytest, `tsc`, CodeQL |
| **4. Release** | Attach PR/commit link & move to `Done` | Announce live Vercel update | Auto-deploy on Vercel Services |

---
