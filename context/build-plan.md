# Build Plan

## Phase 1: Foundation
1. Initialize Vite + React + TypeScript project.
2. Setup Tailwind CSS and shadcn/ui.
3. Configure `react-router-dom` with placeholder pages (`/`, `/about`, `/services`, `/projects`, `/contact`, `/dashboard`).
4. Setup Node.js + TypeScript backend structure (if custom endpoints are needed beyond Supabase).

## Phase 2: Design System & i18n
1. Setup Dark Mode by default.
2. Configure `ui-tokens.md` colors in `tailwind.config.js`.
3. Integrate `react-i18next` and create translation files (uz, ru, en).
4. Implement standard layout (Navbar, Footer, Language Switcher, Theme Toggle).

## Phase 3: Animations & Premium UI
1. Install `framer-motion`.
2. Integrate selected components from `reactbits.dev` (e.g., animated backgrounds, text reveals).
3. Build the Homepage Hero section to be highly interactive.
4. Develop the `/services` and `/projects` pages with scroll-triggered animations.

## Phase 4: Supabase Integration & Contact Form
1. Setup Supabase project (Database tables: `projects`, `leads`).
2. Build the `/contact` page form and connect it to the `leads` table.
3. Add success/error toast notifications.

## Phase 5: Admin Dashboard
1. Implement Supabase Auth login for the Admin.
2. Build the `/dashboard` UI to fetch and display `leads`.
3. Add functionality to add/edit/delete `projects`.

## Phase 6: Polish
1. Cross-browser testing and mobile responsiveness check.
2. Performance optimization (lazy loading animations).
3. Final deployment.
