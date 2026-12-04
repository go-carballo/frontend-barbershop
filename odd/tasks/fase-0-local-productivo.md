# Phase 0 — a barbershop can actually run on this

Specification for the four items that separate "demo" from "a shop can use it daily": working schedules,
overlap validation, a health endpoint and centralized permissions.
Status: **proposed** — no task executes until approved. Scope serves sales models A, B and C, so it introduces
no tenant concept.

## Specs

S1: Motivation, verbatim: "me gustaria saber con gentle que mejoras le podriamos hacer a nivel funcional a la aplicacion, me gustaria dejarla productiva y poder venderla". Phase 0 delivers exactly the four items approved — working schedules, overlap validation, health check, centralized RBAC — and nothing else. Multi-tenant, payments, public booking, reminders and reports are explicitly out of scope.

S2: A barber has a **weekly working schedule**: for each weekday, zero or more `[start, end)` windows. It is persisted server-side, exposed through the API and edited in the UI from the barber's row.
  - Decision: a barber with **no schedule configured** is treated as *unconstrained* (not as "unavailable"), so existing data keeps working and adoption is opt-in. The UI shows a warning ("sin horarios definidos") wherever it matters. Enforcing a schedule is what turns the feature on.

S3: Creating or editing an appointment must be **rejected** when it overlaps another appointment of the same barber on the same date. Overlap compares `[startTime, endTime)` intervals; appointments with status `cancelled` never block; an edit never conflicts with itself. Rejection returns **409** with a message naming the conflicting time, and the stored data is left unchanged.

S4: When the barber **has** a schedule for that weekday, the appointment window must fit **inside one** working window. Outside it, the request is rejected with **409** and a message naming the allowed range. (Barbers without a schedule follow S2: no constraint.)

S5: `GET /health` answers **without authentication**: `200 {status:"ok", database:"up"}` when the database answers a trivial query, `503 {status:"degraded", database:"down"}` when it does not. It must not require the DB to boot, or the platform cannot tell "starting" from "broken".

S6: Frontend role and permission decisions come from `src/lib/rbac.ts` **only**. No api module decodes the JWT itself. `canManageCustomers`, `canDeleteCustomers`, `canCreateAppointment` and `canManageAppointment` move there, keeping their observable behaviour identical: `admin` deletes customers, `admin` and `receptionist` manage them, `barber` cannot, and an unknown role is denied.

S7: The appointment form surfaces an S3/S4 rejection **inline**, in the same place as a validation error, without clearing what the user typed and without a full-page error.

S8: Every rule above is proven through the public interface — HTTP status, exact message, and the persisted state — not by asserting internals. A rejected appointment leaves both the row count and the affected appointment unchanged.

## Tasks

| ID | Specs | Route | Commit |
|----|-------|-------|--------|
| T1 | S5 | backend | `feat(health): add an unauthenticated health endpoint` — cheapest item, and it unblocks diagnosing every later deploy |
| T2 | S3 | backend | `fix(appointments): name the occupied window in the conflict message` — the overlap rejection already existed; the message now names the window so the desk can act on it |
| T3 | S2 | backend | `feat(schedules): add barber working hours` — entity, migration, per-weekday windows |
| T4 | S2 | backend | `feat(schedules): expose schedule CRUD` — read and replace a barber's week in one call |
| T5 | S4 | backend | `feat(appointments): enforce the barber schedule` — fit-inside-a-window check, unconfigured barbers unconstrained |
| T6 | S2 | frontend | `feat(barbers): edit weekly working hours` — dialog on the barbers table, plus the "sin horarios" warning |
| T7 | S7 | frontend | `feat(appointments): show scheduling conflicts in the form` — inline message, values preserved |
| T8 | S6 | frontend | `refactor(rbac): centralize permission checks in lib/rbac.ts` — returns the same decisions the three current call sites make |

Execution order: T1 → T2 → T3 → T4 → T5 → T6 → T7 → T8. Each is one reviewable work unit with its tests in the same commit; backend units land on `feature/notifications-backend`-style branches and reach `main` through a reviewed merge, frontend units on their own branch.

## Out of scope

Named here so nobody assumes them: configurable branding (shop name/logo), deploy automation, reminders, reports and exports, public booking, payments, multi-branch, multi-tenant, cookie-based sessions.

## Log

L1: "me gustaria saber con gentle que mejoras le podriamos hacer a nivel funcional a la aplicaciòn, me gustaria dejarla productiva y poder venderla."

L2: "que seria saas multi local?"

L3: "el modelo A/C q seria?"

L4: (answering the sales-model question) "Todavía no sé" — Phase 0 is selected precisely because it serves all three models; the model decision stays open.

L5: "si" — approving this Phase 0 document. Authorizes planning only, not execution.

L6 (evidence, current code): the domain has no availability at all. `Barber` carries only `name`, `email`, `phone`, `specialty`, `isActive` — no working hours. The API exposes no health endpoint, so a platform cannot distinguish a starting container from a broken one — and there is no way to tell a stopped free-tier instance from an outage. On the frontend, the JWT is decoded by hand in `customers-api.ts` and `appointments-api.ts` in addition to `lib/rbac.ts`, which is the same rule implemented three times.

L7 (correction, T1 and T2 delivered): this document's first evidence entry claimed `AppointmentsService` never checked for collisions. **That was wrong.** `checkConflict` already existed and was already called by both `create` and `update`, with the right semantics (half-open intervals, cancelled excluded, `excludeId` on update, `validateTimeRange` before it). T2 therefore shipped only the improvement that was genuinely missing: the 409 message now names the occupied window instead of saying only that a conflict exists. T1 shipped the endpoint that truly did not exist.

Both landed with tests (29 passing, up from 22) and proved RED first: with the previous message, four of the six appointment tests failed on the expected text. Two injection sites changed to explicit tokens (`@InjectDataSource()`, `@Inject(EventEmitter2)`) because type-based injection depends on `emitDecoratorMetadata`, which esbuild does not emit under Vitest — without it those services are uninstantiable in tests.
