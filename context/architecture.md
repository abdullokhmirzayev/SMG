# Architecture

## Stack

| Layer              | Tool                           | Purpose                                          |
| ------------------ | ------------------------------ | ------------------------------------------------ |
| Frontend Framework | React (Vite.js) + TypeScript   | Fast, modern frontend build tool                 |
| Routing            | React Router v6                | Client-side routing                              |
| Backend / API      | Node.js + TypeScript (Express) | REST API for handling specific business logic    |
| Database & Auth    | Supabase                       | PostgreSQL DB, Admin Auth, and Storage           |
| Styling            | Tailwind CSS + shadcn/ui       | Utility-first styling and accessible components  |
| Animations         | Framer Motion, reactbits.dev   | Complex UI interactions and visual effects       |
| Localization       | react-i18next                  | Multi-language support                           |

## System Boundaries

- **Frontend (`src/`):** Contains all UI, pages, components, and animations. Talks to the backend via REST API or directly to Supabase for simple reads.
- **Backend (`server/`):** Node.js server for complex logic, email notifications, or secure Supabase admin operations.
- **Supabase:** The single source of truth for data (Projects, Leads/Contacts) and Admin Authentication.

## Folder Structure (Frontend)
```text
/
├── src/
│   ├── assets/        → Static images, fonts
│   ├── components/
│   │   ├── ui/        → shadcn/ui components
│   │   ├── shared/    → Reusable components (Navbar, Footer)
│   │   └── animations/→ Reactbits and Framer Motion complex blocks
│   ├── pages/         → Page components (Home, About, Services, Projects, Contact, Dashboard)
│   ├── hooks/         → Custom React hooks
│   ├── lib/           → Supabase client, utils
│   ├── locales/       → i18n JSON files
│   ├── App.tsx        → Root component, Router setup
│   └── main.tsx       → Entry point
```

## Database Schema (Supabase)

### `projects`
- `id` (uuid, pk)
- `title` (text)
- `description` (text)
- `image_url` (text)
- `category` (text)
- `created_at` (timestamp)

### `leads` (Zayafkalar)
- `id` (uuid, pk)
- `name` (text)
- `phone_or_email` (text)
- `message` (text)
- `status` (text) - e.g., 'new', 'contacted', 'closed'
- `created_at` (timestamp)

## Authentication Flow
- Only the Admin uses Auth. 
- Admin visits `/dashboard/login`, authenticates via Supabase.
- On success, accesses `/dashboard` to view `leads` and manage `projects`.
- All other routes are public.
