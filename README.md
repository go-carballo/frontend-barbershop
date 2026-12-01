# BarberShop frontend

React SPA for running a barbershop: dashboard, customers, barbers, services, appointments
(list + month calendar), staff users and notifications.

It speaks to a NestJS API over `fetch` and falls back to an in-browser mock API when no backend is
configured, so the whole UI stays interactive for demos, screenshots and tests.

Architecture, conventions and known debt: **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

## Stack

React 19 · TypeScript 5.8 (strict, project references) · Vite 6 · React Router 7 ·
TanStack Query 5 · React Hook Form + Zod · Tailwind CSS 4 (CSS-first) ·
shadcn/ui on Radix · Recharts · sonner · react-i18next · MSW 2 · Biome ·
Vitest + Testing Library + jest-axe · Playwright

## Requirements

- Node `>= 22` (see `.nvmrc`)
- pnpm `11.24.0` (`packageManager` field — `corepack enable` picks it up)

## Getting started

```bash
pnpm install
pnpm dev          # http://localhost:5173
```

With no `.env.local`, the app runs against the mock API: **any email and password sign you in**,
and the data you see is the seeded demo (3 customers, 2 barbers, 3 services, 6 appointments).

```bash
pnpm build        # tsc -b && vite build → dist/
pnpm preview      # serve the built bundle
```

## Configuration

Build-time variables (`VITE_*` only — anything else is not exposed to the browser):

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_API_BASE_URL` | _(empty)_ | Backend origin. Empty = mock mode |
| `VITE_ENABLE_MOCK_API` | `true` | `false` disables the MSW worker entirely |
| `VITE_SENTRY_DSN` | _(empty)_ | Enables Sentry; empty falls back to `console` |
| `VITE_APP_ENV` | Vite mode | Environment tag sent with monitoring events |

### Hybrid mode

`VITE_API_BASE_URL` is applied **only** to the paths listed in `REAL_API_ROUTES`
(`src/lib/http.ts`). Every other request stays relative and keeps being answered by MSW, so a real
backend can be adopted endpoint by endpoint:

1. The backend implements an endpoint.
2. Add its path to `REAL_API_ROUTES`.
3. That is the whole migration.

Once every endpoint is real, set `VITE_ENABLE_MOCK_API=false` and the mock layer disappears.

> The mock API currently answers reads only. Mutations and notifications need the real backend —
> see [ARCHITECTURE §17](./ARCHITECTURE.md#17-mock-backend-msw).

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Vite dev server with the mock API |
| `pnpm build` | Typecheck (`tsc -b`) and build to `dist/` |
| `pnpm preview` | Serve the production build |
| `pnpm typecheck` | TypeScript only |
| `pnpm lint` / `pnpm lint:fix` | Biome check (lint + imports), with and without writes |
| `pnpm format` / `pnpm format:check` | Biome formatter |
| `pnpm test` / `pnpm test:watch` | Vitest |
| `pnpm e2e` / `pnpm e2e:ui` / `pnpm e2e:report` | Playwright |

A Husky `pre-commit` hook runs Biome on staged files.

## Layout

```text
src/
├── app/          providers, router, query client, error boundary
├── components/   ui/ primitives · shared/ compositions · layout/ shell · <domain>/ dialogs
├── features/     per-domain api modules (types + query keys + requests), guards, contexts
├── lib/          http(), rbac, notify, monitoring, format
├── mocks/        MSW handlers and seed data
├── pages/        one component per route
├── test/         Vitest setup, MSW node server, page tests
└── types/        shared contracts
```

Rules worth knowing before the first commit: every request goes through `http()`; server state
lives in TanStack Query (never copied into a context); session and theme are the only global
contexts; and a new page means one nav entry plus one route.

How to add a module, step by step: [ARCHITECTURE §20](./ARCHITECTURE.md#20-adding-a-module).

## Known limitations

- The mock API is read-only (reads for customers/barbers/services/appointments, nothing else).
- The production `Dockerfile` stage points at a server entry a Vite build never emits.
- Two Playwright specs still assert template copy that the UI no longer shows.
- `localStorage` holds the access token — fine for an internal tool, not for a public deployment.

The full, evidenced list lives in [ARCHITECTURE §19](./ARCHITECTURE.md#19-known-gaps).

## License

MIT — see [LICENSE](./LICENSE).
