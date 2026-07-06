# Essential Libraries

## Vite
Fast frontend tooling. Run `npm run dev` for local development.

## Tailwind CSS & shadcn/ui
- UI component system built on Tailwind and Radix UI.
- Use the CLI to add components: `npx shadcn-ui@latest add button`.

## Framer Motion
- React animation library.
- Use `<motion.div>` for entering animations, exits, and layout transitions.

## react-i18next
- Internationalization framework.
- Wrap the app in `<I18nextProvider>`.
- Use the `useTranslation()` hook in components: `const { t } = useTranslation();`

## Supabase Client
- Initialize once in `src/lib/supabase.ts`.
- Use for all DB reads/writes and Admin Auth.

## reactbits.dev
- Copy specific animated component structures directly from reactbits into `src/components/animations/`.
- Ensure their dependencies (if any) are installed.
