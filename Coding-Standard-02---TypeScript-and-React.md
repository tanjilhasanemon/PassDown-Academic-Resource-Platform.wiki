# Coding Standard 02: TypeScript & React Frontend
**Author:** Tanjil Sarkar (TS) - 2312026

## 1. Consistency & Style Guide
PassDown's frontend follows the **Airbnb React/TypeScript Style Guide**, enforced automatically via **ESLint** and **Prettier**.

## 2. Naming Conventions
* **React Components & Interfaces:** `PascalCase` (`CourseList.tsx`, `ModerationQueue.tsx`, `interface CourseItem`).
* **Functions, Hooks & Variables:** `camelCase` (`useAuth()`, `fetchPublicMaterials()`, `isLoading`, `selectedTypeFilter`).
* **Constants:** `UPPER_SNAKE_CASE` (`API_BASE_URL`, `MATERIAL_TYPES`).

## 3. Security & Session State Rules (SRS §2.7)
* **In-Memory JWT Storage Only:** Access tokens are stored strictly in React memory (`AuthContext`) and attached via `Authorization: Bearer <token>`. Never store JWTs in `localStorage`.
* **Automatic 401 Cleanup:** An Axios/fetch response interceptor clears the in-memory session state whenever a `401 Unauthorized` response is received (`FR-02`).

## 4. Usability & Responsiveness Rules (SRS `NFR-06` & `NFR-07`)
* Every data view must implement explicit **Loading**, **Empty**, and **Error** states.
* Layouts must remain usable on both desktop and mobile viewports without horizontal scrolling.
