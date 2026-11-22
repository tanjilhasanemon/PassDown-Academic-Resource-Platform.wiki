# PassDown
## UI Design Specification (Aligned with Nielsen's 10 Usability Heuristics)

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production & Heuristic-Driven UI Blueprint |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | Tanjil Sarkar (`TS`, ID: `2312026`) & Tanjil Hasan Emon (`THE`, ID: `2331024`) |
| Design System | Swiss Academic Archive (Light Archival Stone & Carbon Dark Themes) |
| Usability Baseline | Jakob Nielsen & Rolf Molich â€” *10 Usability Heuristics for User Interface Design* |

---

## 1. Design Philosophy & Visual Identity

PassDown is designed as a **Swiss Academic Archive** â€” a high-clarity, low-clutter editorial interface built for rapid scanning during IUB course advising and exam preparation. Rather than decorative clutter, every visual token, layout grid, badge, and interaction pattern is intentionally engineered to satisfy **Jakob Nielsen's 10 Usability Heuristics** (`H1`â€“`H10`) and **WCAG 2.1 AA** accessibility standards (`NFR-06`, `NFR-07`).

### 1.1 Design Tokens (Color Palette & Typography)

| Token Role | Light Theme (Archival Stone) | Dark Theme (Carbon) | Usage & Accessibility Rationale |
|---|---|---|---|
| **Page Canvas (`--bg`)** | `#F5F4F0` | `#0B0C0E` | Soft, glare-free archival background reducing eye strain during long study sessions (**H8**). |
| **Card Surface (`--surface`)** | `#FFFFFF` | `#14161A` | Clear figure-ground elevation separating interactive course cards and forms from the page canvas (**H8**). |
| **Primary Accent (`--accent`)** | `#0F5338` (Forest Emerald) | `#34D399` | High-contrast primary actions, active navigation states, and brand identity (`>= 7:1` contrast ratio). |
| **Primary Text (`--text`)** | `#181A18` | `#F3F4F6` | High-legibility body copy and headings (`Plus Jakarta Sans`). |
| **Semantic Status Badges** | Approved `#0F5338`, Pending `#B45309`, Rejected/Error `#B91C1C`, Open `#1D4ED8` | High-contrast dark-mode tints | Immediate visual recognition of system state without reading dense prose (**H1**, **H4**, **H6**). |
| **Typography Pairing** | **UI:** `Plus Jakarta Sans` (400/600/700)<br/>**Code/Meta:** `JetBrains Mono` | Same | Monospace course codes (`CSE451`, `CSE309`) and counts accelerate visual scanning (**H2**, **H6**). |

### 1.2 Responsive Breakpoints (`NFR-07`)
* **Desktop (`>= 1200px`):** Persistent left Department/Level filter sidebar + multi-column Course Card Grid or structured Table view.
* **Tablet (`768px â€“ 1199px`):** Collapsible filter bar + 2-column responsive grid with touch-friendly `44px` tap targets.
* **Mobile (`375px â€“ 767px`):** Single-column stacked layout, compact top navigation bar, horizontally scrollable filter pills, and zero horizontal page overflow.

---

## 2. Information Architecture & Role-Based Navigation Map

PassDown adapts navigation dynamically to the active user's role (**H8: Aesthetic and Minimalist Design** â€” hiding Admin controls from Guests and Students while maintaining consistent layout anchors across every screen for **H4: Consistency and Standards**):

```mermaid
flowchart TB
    Nav["Persistent Top Navigation Bar<br/>(Logo | Catalog | Groups* | Dashboard* | Admin** | About | Live Online/Offline Pill | Theme Toggle | Auth)"]

    Nav --> Pub["Public Routes (Guest, Student, Admin)"]
    Nav --> Auth["Authentication Routes"]
    Nav --> Stu["Authenticated Student Routes (*)"]
    Nav --> Adm["Admin Hub Routes (**)"]

    Pub --> P1["/ â€” Course Catalog<br/>(?q= search, Dept/Level sidebar, Grid/Table)"]
    Pub --> P2["/courses/:id â€” Course Detail Hub<br/>(Core Materials | Approved Contributions | Requests)"]
    Pub --> P3["/about â€” Platform Guide & Help (H10)"]

    Auth --> A1["/login â€” Sign In + Recovery Guidance"]
    Auth --> A2["/register â€” Student Sign Up + Inline Validation"]

    Stu --> S1["/dashboard â€” Profile, Password, Sessions & Own Items"]
    Stu --> S2["/groups â€” Collaborative Study Groups (RBAC)"]

    Adm --> D1["/admin â€” Moderation Queue & Platform Overview"]
    Adm --> D2["/admin/courses & /admin/materials â€” Catalogue CRUD"]
    Adm --> D3["/admin â€” Users, Groups, Audit Logs & Security Tabs"]
```

---

## 3. Representative Application Screens & Heuristic Mapping

### Screen 1: Public Course Catalog (`/`)
* **Purpose:** Entry point allowing any visitor (without login) to discover IUB courses, search by code/title (`/` keyboard shortcut), filter by Department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`) and Course Level (`100`â€“`400`), sort dynamically, and switch between Card Grid and Table views.
* **Interactive States:** Loading skeletons while fetching; live `Online`/`Offline` API indicator; `"Showing X/Y"` counter; clear empty state with one-click **Reset Filters** button; plain-language error banner with **Retry** button.
* **Nielsen Heuristics Applied:** **H1** (Live status pill & counts), **H2** (IUB course codes & semesters), **H3** (One-click filter reset), **H6** (Visible sidebar filters & `/` shortcut badge), **H7** (Grid/Table toggle, sort, keyboard accelerator), **H8** (Minimalist archival hierarchy).

[7.1_catalog_light.png]
![Figure 7.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.1_catalog_light.png)

> **Figure 7.1:** *Public Course Catalog (/) in Light Mode with Orientation Strip and Active Filter Chips.*

### Screen 2: Course Detail Hub (`/courses/:id`)
* **Purpose:** Unified workspace for a single course (`CSE451 â€” Software Engineering`) organized into three tabbed sections: **Core Materials** (admin-verified), **Community Contributions** (`approved` only), and **Material Requests** (`open` / `fulfilled`).
* **Interactive States:** Material-type filter pills (`All`, `Slides`, `Notes`, `Past Paper`, `Book`, `Other`); external links clearly marked with new-tab icons (`rel="noopener noreferrer"`); authenticated Student action drawers for submitting Contributions (`pending` notice) or Requests.
* **Nielsen Heuristics Applied:** **H1** (`Pending` / `Approved` / `Open` / `Fulfilled` badges), **H2** (Academic resource categories), **H5** (URL scheme validation before submit), **H6** (Visible type filter pills), **H8** (Clear separation between official Core Materials and peer Contributions).

[7.2_course_detail.png]
![Figure 7.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.2_course_detail.png)

> **Figure 7.2:** *Course Detail page (CSE451) showing Breadcrumbs, Core Materials, and Copy Link buttons.*

### Screen 3: Authentication â€” Sign In (`/login`) & Register (`/register`)
* **Purpose:** Frictionless onboarding and login with inline validation, password visibility toggle, clear password policy hints, and plain-language recovery messages (e.g., invalid credentials, duplicate email, or temporary lockout guidance).
* **Nielsen Heuristics Applied:** **H3** (Easy switch between Login/Register and back to Catalog), **H5** (Inline validation & disabled submit state while pending), **H9** (Plain-language error alerts explaining how to fix the input â€” never raw HTTP error codes).

[7.3_auth_login.png]
![Figure 7.3](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.3_auth_login.png)

> **Figure 7.3:** *PassDown Sign In screen with accessible labels and validation.*

### Screen 4: Student Personal Dashboard (`/dashboard`)
* **Purpose:** Self-service hub powered by `/api/v1/me*` displaying profile identity, display-name editor, password change form, active login sessions list (browser, IP, timestamp) with **Revoke Session** controls, and tables of the student's own Contributions (edit/withdraw while `pending`) and Requests (fulfill/delete).
* **Nielsen Heuristics Applied:** **H1** (Live status of pending vs. approved submissions & active sessions), **H3** (Withdraw pending contribution & revoke forgotten device sessions), **H5** (Confirmation dialog before withdrawing or revoking).

[7.4_student_dashboard.png]
![Figure 7.4](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.4_student_dashboard.png)

> **Figure 7.4:** *Student Workspace (/dashboard) displaying Profile, Active Sessions, and personal submissions.*

### Screen 5: Collaborative Study Groups (`/groups`)
* **Purpose:** Course-linked study group workspaces displaying group members, explicit permission badges (`Create`, `Edit`, `Assign`), and shared study resources with status toggles (`Open` / `Done`) and member assignment.
* **Nielsen Heuristics Applied:** **H1** (Clear role/permission badges per member), **H4** (Consistent card layout matching Course Detail), **H5** (Disabled/hidden mutation buttons for members lacking `can_create`/`can_edit` permissions).

[7.5_study_groups.png]
![Figure 7.5](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.5_study_groups.png)

> **Figure 7.5:** *Collaborative Study Groups (/groups) with per-member Create, Edit, and Assign permissions.*

### Screen 6: Admin Hub â€” Moderation, Courses, Users & Audit Logs (`/admin`)
* **Purpose:** Role-restricted governance dashboard enabling Admins to approve/reject pending contributions in one click, manage Courses and Core Materials, search/ban/unban/promote users, inspect Security Overview telemetry, and export CSV audit trails.
* **Nielsen Heuristics Applied:** **H1** (Pending moderation counters & live telemetry), **H5** (Confirmation modals before delete/ban/purge + server-enforced self-demotion guard), **H7** (Bulk operations, search/role/status filters, one-click CSV export), **H8** (Tabbed workspace preventing cognitive overload).

[7.6_admin_hub.png]
![Figure 7.6](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.6_admin_hub.png)

> **Figure 7.6:** *Admin Hub (/admin) Moderation Queue, User Management, and Audit Logs.*

### Screen 7: Carbon Dark Mode & Mobile Responsive View (`375px`)
* **Purpose:** Verifies WCAG contrast compliance in Carbon Dark Mode (`#0B0C0E`) and ergonomic single-column touch usability on mobile viewports with zero horizontal scrolling.
* **Nielsen Heuristics Applied:** **H3 & H7** (User-controlled Light/Dark theme preference persisted cleanly), **H4** (Identical component hierarchy across themes and viewports), **H8** (Clean mobile spacing).

[7.7_dark_and_mobile.png]
![Figure 7.7](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/7.7_dark_and_mobile.png)

> **Figure 7.7:** *Carbon Dark Mode and responsive mobile layout (375px / Quick Help modal).*

---

## 4. Mandatory Redesign Alignment Across All 10 Nielsen Heuristics

To guarantee **100% verifiable compliance** with Jakob Nielsen's 10 Usability Heuristics across the entire PassDown UI before final grading, the table below maps every heuristic to both our **current implementation** and the **targeted UI polish items** scheduled for our codebase refinement pass:

| Heuristic | Current PassDown Implementation | Mandatory UI Polish / Redesign Enhancement |
|---|---|---|
| **H1. Visibility of System Status** | Live `Online`/`Offline` API pill, status badges (`Pending`, `Approved`, `Open`, `Fulfilled`), active counts. | Add subtle top-bar request progress indicator, loading skeletons on every tab, and clear toast confirmation banners after every create/edit/delete/approve action. |
| **H2. Match Between System & Real World** | IUB course codes (`CSE451`), departments (`CSE`, `MAT`, `BBA`), semesters (`Autumn 2026`), `Past Papers`, `Study Groups`. | Ensure zero raw backend enum strings (render `"Past Paper"` instead of `"past_paper"`, `"Session Expired"` instead of `"401"`). |
| **H3. User Control and Freedom** | Edit/withdraw pending contributions, revoke active sessions, Light/Dark toggle, filter clear. | Add breadcrumb navigation (`Catalog / CSE451`) on all detail/admin pages and explicit **Cancel / Close (`Esc`)** buttons on every modal and form drawer. |
| **H4. Consistency and Standards** | Unified Swiss Academic Archive CSS tokens, uniform buttons, consistent external-link icons. | Standardize button hierarchy across all pages (Primary = Emerald solid, Secondary = outlined, Destructive = Red outline/fill) and uniform table empty states. |
| **H5. Error Prevention** | Pydantic + client URL/length validation, submit button loading locks, Admin self-demotion guard. | Add explicit **Confirmation Modals** before every destructive action (Delete Course, Delete Material, Withdraw Contribution, Ban User, Purge Logs) and inline character counters on Title/Description inputs. |
| **H6. Recognition Rather Than Recall** | Visible Department/Level sidebar filters, material-type pills, `/` search shortcut hint, dropdown selectors. | Display pre-filled helper hints under URL inputs (`e.g., https://drive.google.com/...`) and visible permission tooltips on Study Group checkboxes (`Create`, `Edit`, `Assign`). |
| **H7. Flexibility and Efficiency of Use** | `/` keyboard shortcut for search, Grid/Table toggle, bulk admin actions, CSV exports. | Add `Esc` to close modals/clear search, quick filter chips on Admin Moderation Queue, and instant copy-link buttons on shared resources. |
| **H8. Aesthetic and Minimalist Design** | Editorial whitespace, role-guarded navbar hiding Admin links from Guests/Students. | Keep course cards scannable (max 4 data points per card) and move secondary metadata into progressive disclosure drawers/tabs. |
| **H9. Help Users Recognize, Diagnose, and Recover from Errors** | Structured backend error messages and network **Retry** button. | Replace all generic Axios messages (like `"Request failed with status code 500"`) with human-readable diagnostic messages + concrete next-step recovery buttons (**Retry**, **Sign In Again**, **Reset Filters**). |
| **H10. Help and Documentation** | `/about` overview page, empty-state hints, `/api/docs` Swagger UI. | Add a structured **Quick Start & FAQ** section inside `/about` (task-oriented steps for Guests, Students, and Admins) plus an accessible keyboard-shortcuts & submission-rules help drawer. |

---

## 5. References
1. Jakob Nielsen (1994, updated 2024), *10 Usability Heuristics for User Interface Design*, Nielsen Norman Group: https://www.nngroup.com/articles/ten-usability-heuristics/
2. W3C Web Content Accessibility Guidelines (WCAG 2.1 AA): https://www.w3.org/TR/WCAG21/
3. Google Lighthouse Accessibility & UX Audits: https://developer.chrome.com/docs/lighthouse/overview/

---
