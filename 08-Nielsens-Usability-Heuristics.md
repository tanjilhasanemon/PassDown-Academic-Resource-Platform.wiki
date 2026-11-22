# PassDown
## Nielsen's 10 Usability Heuristics Evaluation & Tools

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Usability Audit |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | Tanjil Sarkar (`TS`, ID: `2312026`) & Tanjil Hasan Emon (`THE`, ID: `2331024`) |
| Evaluated Live URL | `https://passdown-academic-resource-platform.vercel.app/` |
| Evaluation Toolchain | **Google Lighthouse**, **WAVE Web Accessibility Tool**, **UX Check**, **Chrome DevTools Responsive Mode** |

---

## 1. Evaluation Methodology

To ensure PassDown delivers an intuitive, accessible academic experience (`NFR-06`, `NFR-07`), the team evaluated the live deployed interface against **Jakob Nielsen and Rolf Molich's 10 Usability Heuristics for User Interface Design** using a structured two-pass process:

1. **Baseline Heuristic Inspection:** Evaluated all primary flows (Guest Catalogue browsing, Course Detail inspection, Student registration/login/dashboard, Study Groups collaboration, and Admin Hub moderation) using automated browser plugins and manual walkthroughs.
2. **Targeted Redesign & Re-Verification:** Translated every detected usability gap into concrete React/TypeScript improvements (`Breadcrumbs.tsx`, `ConfirmModal.tsx`, `HelpShortcutsModal.tsx`, plain-language `extractErrorMessage()`, Quick Orientation Strip, Active Filter Chips, Copy Link buttons, and `/about` FAQ), deployed to Vercel, and re-audited with **Lighthouse** and **WAVE**.

---

## 2. Complete Mapping Against Nielsen's 10 Usability Heuristics

| # | Usability Heuristic | Concrete Implementation in PassDown | Source Modules |
|---|---|---|---|
| **H1** | **Visibility of System Status** | Top-of-viewport network progress bar during API calls, live `Ready`/`Offline` `/api/health` pill, semantic status badges (`Approved`, `Pending Review`, `Open Request`, `Fulfilled`), `"Showing X/Y"` catalog counters, active filter chips, and toast confirmation banners after every action. | `TopLoadingBar.tsx`, `Layout.tsx`, `Badge.tsx`, `ToastContext.tsx`, `CourseListPage.tsx` |
| **H2** | **Match Between System & Real World** | Authentic IUB academic vocabulary (`Course Code`, `Department`, `Semester Offered`, `Lecture Slides`, `Past Paper`, `Study Groups`) rather than raw database keys or snake_case enum strings. | `Badge.tsx`, `CourseListPage.tsx`, `CourseDetailPage.tsx` |
| **H3** | **User Control and Freedom** | Persistent **Breadcrumb navigation** (`Catalog â€º ...`) on all sub-pages, `Esc` key & backdrop-click exit on every modal, one-click removable filter chips + **Clear all**, edit/withdraw controls for own `pending` contributions, individual device session revocation, and instant Light/Dark theme toggle. | `Breadcrumbs.tsx`, `Modal.tsx`, `CourseListPage.tsx`, `DashboardPage.tsx` |
| **H4** | **Consistency and Standards** | Unified **Swiss Academic Archive** CSS token system (`--bg`, `--surface`, `--accent`, `--border`) across all 11 pages and Light/Carbon Dark modes; consistent button hierarchy (Primary Emerald, Secondary Outlined, Destructive Red) and uniform external-link icons (`rel="noopener noreferrer"`). | `index.css`, `Layout.tsx`, `ConfirmModal.tsx` |
| **H5** | **Error Prevention** | Reusable **`ConfirmModal`** guarding destructive Contribution and Request deletions with explicit warning text and Cancel/`Esc` exit; client + Pydantic v2 validation for `http(s)://` URLs and field lengths; disabled submit buttons while requests are in flight; server-side Admin self-demotion and admin-ban protection. | `ConfirmModal.tsx`, `CourseDetailPage.tsx`, `backend/schemas/*.py` |
| **H6** | **Recognition Rather Than Recall** | Visible Department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`) and Course Level (`100`â€“`400`) filter rails, material-type pills (`Slides`, `Notes`, `Past Paper`, `Book`, `Other`), inline `/` and `?` keyboard hint badges, and visible Study Group permission checkboxes (`Create`, `Edit`, `Assign`). | `CourseListPage.tsx`, `CourseDetailPage.tsx`, `GroupsPage.tsx` |
| **H7** | **Flexibility and Efficiency of Use** | Keyboard accelerators (`/` focuses search, `?` opens Help & Shortcuts modal, `Esc` closes modals), one-click **Copy** link buttons beside every study resource, Card Grid vs. Table view toggle, bulk Admin operations, and one-click CSV exports. | `Layout.tsx`, `CourseListPage.tsx`, `CourseDetailPage.tsx`, `AdminActivityTab.tsx` |
| **H8** | **Aesthetic and Minimalist Design** | Editorial whitespace with restrained typography (`Plus Jakarta Sans` + `JetBrains Mono`), high-contrast archival palette (`#F5F4F0` / `#0B0C0E` + `#0F5338`), and role-guarded navigation that hides Admin Hub tabs from Guests and Students. | `index.css`, `Layout.tsx`, `CourseListPage.tsx` |
| **H9** | **Help Users Recognize, Diagnose, and Recover from Errors** | Centralized `extractErrorMessage()` converts raw Axios/HTTP failures (`401`, `403`, `404`, `409`, `422`, `423`, `500`, `ERR_NETWORK`) into plain-language diagnostic messages with actionable recovery steps (e.g., **Retry** button, re-sign-in prompt, or field-specific hints). | `api/client.ts`, `CourseListPage.tsx`, `LoginPage.tsx` |
| **H10** | **Help and Documentation** | Always-accessible **`?` Quick Help & Keyboard Shortcuts** modal from the top navbar (or `?` key), a 3-pillar **Quick Orientation Strip** on the homepage, a task-oriented **Quick Start & FAQ** section on `/about`, helpful empty states, and interactive `/api/docs` Swagger documentation. | `HelpShortcutsModal.tsx`, `AboutPage.tsx`, `CourseListPage.tsx` |

---

## 3. Evaluation Tools & Plugins Used

| Evaluation Tool / Plugin | Category | How It Evaluates the UI & Helps Identify/Fix Issues |
|---|---|---|
| **Google Lighthouse** *(Chrome DevTools)* | Automated Performance, Accessibility, Best Practices & SEO Auditor | Audits live production page loads in an Incognito browser, measuring WCAG color contrast, ARIA button labels (`aria-label` on icon-only `?` and Theme buttons), tap-target sizing, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`), and Vite bundle speed. |
| **WAVE Web Accessibility Evaluation Tool** *(`wave.webaim.org`)* | Automated Accessibility & Structure Inspector | Scans live DOM markup for missing form `<label>` associations, contrast errors, skipped heading levels (`h1` -> `h2`), and empty links/buttons â€” enabling immediate fixes to icon buttons and breadcrumb ARIA attributes (`aria-current="page"`). |
| **UX Check** *(Chrome Extension)* | Guided Nielsen 10-Heuristic Walkthrough | Lets evaluators annotate live screens directly against Jakob Nielsen's 10 Heuristics with severity ratings (`0` = No issue to `4` = Usability catastrophe), highlighting missing delete confirmations (`H5`) and raw error codes (`H9`). |
| **Chrome DevTools Device Toolbar** | Responsive Viewport Simulator | Simulates mobile (`375Ã—812` / `390Ã—844`), tablet (`768px`), and desktop (`1440Ã—900`) screens to catch horizontal overflow, wrapped navbar buttons, or clipped filter rails (`NFR-07`). |

---

## 4. Concrete Usability Issues Identified & Fixed (Before vs. After)

| # | Heuristic Violated | Issue Identified During Evaluation | Corrective UI Fix Implemented |
|---|---|---|---|
| **1** | **H5 â€” Error Prevention** | Clicking the Trash icon on a Contribution or Request inside `CourseDetailPage.tsx` deleted the record immediately with zero confirmation step. | Built and wired `ConfirmModal.tsx` into all Contribution and Request delete actions with explicit item title warning, `Cancel`/`Esc` exit, and submitting lock. |
| **2** | **H9 â€” Error Recovery** | Network or server failures surfaced raw Axios messages (`"Request failed with status code 500"`), giving students no explanation or recovery path. | Upgraded `extractErrorMessage()` in `frontend/src/api/client.ts` to map every HTTP status (`401`â€“`500` & `ERR_NETWORK`) into plain-language guidance paired with **Retry** / **Sign In** actions. |
| **3** | **H3 â€” User Control & Freedom** | Deep pages (`/courses/:id`, `/groups`, `/dashboard`, `/admin/*`) lacked hierarchical orientation, and active catalog filters had no quick individual clear chips. | Added accessible `Breadcrumbs.tsx` across all sub-routes in `Layout.tsx` and removable **Active Filter Chips** + **Clear all** in `CourseListPage.tsx`. |
| **4** | **H7 â€” Flexibility & Efficiency** | Students wanting to share a lecture slide or past-paper link with classmates had to open the external tab first and copy from the URL bar. | Added one-click **Copy** buttons beside every Core Material and Approved Contribution with instant clipboard toast feedback (`H1`). |
| **5** | **H10 â€” Help & Documentation** | First-time Guests had no in-app quick-start explanation of how Core Materials, Moderated Contributions, and Study Groups relate, nor a visible shortcut guide. | Added the 3-pillar **Quick Orientation Strip** on `/`, the **`?` Help & Shortcuts Modal** (`HelpShortcutsModal.tsx`), and the **Quick Start & FAQ** section on `/about`. |
| **6** | **H4 â€” Consistency & Accessibility** | Icon-only navbar buttons lacked explicit accessible names and tooltips for screen readers flagged during WAVE/Lighthouse checks. | Added explicit `aria-label`, `title`, and `aria-hidden="true"` attributes on decorative icons across `Layout.tsx`, `Breadcrumbs.tsx`, and `ConfirmModal.tsx`. |

---

## 5. Live Evaluation Audit Screenshots


![Figure 8.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/8.1_lighthouse_audit.png)

> **Figure 8.1 (`8.1_lighthouse_audit.png`):** *Google Lighthouse audit run against the live Vercel deployment (`https://passdown-academic-resource-platform.vercel.app/`), validating Performance, Accessibility, Best Practices, and SEO.*


![Figure 8.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/8.2_wave_audit.png)

> **Figure 8.2 (`8.2_wave_audit.png`):** *WAVE Web Accessibility Evaluation summary verifying clean heading structure, labeled form controls, and WCAG AA color contrast.*

---

## 6. References
1. Jakob Nielsen & Rolf Molich â€” *10 Usability Heuristics for User Interface Design* (Nielsen Norman Group): https://www.nngroup.com/articles/ten-usability-heuristics/
2. Google Lighthouse Documentation: https://developer.chrome.com/docs/lighthouse/overview/
3. WebAIM WAVE Accessibility Evaluation Tool: https://wave.webaim.org/
4. W3C Web Content Accessibility Guidelines (WCAG 2.1): https://www.w3.org/TR/WCAG21/

---
