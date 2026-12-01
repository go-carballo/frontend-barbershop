# ARCHITECTURE.md

Architecture reference for the **BarberShop frontend** (`barbershop-frontend` v0.8.0).
The source code is the single source of truth; every statement below was verified against it.
If this document and the code disagree, the code wins and this file is the bug.

---

## 1. What this application is

A **client-rendered single-page application** for running a barbershop: dashboard, customers, barbers,
services, appointments (list + month calendar), staff users and notifications.

There is no server in this repository. The app is a static bundle that talks to an external
NestJS API. When no backend is configured it falls back to an in-browser mock API (MSW), so the
UI stays fully interactive for demos and tests.

| Field | Value |
| --- | --- |
| Package | `barbershop-frontend` v0.8.0, private |
| Repo | `github.com/go-carballo/frontend-barbershop` |
| Runtime | Browser (no SSR, no node server) |
| Node / pnpm | `>=22` / `pnpm@11.24.0` |
| Style | Modular frontend monolith — layered SPA, one feature folder per domain |

---

## 2. Layers and the dependency rule

```text
app/          composition root: providers, router, query client, error boundary
  ↓
pages/        one screen per route; orchestrates queries, mutations, dialogs
  ↓
components/   view: ui/ primitives → shared/ compositions → layout/ shell → <domain>/ dialogs
  ↓
features/     domain logic: api modules (types + keys + requests), hooks, guards
  ↓
lib/          technical leaves: http, rbac, notify, monitoring, format, utils
```

Rules that keep the layers intact:

- **Imports go one way only.** `lib/` never imports `features/`, `components/` or `pages/`.
  `features/` imports `lib/` and `types/`. `pages/` may import everything below it.
- **`app/` is a leaf nobody imports** except `main.tsx`.
- **`features/` holds no page-level JSX.** A feature is data access plus domain rules; its dialogs
  live in `components/<domain>/`.
- **`mocks/` is a satellite**: it imports feature types, nothing imports it except `main.tsx` and
  `src/test/server.ts`.
- **One HTTP path.** Every request goes through `http()` in `lib/http.ts`. No `fetch` or `axios`
  anywhere else.

---

## 3. Project structure

```text
src/
├── main.tsx                     bootstrap: initMonitoring → start MSW (unless disabled) → render
├── app/
│   ├── app.tsx                  root component
│   ├── providers.tsx            QueryClient → Tooltip → BrowserRouter → I18n → Theme → Auth + Toaster
│   ├── router.tsx               route table (9 pages, all lazy)
│   ├── query-client.ts          single QueryClient: staleTime 30s, retry 1, global mutation error
│   └── error-boundary.tsx       global + per-route error boundary with reset
├── components/
│   ├── ui/                      15 shadcn/ui primitives on Radix (button, card, dialog, …)
│   ├── shared/                  DataTable, DetailDrawer, PageHeader, KpiCard, SectionCard,
│   │                            StatePanel, EmptyState, skeletons, SearchFilterBar,
│   │                            ConfirmDialog, StatusBadge, UserCell, Breadcrumbs, CommandPalette
│   ├── layout/                  AppShell, SidebarNav, Topbar, NavGroupList,
│   │                            nav-items.ts (the IA), nav-icons.ts
│   ├── auth/                    login screen pieces: password form, remembered account, OAuth buttons
│   ├── appointments/            appointment form dialog + status badge
│   ├── barbers/ customers/ services/    form dialogs
│   ├── calendar/                CalendarGrid (month view, pure renderer)
│   ├── notifications/           NotificationBell (polling + unread badge)
│   └── users/                   users table + invite/edit dialog
├── features/
│   ├── appointments/            appointments-api, -status, -errors, appointment-options (hook)
│   ├── auth/                    auth-api, auth-context, protected-route, role-route
│   ├── barbers/ customers/ services/ users/ dashboard/ notifications/    api modules
│   ├── overview/                overview-metrics (pure aggregation + formatters)
│   ├── i18n/                    i18next init + provider + locales/es.json
│   └── theme/                   theme-config (4 presets) + theme-context
├── lib/                         http.ts, rbac.ts, notify.ts, monitoring.ts, format.ts,
│                                download.ts, utils.ts
├── mocks/                       MSW: handlers.ts (auth+users), barbershop-handlers.ts (domain),
│                                data.ts (seeds), browser.ts (worker)
├── pages/                       9 route components
├── test/                        Vitest setup, node MSW server, fixtures, page tests
├── types/index.ts               shared contracts (Session, AppRole, NavItem, UserRecord, calendar)
├── styles.css                   Tailwind v4 entry + design tokens + 4 themes
└── vite-env.d.ts                typed import.meta.env
```

Root files: `vite.config.ts`, `tsconfig*.json` (project references), `biome.json` (lint + format),
`components.json` (shadcn, style `new-york`), `playwright.config.ts`, `Dockerfile`, `vercel.json`.

---

## 4. Routing

`src/app/router.tsx` — a flat declarative table. Every page is `lazy()`-loaded, and one `Suspense`
fallback renders the loading state during the chunk download.

| Route | Guards | Page |
| --- | --- | --- |
| `/login` | — | `LoginPage` |
| `/app/overview` | `ProtectedRoute` + `AppShell` | `OverviewPage` |
| `/app/customers` | + `RoleRoute [admin, barber, receptionist]` | `CustomersPage` |
| `/app/barbers` | + `RoleRoute [admin, barber, receptionist]` | `BarbersPage` |
| `/app/services` | + `RoleRoute [admin, barber, receptionist]` | `ServicesPage` |
| `/app/appointments` | `ProtectedRoute` + `AppShell` | `AppointmentsPage` |
| `/app/notifications` | `ProtectedRoute` + `AppShell` | `NotificationsPage` |
| `/app/users` | + `RoleRoute [admin]` | `UsersPage` |
| `/app/calendar` | — | redirect → `/app/appointments` |
| `/app/404` | `ProtectedRoute` + `AppShell` | `NotFoundPage embedded` |
| `/` | — | redirect → `/app/overview` |
| `*` | — | `NotFoundPage` |

Why it is shaped this way:

- **Layouts are layout routes**, not duplicated per page: `ProtectedRoute` and `AppShell` are
  pathless parents whose children render into `<Outlet />`.
- **Guards are components, not logic inside pages**, and they compose: `ProtectedRoute` answers
  "is there a session?", `RoleRoute` answers "may this role see it?".
- A deep link to a protected route preserves intent: `ProtectedRoute` stores `state.from` and the
  login flow honours it (only when it points inside `/app`).

To add a page: `lazy()` import → one `<Route>` inside `AppShell` → a nav entry. Nothing else.

---

## 5. Navigation and information architecture

`src/components/layout/nav-items.ts` is the **single source** of the IA: 3 groups, 7 items,
each with an i18n key, an icon name and optional `roles`.

| Group | Items |
| --- | --- |
| `nav.group.dashboard` | Dashboard → `/app/overview` |
| `nav.group.management` | Clientes, Barberos, Servicios (roles: admin/barber/receptionist), Turnos, Notificaciones |
| `nav.group.administration` | Usuarios (roles: admin) |

Everything else derives from it:

- `navLeafItems` flattens routable destinations for the **⌘K command palette**.
- `filterNavGroupsByRole` hides items the session role cannot access; an empty group disappears.
- `resolveNavTrail(pathname)` matches the longest href prefix and drives **breadcrumbs**, the
  `document.title` (`"<page> · BarberShop"`) and the topbar title.

`NavItem.children` exists as a type for a future third level, but **no current entry uses it**, so
the children branches in `nav-group-list.tsx` and `breadcrumbs.tsx` never execute today.

---

## 6. State

Three kinds of state, three homes. Do not mix them.

| Kind | Tool | Where | Examples |
| --- | --- | --- | --- |
| Server data | **TanStack Query v5** | `app/query-client.ts` + per-feature keys | customers, appointments, dashboard stats |
| Session | **React Context** | `features/auth/auth-context.tsx` | session, login, logout |
| UI + preferences | **React Context** + `localStorage` | theme, i18n | theme preset, locale |
| Ephemeral UI | `useState` in the page | pages/components | open dialog, filters, selected row, sort |

### Remote state

```ts
// app/query-client.ts
queries: { staleTime: 30_000, refetchOnWindowFocus: false, retry: 1 }
mutations: { onError: (error) => notifyError(error) }   // every mutation failure becomes a toast
```

Query keys are declared next to their requests and always namespaced by `userId`:

```ts
export const customersKeys = {
  all: ["customers"] as const,
  list: (params, userId) => ["customers", "list", userId, params] as const,
};
```

Mutations invalidate the feature namespace (`invalidateQueries({ queryKey: customersKeys.all })`).
Caching is in memory only: no persistence, no service worker cache, no global polling. The only
interval is the notification bell (15 s) — an explicit exception, not a pattern.

---

## 7. Data access

### `lib/http.ts` — the only exit

```ts
http<T>(input, init?): Promise<T>
```

- `VITE_API_BASE_URL` (trimmed) is applied **only** to the paths listed in `REAL_API_ROUTES`.
  Everything else stays relative, so MSW can keep answering it. Moving an endpoint to the real
  backend is a one-line edit in that array.
- Sends `Content-Type: application/json` and `Authorization: Bearer <token>` when a session exists.
- A **401 on a request that carried a token** clears the session and redirects to `/login`
  (via `setHttpAuth`, injected by `AuthProvider`). A failed login never triggers this, because it
  sent no token.
- Non-2xx throws `HttpError(status, detail)`, where `detail` is the backend's own `message`
  (a string, or a `string[]` joined with `, ` — the NestJS validation shape).
- Empty bodies resolve to `undefined`.

### `features/<domain>/<domain>-api.ts` — the repository per domain

Every domain folder exposes the same contract shape:

```ts
export type Customer = { … };            // domain types
export type CreateCustomerInput = { … };
export const customersKeys = { … };      // query keys
export const getCustomersRequest = …;    // one function per operation
export const createCustomerRequest = …;
```

Pages never build URLs; they call these functions. Types stay next to their requests (the shared
`types/index.ts` holds only cross-cutting contracts: `Session`, `AppRole`, `NavItem`, calendar).

---

## 8. Authentication and session

1. `POST /auth/login` with `{ email, password }` **only** — the backend rejects unknown fields.
2. The response `{ access_token }` is a JWT. `sessionFromToken` decodes it client-side:
   `sub → user.id`, `email`, `role` (through `normalizeRole`), `exp * 1000 → expiresAt`.
   `name` and `organization` stay empty because the JWT does not carry them; the UI falls back to
   the email.
3. The session is persisted in `localStorage` under `admin-dashboard-template:session`.
4. On boot: an expired session (`expiresAt <= now`) is discarded; a valid one is **revalidated**
   with `GET /auth/profile`, and id/email/role are merged back. Failures are swallowed on purpose —
   `/auth/profile` is admin-only, so a barber or receptionist gets 403 and keeps the JWT-derived
   session rather than being signed out.
5. **Logout is frontend-only**: clear storage, remember the user for the login screen, navigate to
   `/login`. There is no `/auth/logout` endpoint and no refresh token; a 401 is terminal.

`localStorage` keys:

| Key | Content |
| --- | --- |
| `admin-dashboard-template:session` | `{ accessToken, expiresAt, isAuthenticated, user }` |
| `admin-dashboard-template:last-user` | `{ name, email }` of the last account (continue-as card) |
| `admin-dashboard-theme` | active theme id |

> Storing a bearer token in `localStorage` is XSS-readable. Acceptable for this internal tool;
> revisit before exposing the app publicly (httpOnly cookie session would be the upgrade).

## 9. Authorization (RBAC)

Backend roles are exactly `admin | barber | receptionist`. `lib/rbac.ts` maps them into `AppRole`
and denies anything unknown (`normalizeRole` returns `undefined` → `canAccess` is false).

- `RoleRoute` redirects: no session → `/login`; wrong role → `/app/overview`.
- `SidebarNav` and the command palette hide what the role cannot reach.
- Per-action permission helpers live in the feature api modules
  (`canManageCustomers`, `canDeleteCustomers`, `canCreateAppointment`, `canManageAppointment`).

**This is UI convenience, not security.** The NestJS guards are the authority; a token the backend
rejects comes back as 401/403.

> Known debt: the per-action helpers decode the JWT by hand inside `customers-api.ts` and
> `appointments-api.ts` instead of reusing `lib/rbac.ts`. Three copies of the same rule.

---

## 10. Errors, loading, empty states

| Concern | Mechanism | Behaviour |
| --- | --- | --- |
| Render errors | `app/error-boundary.tsx` | mounted globally and around the `Outlet`; reports to monitoring; fallback with “Try again” |
| Route loading | one `Suspense` in `router.tsx` | `StatePanel kind="loading"` while the chunk downloads |
| Data loading | `components/shared/skeletons.tsx` | `KpiGridSkeleton`, `TableSkeleton`, `ChartSkeleton`, `ListSkeleton` — dimension-matched, `role="status"` |
| Data errors | `StatePanel kind="error"` + `onRetry → refetch()` | inline panel, never a blank page |
| Empty | `EmptyState` | explains the state and offers the primary action |
| Mutation failures | `queryClient.mutations.onError → notifyError` | sonner toast with the backend message |
| Mutation success | `notifySuccess` (or domain-specific copy) | toast; destructive actions pair with `ConfirmDialog` |
| Retries | `retry: 1` in the query client | no backoff, no automatic mutation retry, no refresh-token retry |

Convention: **skeletons first**. A page that has data to show never replaces itself with a spinner.

---

## 11. Forms

React Hook Form + Zod, with the schema exported from the dialog module so tests can use it.

- `components/<domain>/<domain>-form-dialog.tsx` owns the dialog; the page owns the `open` state.
- Forms submit through a `useMutation` supplied by the page; validation errors stay inline
  (`FormMessage`), server errors surface as toasts or as a field-level message when the backend
  returns a 409/400.
- `@hookform/resolvers/zod` bridges the two.

---

## 12. Internationalization

`react-i18next`, **one locale: `es`** (`features/i18n/i18n.ts`), bundled in
`features/i18n/locales/es.json`. There is no language switcher and no second bundle.

Used for UI chrome: navigation, common actions, the login screen and the notifications page.
Page-level copy (table headers, section titles, button labels) is written directly in Spanish in
the components — a pragmatic split, not an accident of migration.

> Debt: `es.json` still carries namespaces from the template (`userSettings`, `nav.mail`,
> `nav.billing`, `nav.team`, …) that nothing references.

## 13. Styling and theming

Tailwind CSS **v4, CSS-first** — no `tailwind.config.js`. `src/styles.css` holds the import, the
design tokens and the theme blocks.

Four themes, selected in the UI and persisted: `oneui-ash` (default light), `midnight-ops` (dark),
`sunset-ember`, `forest-deep`. `ThemeProvider` writes `data-theme` and `color-scheme` on `<html>`;
each theme is a `:root[data-theme="…"]` block overriding the same token names, so components never
reference a raw color.

Utilities: `cn()` (clsx + tailwind-merge), CVA variants in `components/ui/*`, `lucide-react` icons.
Fonts: Manrope (UI) and Fraunces (loaded in `index.html` but not wired to a token).
`prefers-reduced-motion` zeroes animations and transitions.

## 14. Accessibility contract

- WCAG 2.2 AA as the floor; `jest-axe` runs on login, dashboard and appointments.
- Skip link, `aria-live` route announcements, focus moved to the page `<h1>` (`tabIndex={-1}`).
- `DataTable`: sortable headers with `aria-sort`, rows focusable and activatable with Enter/Space,
  per-row `aria-label`, sr-only caption, paginated with a live range announcement.
- `DetailDrawer` is a Radix Dialog: focus trap, Escape, labelled title.
- Charts carry `role="img"` + `aria-label`, and each one has an sr-only data table equivalent.

## 15. Testing

| Layer | Tool | Scope |
| --- | --- | --- |
| Unit + component | **Vitest** + Testing Library, jsdom | 15 test files in `src/test`: routing, auth, RBAC, each page, forms, hybrid HTTP routing, error boundary, a11y |
| API mocking in tests | **MSW node server** (`src/test/server.ts`) | registered per test, `onUnhandledRequest: "error"` so a missing stub fails loudly |
| E2E | **Playwright** | `e2e/auth.spec.ts`, `e2e/mobile.spec.ts` (390×844 via `test.use`) |

`renderApp` (in `test/test-app.tsx`) mounts the real router with a configurable history, so routing
is tested as a user experiences it.

> Debt: both Playwright specs still assert template copy in English (`sign in`,
> `switch or remove account`, `invite user`, `search users`) while the UI says `Iniciar sesión`,
> `Cambiar o quitar cuenta`, `Crear usuario`, `Buscar usuarios`.

## 16. Tooling

| Script | Does |
| --- | --- |
| `pnpm dev` | Vite dev server (MSW starts in the browser) |
| `pnpm build` | `tsc -b` typecheck, then `vite build` → `dist/` |
| `pnpm preview` | serve the built bundle |
| `pnpm test` / `test:watch` | Vitest (jsdom) |
| `pnpm e2e` / `e2e:ui` / `e2e:report` | Playwright |
| `pnpm typecheck` | `tsc -b` via project references |
| `pnpm lint` / `lint:fix` | Biome check (also organizes imports) |
| `pnpm format` / `format:check` | Biome formatter |

Husky `pre-commit` runs `lint-staged` → `biome check --write` on staged files.
TypeScript is strict, configured as project references (`tsconfig.app.json` for `src`,
`tsconfig.node.json` for `vite.config.ts`), with the `@/* → src/*` alias in both Vite and TS.

## 17. Mock backend (MSW)

Started in `main.tsx` **before** React renders, unless `VITE_ENABLE_MOCK_API === "false"`.

| Endpoint | Mocked |
| --- | --- |
| `POST /auth/login`, `GET /auth/profile` | yes |
| `GET /customers`, `/barbers`, `/services`, `/appointments`, `/appointments/dashboard/stats` | yes |
| `GET /users`, `POST /users` | yes |
| `GET /customers/:id`, `/appointments/:id`, `/users/:id` | **no** |
| every `POST`/`PATCH`/`DELETE` on customers, barbers, services, appointments | **no** |
| the whole `/notifications` surface | **no** |

Unhandled requests are `bypass`ed to the network. In demo mode (no `VITE_API_BASE_URL`) that means
Vite answers `/customers` POST with `index.html`, and `http()` fails on `JSON.parse` instead of
producing an `HttpError`. **The demo is read-only**; mutations and the whole notifications feature
require the real backend.

## 18. Deployment

- Output is static (`dist/`): any static host works. `vercel.json` rewrites every path to
  `/index.html` so client routes resolve on a deep link.
- Configuration is read at **build** time from `VITE_*` variables:
  `VITE_API_BASE_URL`, `VITE_ENABLE_MOCK_API`, `VITE_SENTRY_DSN`, `VITE_APP_ENV`.
- Monitoring is opt-in: without `VITE_SENTRY_DSN`, `lib/monitoring.ts` degrades to `console`
  and still forwards `window.error` / `unhandledrejection`.
- No CI pipeline is defined in this repository (there is no `.github/` directory).
- `Dockerfile`: the dev and builder stages are fine, but the production stage ends with
  `CMD ["node", "dist/server/entry.mjs"]`. A Vite build never emits that file, so the production
  image cannot start as written.

## 19. Known gaps

Ordered by impact, each verifiable in the code:

1. **The demo backend is read-only** (§17) — mutations and notifications are unmocked.
2. **RBAC logic is duplicated**: hand-rolled JWT decoding in `customers-api.ts` and
   `appointments-api.ts` instead of `lib/rbac.ts`.
3. **`notifications-page.tsx` has no error branch** — a failed request renders as “no notifications”.
4. **Inconsistent mutation feedback**: `users-page.tsx` calls `toast.success/error` directly
   instead of `notifyError`/`notifySuccess`.
5. **`DataTable` sorting is ignored when `pagination` is passed** — the slice is taken from the
   unsorted rows.
6. **Optimistic notification read targets a cache key that does not exist**
   (`list("user", "")` vs the real `userId`), so the optimistic patch misses.
7. **Playwright specs assert template copy** in English (§15).
8. **`index.html` still declares `lang="en"` and the title “Admin Dashboard Template”**.
9. **Unused artifacts**: `components/ui/switch.tsx`, `lib/download.ts`, `FormSkeleton`,
   17 unreachable icons in `nav-icons.ts`, template i18n namespaces, `resetMockState` (no-op).
10. **`Dockerfile` production CMD is broken** (§18).
11. **`KpiCard`'s `kpi`/sparkline branch and `lib/format.ts`** are unreachable from current pages.

## 20. Adding a module

The walkthrough, in the order the existing modules use:

1. `features/<module>/<module>-api.ts` — domain types, `<module>Keys`, one request function per
   operation, built on `http()`. Add `<module>-errors.ts` if the backend needs status mapping.
2. `components/<module>/<module>-form-dialog.tsx` — RHF + Zod, schema exported.
3. `pages/<module>-page.tsx` — `useAuth()` for `userId`, `useQuery` with the feature keys,
   `useMutation` + `invalidateQueries(<module>Keys.all)`, skeletons/`StatePanel`/`EmptyState`,
   `DataTable`, `ConfirmDialog` for destructive actions.
4. `components/layout/nav-items.ts` — one item (label key, href, icon, `roles`).
5. `components/layout/nav-icons.ts` — the icon, if it is new.
6. `app/router.tsx` — `lazy()` import + `<Route>` inside `AppShell`, wrapped in `RoleRoute` when
   the module is role-restricted.
7. `features/i18n/locales/es.json` — `nav.<module>` (and a group label for a new group).
8. `mocks/` — seed data plus a handler for **every** method the module uses, not only `GET`.
9. `lib/http.ts` — add the route to `REAL_API_ROUTES` **when the backend implements it**.
10. `src/test/<module>.test.tsx` — a page test with a valid session in `localStorage`
    and MSW stubs for the endpoints it reads.

## 21. Glossary

| Term | Meaning |
| --- | --- |
| Session | Client-side auth object `{ accessToken, expiresAt, isAuthenticated, user }` in `localStorage` |
| AppRole | `admin \| barber \| receptionist` — normalized backend role |
| Hybrid mode | Applying `VITE_API_BASE_URL` only to `REAL_API_ROUTES`; everything else stays mocked |
| MSW | Mock Service Worker: intercepts `fetch` in the browser and in tests |
| Query key | TanStack Query cache identifier, declared per feature and namespaced by `userId` |
| `http()` | The single fetch wrapper in `lib/http.ts` |
| StatePanel | Shared inline loading/error panel with an optional retry action |
| `renderApp` | Test helper that mounts the real router with a given history |
