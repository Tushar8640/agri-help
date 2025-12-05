# Repository Guidelines

This document is for contributors working in this Next.js + Prisma project.

## Project Structure & Modules

- Application routes live in `src/app` (App Router, server/client components).
- Reusable UI and feature components are in `src/components` (charts, forms, tabs, ui).
- Shared state is in `src/context`; cross-cutting helpers and Prisma client are in `src/lib`.
- Database schema is in `prisma/schema.prisma`; static assets and PWA files are in `public`.

## Build, Test & Development

- `pnpm dev` — run the app locally on the default Next dev port.
- `pnpm build` — run `prisma generate` then build the production bundle.
- `pnpm start` — start the production server after a successful build.
- `pnpm lint` — run Next/ESLint checks; fix issues before opening a PR.

## Coding Style & Naming

- Use TypeScript with 2-space indentation and single quotes where possible.
- Prefer functional React components in `tsx` with explicit, typed props.
- Name files by feature (e.g., `WeatherWidget.tsx`, `ProjectContext.tsx`) and co-locate related modules.
- Follow existing Tailwind utility patterns for layout and spacing.

## Testing Guidelines

- There is no formal automated test suite yet; manually verify flows you touch (create/edit projects, weather, PWA install, offline).
- When adding tests, prefer React Testing Library or Playwright; place tests next to the code they cover.
- Keep tests deterministic and fast; mirror file names (e.g., `ProjectCard.test.tsx`).

## Commits & Pull Requests

- Write concise, present-tense commit messages (e.g., `fix offline page error`, `add weather api for dhaka`).
- Group related changes into a single commit; avoid mixing refactors with feature work.
- For PRs, include: purpose, key changes, manual test notes, and screenshots/GIFs for UI-impacting work.
- Reference related issues or tasks where applicable (e.g., `Closes #12`).

## Security & Configuration

- Never commit secrets; keep environment-specific values only in `.env` files.
- When touching `prisma/schema.prisma`, also update seeding or migration logic as needed.
