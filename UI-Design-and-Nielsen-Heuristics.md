```markdown
# UI Design & Jakob Nielsen's 10 Usability Heuristics Evaluation
**Author:** Tanjil Hasan Emon (`THE`) — ID: 2331024  
**Course:** CSE 451 — Software Engineering (Independent University, Bangladesh)  
**Assessment Item:** SL# 10 — UI Design (Ease and Beauty) [Nielsen Heuristic] (10 Marks)

## 1. Visual Design System & Engineering Philosophy
PassDown's React 18 + TypeScript + Tailwind CSS interface (`frontend/src/App.tsx`) is designed around a high-contrast, distraction-free academic workspace aesthetic inspired by **Linear** and **Vercel Geist**:
* **Typography Hierarchy:** Uses **Inter** (`400`/`500`/`600`/`700`) for clean prose and **JetBrains Mono** for structured academic identifiers (`CSE 451`, `Spring 2027`, HTTP status codes, and RBAC security scopes).
* **High-Contrast Monochrome & Semantic Status Palette:** Uses `zinc-900` (`#18181B`) primary surfaces, `1px solid #E4E4E7` hairline borders, `emerald-400` for verified API/scope states, `amber-500` for `401` session expiration alerts, and `red-600` for `403`/`404`/`409` boundary errors.
* **Responsive Viewport Architecture (`NFR-07`):** Adapts fluidly across desktop (`1280px+` 3-column grid and tabular view) and mobile (`375px` stacked cards and touch-friendly filter pills) without horizontal scrolling.

## 2. Jakob Nielsen's 10 Usability Heuristics Compliance Matrix (`NFR-06`)

| # | Nielsen Heuristic | PassDown UI Implementation (`frontend/src/App.tsx` & `AuthContext.tsx`) | SRS / FR Traceability |
| :--- | :--- | :--- | :--- |
| **1** | **Visibility of System Status** | Top engineering telemetry ribbon displays live `/api/v1` connection state, active actor badge (`GUEST` / `STUDENT` / `ADMIN`), in-memory JWT storage confirmation (`localStorage=0`), skeleton loading placeholders during network fetches, and auto-dismissing toast notifications. | `FR-01`, `FR-02`, `NFR-06` |
| **2** | **Match Between System and the Real World** | Uses domain-authentic IUB academic terminology (`Course Code` e.g. `CSE 451`, `Semester Offered` e.g. `Spring 2027`, `Department` e.g. `CSE`/`EEE`, `Core Materials`, `Past Papers`, `Lecture Slides`). | `FR-03`, `FR-05`, `NFR-06` |
| **3** | **User Control and Freedom** | Users can dismiss any modal or course detail panel immediately with the `Esc` key or `Close` button, clear search and department filters in one click (`Reset Search & Filters`), and sign out to wipe in-memory session state instantly. | `FR-02`, `FR-03`, `FR-09` |
| **4** | **Consistency and Standards** | Uniform button hierarchy across all screens (`bg-zinc-900` primary actions, bordered neutral secondary actions), standardized REST endpoint badges (`POST /api/v1/auth/register`, `GET /api/v1/auth/me`), and consistent Grid/Table view toggles. | `NFR-06`, `NFR-07` |
| **5** | **Error Prevention** | HTML5 + TypeScript form validation enforces valid email formatting and `minLength={8}` passwords before submission; submit buttons disable while requests are in flight (`"Creating Account..."`, `"Signing In..."`). | `FR-01`, `FR-02`, `NFR-08` |
| **6** | **Recognition Rather Than Recall** | Department filter pills (`All Depts`, `CSE`, `EEE`), Material Type pills (`all`, `slides`, `notes`, `past_paper`, `book`, `other`), and 1-click seeded demo account buttons eliminate the need to memorize codes or credentials. | `FR-02`, `FR-03`, `FR-05` |
| **7** | **Flexibility and Efficiency of Use** | Keyboard shortcut `/` or `Ctrl+K` (`⌘K`) jumps immediately to the course search bar from anywhere on the page; debounced `180ms` search filters courses in real time without pressing Enter; users can switch between Card Grid and Compact Table views. | `FR-03`, `NFR-05` |
| **8** | **Aesthetic and Minimalist Design** | High signal-to-noise ratio with zero decorative clutter; role-specific details are tucked cleanly inside on-demand modals (`/me` Profile Inspector and Live RBAC Scope Matrix Inspector). | `SRS §3.3.1`, `NFR-06` |
| **9** | **Help Users Recognize, Diagnose, and Recover from Errors** | Structured `ApiError` handling translates HTTP `401`, `403`, `404`, `409`, and `422` responses into plain-language banners—including the `401 INTERCEPTOR` top bar with a direct **`Sign in again`** recovery button. | `FR-01`, `FR-02`, `FR-03`, `NFR-08` |
| **10** | **Help and Documentation** | Empty-state cards explain why zero courses matched a query and provide a 1-click reset button; inline form hints clarify password hashing (`bcrypt`) and role-escalation rules (`role="student"`). | `FR-01`, `FR-03`, `NFR-06` |
```