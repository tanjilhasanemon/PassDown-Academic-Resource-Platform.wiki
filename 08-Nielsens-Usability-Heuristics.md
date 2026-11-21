# Section 8: Nielsen's 10 Usability Heuristics Evaluation

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 8.1 Heuristic Compliance Matrix

| # | Nielsen Usability Heuristic | Concrete Implementation in PassDown |
| :--- | :--- | :--- |
| **1** | **Visibility of System Status** | Live `Online`/`Offline` API status badge in the navbar, loading skeletons, status pills (`Pending`, `Approved`, `Open`, `Fulfilled`), and toast feedback. |
| **2** | **Match Between System & Real World** | Familiar IUB academic terminology (`Course Code`, `Department`, `Semester Offered`, `Past Papers`, `Study Groups`). |
| **3** | **User Control and Freedom** | Students can edit or withdraw their own `pending` contributions, reset search/department/level filters in one click, and revoke active sessions. |
| **4** | **Consistency and Standards** | Uniform Swiss Academic Archive buttons, badges, typography, and external link indicators across all pages and Light/Dark themes. |
| **5** | **Error Prevention** | Client + server validation for `http(s)://` URLs and required lengths, disabled submit states during requests, and admin self-demotion/ban guards. |
| **6** | **Recognition Rather Than Recall** | Clickable department/level sidebar filters, material-type pills (`slides`, `notes`, `past_paper`, `book`, `other`), and keyboard shortcut (`/`) for search. |
| **7** | **Flexibility and Efficiency of Use** | Instant `?q=` search, Grid vs. Table view toggle, bulk admin operations, and CSV exports for users/contributions/audit logs. |
| **8** | **Aesthetic and Minimalist Design** | High-contrast archival layout with generous whitespace; Admin-only tabs and controls are hidden from Guests and Students. |
| **9** | **Recognize, Diagnose & Recover from Errors** | Clear, specific messages for `401` expired sessions (auto-redirect/refresh), `403` permission blocks, `409` duplicate emails, and `422` field errors. |
| **10** | **Help and Documentation** | Clear empty-state guidance, `/about` platform overview, inline form hints, and interactive `/api/docs` Swagger documentation. |

## 8.2 Usability & Accessibility Evaluation Tools Used

| Tool / Browser Plugin | What It Evaluates | Concrete Issues Identified & Fixed |
| :--- | :--- | :--- |
| **Google Lighthouse (Chrome DevTools)** | Performance, Accessibility, Best Practices, and SEO scores on live deployment. | Verified WCAG AA contrast ratios for Forest Emerald (`#0f5338`) on `#f5f4f0`, checked ARIA labels on icon-only theme/view buttons, and verified fast Vite bundle loading. |
| **WAVE Web Accessibility Evaluation Tool** | Missing form labels, heading hierarchy (`h1` -> `h2` -> `h3`), contrast errors, and ARIA landmarks. | Confirmed every input field in Login, Register, and Contribution forms has an associated `<label>` and zero broken heading levels. |
| **UX Check (Chrome Extension)** | Structured walkthrough against Jakob Nielsen's 10 Heuristics with severity ratings. | Highlighted the need for clear `Online`/`Offline` backend status visibility and explicit empty-state messages when filters match zero courses. |
| **Chrome DevTools Device Toolbar** | Responsive layout testing at `375x812` (mobile) and `1440x900` (desktop). | Confirmed zero horizontal overflow on Course Catalog tables and forms across mobile and desktop viewports. |

> **[INSERT SCREENSHOT 8.1: Google Lighthouse Audit report on live PassDown Vercel URL]**

> **[INSERT SCREENSHOT 8.2: WAVE Accessibility Evaluation or UX Check heuristic audit screenshot]**
