# AGENTS.md

## Repository state
- Greenfield Next.js 16 (App Router) + React 19 + TypeScript scaffold (`treebex`). Only the `/` route exists.
- `docs/PRD.md` is the product source of truth. Almost none of its stack is installed yet: no Prisma/Postgres, Better Auth, next-intl, shadcn/ui, Redis/BullMQ, S3, or tests. Verify a dependency exists before importing it.
- The stock `README.md` is stale: it says to edit `app/page.tsx`, but the app lives in `src/app/`. Do not create a root `app/` directory.

## Commands
- Use npm; `package-lock.json` is the only lockfile.
- `npm run dev` — dev server on http://localhost:3000.
- `npm run build` — production build; also runs the TypeScript check.
- `npm run lint` — bare `eslint` over the repo (ESLint 9 flat config). Single file: `npx eslint src/app/page.tsx`.
- `npx tsc --noEmit` — standalone typecheck.
- No test runner, CI, formatter, or codegen is configured. Do not invent `npm test`.

## Toolchain gotchas
- Tailwind CSS v4 is CSS-first: `src/app/globals.css` uses `@import "tailwindcss"` and `@theme inline`. There is no `tailwind.config.*` or PostCSS config; Tailwind loads through the `@tailwindcss/turbopack` rule in `next.config.ts`. Do not add a competing Tailwind/PostCSS pipeline.
- Import alias: `@/*` maps to `src/*` (`tsconfig.json`).
- Next 16 typed routes provide generated globals such as `LayoutProps<"/">` (used in `src/app/layout.tsx`). Keep them; do not hand-write equivalent prop types.

## PRD rules to apply when building features
- UI: official shadcn/ui components and design tokens only; no ad-hoc UI primitives.
- i18n: next-intl with `/{locale}` routing; ship `en`, `fr`, `ar`, with `ar` RTL.
- RTL: use logical utilities/properties (`ms-*`, `me-*`, `ps-*`, `pe-*`, `start`/`end`) and mirror directional icons; never hardcode left/right.
- Support light and dark everywhere, including public cards.
- Fixed routes: public card at `/c/{slug}`, dynamic QR/NFC redirect at `/q/{code}`.
- Card content is an ordered JSON block schema (`templateId`, `layoutVariant`, `themeTokens`, locales, `blocks[]`) and must stay extensible without data migrations.
- Planned architecture: modular monolith + BullMQ worker, with public-card and redirect code kept separable. A lapsed plan must never disable published cards or QR/NFC codes.

## Repo-local agent config
- `.opencode/agent/orchestrator.md` defines a primary agent that delegates work and has edit permission denied.
- Vendored skills live in `.agents/skills/` (`frontend-design`, `vercel-react-best-practices`).
