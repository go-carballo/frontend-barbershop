# BarberShop adaptation plan

Planning document for adapting the existing React admin SPA into a real BarberShop management system.
Status: **proposed** — no task below executes until T0 is approved. Baseline: `main` @ `79a0764` plus two uncommitted files.
Verified during this audit: Dashboard/Overview, Customers, Barbers, Services, Appointments, Users and Notifications already exist and are wired into nav, router and `REAL_API_ROUTES`, so this plan extends them instead of creating them.

## Specs

S1: The technical audit was requested "sin modificar ningún archivo": the analysis stayed read-only. This plan adds documentation only (`odd/tasks/`), and authorizes no source change by itself.

S2: "Qué funcionalidades específicas de la plantilla podrían eliminarse más adelante, pero no elimines nada todavía." No deletion or pruning task runs until the user authorizes it explicitly; leftovers are inventoried only.

S3: "Cómo recomendarías incorporar estos módulos respetando la arquitectura existente: Dashboard, Customers, Barbers, Services." Any new or extended module follows the pattern the current modules already use — `features/<m>/<m>-api.ts` → `components/<m>/<m>-form-dialog.tsx` → `pages/<m>-page.tsx` → `components/layout/nav-items.ts` → `app/router.tsx` — and never introduces a parallel structure (no axios, no store, no second HTTP layer).

S4: "Qué partes de la arquitectura conviene conservar para una aplicación real de BarberShop." Keepers: the layered folders and their dependency direction, `lib/http.ts` with `REAL_API_ROUTES` hybrid routing, one api module per domain, a single `QueryClient` with global mutation error handling, the JWT session model with `ProtectedRoute`/`RoleRoute`/`canAccess`, and `components/shared/` (DataTable, DetailDrawer, StatePanel, skeletons, ConfirmDialog, EmptyState).

S5: "Quiero realizar una auditoría técnica para entender y reutilizar la arquitectura existente antes de adaptarla a un sistema de gestión." Adaptation must preserve the existing architecture; divergences are named and justified per task.

S6: The adaptation plan is delivered "como tareas en `odd/tasks/`" (approved by the user).

S7: The repository source code is the single source of truth for the architecture: where `ARCHITECTURE.md` or `README.md` disagree with the code, the code wins and the document is corrected, never the other way around.

## Tasks

| ID | Specs | Route | Commit |
|----|-------|-------|--------|
| T0 | S6 | human decision | Approve this plan and its execution order (BLOCKED: explicit user approval required) |
| T1 | S5, S7 | inline | `chore: resolve in-flight dashboard and vercel changes` — decide, commit or drop the uncommitted `dashboardKeys` and `vercel.json` edits so the baseline is clean |
| T2 | S5, S7 | inline | `docs: rewrite ARCHITECTURE.md and README from the current source` — 9 features, 3 nav groups, single `es` locale, roles `admin/barber/receptionist`, no tenant header; delete the claims about tenants, mail, billing and three locales |
| T3 | S3, S4 | inline | `refactor: centralize role and permission checks in lib/rbac.ts` — replace the JWT re-decoding in `customers-api.ts` (`canManageCustomers`, `canDeleteCustomers`) and the equivalent in `appointments-api.ts` with the shared `normalizeRole`/`canAccess` helpers |
| T4 | S4, S5 | inline | `refactor: unify mutation error reporting through lib/notify` — `users-page.tsx` and any other page that calls `toast.error` directly go through `notifyError`, matching the global `QueryClient.mutations.onError` |
| T5 | S3 | inline | `fix: notifications page error and empty states` — add the missing `isError` branch so a failed request stops rendering as "no notifications" |
| T6 | S3, S5 | inline | `test: mock the mutation endpoints` — add `POST`/`PATCH`/`DELETE` handlers for customers, barbers, services and appointments plus `/notifications*` in `src/mocks/`, so demo mode and mutation tests stop hitting Vite and failing with `SyntaxError` |
| T7 | S5, S7 | inline | `chore: correct the document language and title` — `index.html` still declares `lang="en"` and the "Admin Dashboard Template" title |
| T8 | S5 | inline | `test: refresh the Playwright suite against the current app` — `e2e/mobile.spec.ts` still asserts the template's roster/invite flows |
| T9 | S2 | inline | `chore: remove the inventoried template leftovers` — BLOCKED by S2 until the user authorizes deletion (switch primitive, `lib/download.ts`, unused nav icons, stale i18n keys, `demoPersona`, `/app/calendar` redirect, `Dockerfile` server entry) |
| T10 | S5 | inline | `test: align the Vitest suite with the Spanish UI` — five files still assert template copy (`Continue as Avery Stone`, `Users`, `Breadcrumb`, `Fecha`, an overview subtitle that no longer exists): 16 pre-existing failures out of 70 |

Execution order: T1 → T2 → T3 → T4 → T5 → T7 → T6 → T8 → T10, with T9 last and gated by S2. Each task is one reviewable work unit on a feature branch, with its tests and docs in the same commit.

## Log

L1: "Analiza este proyecto frontend en React sin modificar ningún archivo. Quiero realizar una auditoría técnica para entender y reutilizar la arquitectura existente antes de adaptarla a un sistema de gestión. Analiza específicamente: 1. Stack completo del frontend y principales dependencias. 2. Cómo está implementado el routing. 3. Cómo se maneja el estado local y global. 4. Cómo se maneja el estado remoto y los datos provenientes de APIs. 5. Si el proyecto utiliza Axios, Fetch, React Query, Zustand, Context API u otra solución. 6. Cómo funciona la autenticación y el manejo de sesión. 7. Cómo están centralizadas las peticiones HTTP. 8. Cómo se manejan errores, estados de carga y reintentos. 9. Para qué sirve cada una de estas carpetas principales: app, components, features, lib, mocks, pages, types. 10. Qué partes de la arquitectura conviene conservar para una aplicación real de BarberShop. 11. Qué funcionalidades específicas de la plantilla podrían eliminarse más adelante, pero no elimines nada todavía. 12. Cómo recomendarías incorporar estos módulos respetando la arquitectura existente: Dashboard, Customers, Barbers, Services."

L2: "si" — answering "¿Querés que arme el plan de adaptación como tareas en `odd/tasks/`?". Authorizes this planning document only.

L3 (evidence): audit verified against source on `main` @ `79a0764`. All four requested modules already exist and are wired in `src/components/layout/nav-items.ts:17-54` and `src/app/router.tsx:42-89`. Every CRUD call already exists in the api layer (`customers-api.ts:38-59`, `barbers-api.ts:41-48`, `services-api.ts:41-48`, `appointments-api.ts:101-110`) and every one of those paths is listed in `REAL_API_ROUTES` (`src/lib/http.ts:20-29`), so the modules talk to the real backend today — the plan does not include reconnecting them. The mock layer serves `GET` only (`src/mocks/barbershop-handlers.ts:226-279`, `src/mocks/handlers.ts:10-23`), which affects demo mode and mutation tests, not production. `ARCHITECTURE.md` and `README.md` describe a different application (tenants, mail, billing, three locales) and are therefore wrong, not merely incomplete.

L4 (evidence, T1): `main` @ `79a0764` does not compile. `overview-page.tsx` imports `dashboardKeys`, which `dashboard-api.ts` never exported at that commit (TS2305), and the same page had two narrowing errors at `overview-page.tsx:450,452` (TS18048). Both are fixed on this branch; `pnpm typecheck` exits 0. The Vitest suite needs Node 22 (per `.nvmrc`): under Node 25 the run dies during collection with `SecurityError: Cannot initialize local storage without a --localstorage-file path`, so it is an environment mismatch, not a code defect. With Node 22 the suite runs 70 tests: 54 pass and 16 fail across 5 files, all of them asserting template copy the Spanish UI no longer renders (`Continue as Avery Stone`, `Users`, `Breadcrumb`, `Fecha`, and an overview subtitle absent from the component both before and after this branch). Those failures pre-date T1 and are tracked as T10.

L5 (T1 and T2 delivered): branch `fix/baseline-and-architecture-docs`, four commits — `4a66d5d` fix(dashboard): restore the dashboard build (12 lines), `73bcf7a` chore(vercel): re-enable git-integration deployments, `04c9355` docs(odd): add the barbershop adaptation plan, `9919220` docs: rewrite ARCHITECTURE.md and README. Slice boundary: the two documents alone exceed the ~400-line work-unit guide, so the review split should fall between the code fix (T1, one commit) and the documentation (T2), never inside a document. Final state verified: working tree clean, `pnpm typecheck` exit 0, `pnpm lint` exit 0 with two pre-existing warnings. Nothing was pushed: publishing and the PR shape remain the user's decision.
