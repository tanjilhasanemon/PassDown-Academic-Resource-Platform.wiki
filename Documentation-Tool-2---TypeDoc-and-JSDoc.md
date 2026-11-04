# Documentation Tool 2 : TypeDoc / JSDoc (React & TypeScript Frontend)
**Author:** S M Mashraful Islam (SMMI) - 2230836

## 1. Introduction
**TypeDoc** (built on **JSDoc** / **TSDoc** tags) generates static HTML documentation directly from TypeScript source files and React component prop interfaces.

## 2. Installation & Usage
```bash
cd frontend
npm install --save-dev typedoc
npx typedoc --entryPoints src --out ../docs/frontend-docs
```

## 3. Example Annotation in PassDown
```tsx
/**
 * Renders the public course material list with type filtering (SRS FR-05).
 *
 * @param courseId - Unique database identifier of the course.
 * @param selectedType - Optional filter ('slides' | 'notes' | 'past_paper' | 'book' | 'other').
 * @returns Responsive list of Core Materials and approved Contributions, or an empty state.
 */
export function CourseMaterialList({ courseId, selectedType }: CourseMaterialListProps) { ... }
```
