# Section 7: UI Design

**Project:** PassDown — Academic Resource-Sharing Platform  
**Course:** CSE 451 — Software Engineering, Independent University, Bangladesh (IUB)

## 7.1 Design System: Swiss Academic Archive
PassDown's interface follows a clean, editorial **Swiss Academic Archive** design language crafted for rapid academic scanning and zero visual clutter:
* **Color Palette:** Warm Archival Stone (`#f5f4f0`) light surface, Carbon (`#0b0c0e`) dark mode surface, Forest Emerald (`#0f5338`) primary accent, and crisp semantic status badges (`Approved` green, `Pending` amber, `Rejected` red, `Open`/`Fulfilled` pills).
* **Typography:** `Plus Jakarta Sans` for UI headings and body copy paired with `JetBrains Mono` for course codes (`CSE451`, `CSE309`), counts, and technical metadata.
* **Layout & Navigation:** Persistent top navigation bar with role-aware tabs (`Catalog`, `Groups`, `Dashboard`, `Admin`, `About`), live API health badge (`Online`/`Offline`), theme toggle (Light/Dark), and responsive Grid/Table toggle with Department (`CSE`, `MAT`, `BBA`, `PHY`, `ENG`) and Course Level (`100`–`400`) sidebar filters.

## 7.2 Representative Application Screens

### 1. Public Course Catalog & Filtering (Guest View)
Displays all 11 IUB courses across 5 departments with instant `?q=` search, department/level sidebar filters, sorting, and Card/Table toggle.
> **[INSERT SCREENSHOT 7.1: Live Course Catalog page in Light Mode showing sidebar filters and course cards]**

### 2. Course Detail — Core Materials, Contributions & Requests
Organizes official curated Core Materials, approved student Contributions with type filters (`slides`, `notes`, `past_paper`, `book`, `other`), and open/fulfilled Requests on one structured page.
> **[INSERT SCREENSHOT 7.2: Course Detail page for CSE451 showing Core Materials, Contributions, and Requests]**

### 3. Authentication (Sign In & Register) & Student Dashboard
Clean authentication forms with inline validation, plus the authenticated Student Dashboard showing personal profile, active sessions, submitted contributions, and posted requests.
> **[INSERT SCREENSHOT 7.3: Sign In / Register screen and authenticated Student Dashboard]**

### 4. Collaborative Study Groups
Allows students to create course-linked study groups, invite members with fine-grained permissions (`Create`, `Edit`, `Assign`), and manage shared resource checklists.
> **[INSERT SCREENSHOT 7.4: Collaborative Study Groups page showing member permissions and shared resources]**

### 5. Admin Hub (Moderation Queue, User Management & Audit Logs) & Dark Mode
Role-restricted Admin interface for approving/rejecting pending contributions, managing courses/users, exporting CSV audit logs, and toggling Carbon Dark Mode.
> **[INSERT SCREENSHOT 7.5: Admin Hub Moderation Queue / Activity Audit Logs]**

> **[INSERT SCREENSHOT 7.6: PassDown Dark Mode (Carbon theme) and Mobile Responsive view]**
