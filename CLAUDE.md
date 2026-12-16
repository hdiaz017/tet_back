# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Package manager is pnpm. There is no build, lint, or test setup (no test runner configured).

- `pnpm dev` — run with `tsx watch src/main.ts`
- `pnpm start` — run once with `tsx src/main.ts`
- `pnpm exec tsc --noEmit` — type-check (strict, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`)
- `pnpm exec drizzle-kit generate` / `migrate` — manage migrations in `drizzle/` (schema: `src/infrastructure/db/schema.ts`; config reads `DATABASE_URL`)

Env vars (see `.env.example`, which only lists `DATABASE_URL`): `DATABASE_URL` (Postgres ≥ 15), `PORT`, `CORS_ORIGIN` (default `http://localhost:5173`), `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`.

## Architecture

Express 5 + Drizzle ORM (Postgres) backend for a store / POS, written in TypeScript ESM, using a clean-architecture layout under `src/`:

- `core/` — framework-free domain: `entities`, `repositories` (interfaces), `ports` (e.g. `IAuthRepository`), `errors`, and `use-cases` (one class per use case with an `execute` method; `create_sale.command.ts` is the input DTO).
- `infrastructure/` — implementations: Drizzle repositories (`repositories/`, `db/db.ts`, `db/schema.ts`), Supabase auth (`auth/`), and the auth middleware factory.
- `web/` — Express `Server`, routes, controllers.

Wiring: `main.ts` → `Server.start()` builds the Supabase auth repo → `VerifyTokenUseCase` → `createAuthMiddleware`, and passes the `authenticate` middleware into `AppRoutes.create()`. Controllers instantiate their own Drizzle repositories and use cases in their constructors (no DI container). Auth is a Bearer token verified against Supabase and sets `req.user`.

Things that are easy to miss:
- `web/routes/app.routes.ts` is the only router actually mounted. `product.routes.ts` and `sale.routes.ts` are unused leftovers.
- Auth is applied per-route there. Currently `POST /api/sales`, `GET /api/sales/external/:externalSaleId`, the product GETs, and `GET /health` are intentionally public (the POS posts sales without a token); the rest require auth.
- `GET /health` runs `select 1` through `db`: `200 {"status":"ok"}` if the DB answers, `503 {"status":"error"}` otherwise. It exists so the backend on Render (Free plan, sleeps after ~15 min idle) can be kept awake.
- `.github/workflows/keep-alive.yml` pings `$HEALTH_URL/health` (repo secret `HEALTH_URL` = Render base URL, no trailing slash) every 5 min, Mon–Fri 15:15–20:00 UTC (09:15–14:00 CDMX, UTC-6, no DST). GitHub cron is always UTC, so adjust the hours if Mexico reintroduces DST. It also supports manual `workflow_dispatch`. GitHub disables scheduled workflows after 60 days without repo activity.
- Frontend note (not implemented here): on opening the POS, call `GET /health` and show a "connecting" state until it returns `200`, so the cashier knows the server is waking up.
- Sales are offline-first: the POS client generates the sale ID and sends it as `externalSaleId`. The server DB generates its own `id`. Creation is expected to be idempotent per `externalSaleId` (the client treats 409 as success, 400/404 as non-retryable, 5xx as retryable).
- `infrastructure/db/indexeddb.ts` (Dexie) and `infrastructure/sync/sync.service.ts` define the client-side offline queue and sync logic (retry with exponential backoff, posts to `/api/sales`). They use browser IndexedDB and aren't wired into the server; they look like shared/reference code for the frontend.
- Code and comments are a mix of English and Spanish.
