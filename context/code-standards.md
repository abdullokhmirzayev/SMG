# Code Standards

## TypeScript
- Use strict mode. No `any`.
- Define interfaces for all Supabase database tables in `src/types/database.ts`.
- Use explicit return types for custom hooks and complex functions.

## React
- Use Functional Components only.
- Prefer custom hooks for separating business logic from UI.
- Structure component files: `imports` -> `types` -> `component definition` -> `export`.

## State Management
- Use React Context for global state (e.g., Theme, i18n, Auth).
- Use local state (`useState`, `useReducer`) for component-specific state.

## Styling
- Use Tailwind CSS for all utility styling.
- Extract complex, repeated Tailwind classes into `cn()` utility (using `clsx` and `tailwind-merge`) via shadcn/ui.
- Avoid inline `style={{}}` unless dynamically calculating animation values.

## Git Workflow
- Commit messages should be clear: `feat: Add contact form`, `fix: Mobile navbar spacing`.
