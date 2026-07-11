# Architecture Audit

_Audit date: 2026-07-10. Branch: `master` (clean). Package name: `dashboard-boilerplate`._

This document describes the current state of the codebase as found — including scaffolding that exists but is not yet wired up. No application code was modified as part of this audit.

## Current architecture

### Overview

A client-side-only React 19 SPA built with Vite 7 (SWC), TypeScript (strict), TanStack Router for file-based routing, and Tailwind CSS 4 with shadcn/ui-style components (Radix primitives under `src/components/ui/`). There is no server-side rendering and no backend in this repo; the app is intended to talk to a REST API via axios, though that integration is scaffolded but not yet used.

Entry flow: `src/main.tsx` mounts `<App />` (and imports `i18n.ts` for side effects) → `src/App.tsx` creates the router from the generated `src/routeTree.gen.ts`, wraps it in `QueryClientProvider`, and injects auth state into the router context.

### Routing

- **TanStack Router with file-based routes** under `src/routes/`, generated into `src/routeTree.gen.ts` by `@tanstack/router-plugin` (configured in `vite.config.ts` with `autoCodeSplitting: true`).
- Route structure:
  - `__root.tsx` — root route created with `createRootRouteWithContext<RouterContext>()`; renders `<Outlet />` inside a `Suspense` boundary (for i18n loading) plus router devtools.
  - `index.tsx` — placeholder landing page with links to login/register/dashboard.
  - `_auth.tsx` — pathless layout for unauthenticated pages (login/register split-panel shell). Its `beforeLoad` redirects to `/dashboard` if already authenticated.
  - `_auth/login.lazy.tsx`, `_auth/register.lazy.tsx` — lazy-loaded auth pages rendering `LoginForm` / `SignupForm`.
  - `_authenticated.tsx` — pathless guard layout. Its `beforeLoad` redirects to `/login` when `context.isAuthenticated` is false.
  - `_authenticated/dashboard.lazy.tsx` — the shadcn dashboard (sidebar, cards, chart, data table) fed by static `src/lib/data.json`.
- Router options: `defaultPreload: "intent"`, `defaultPendingMs: 0`.
- `src/backup/` holds a previous, more elaborate route tree (public/admin/client sections, locale-prefixed blog routes, search with Zod schemas). It is dead code kept outside `src/routes/` so the plugin ignores it.

### Authentication

Authentication is **scaffolding only — it does not work end to end**:

- `src/lib/use-router-context-state.tsx` holds the auth state: a `role` (`"admin" | "client" | null`) persisted to `localStorage` under `userRole`, with `login(role)` / `logout()` setters. This state is passed into the router context by `App.tsx`, and route guards read it in `beforeLoad`.
- **`isAuthenticated` is hardcoded to `false`** in that hook (`src/lib/use-router-context-state.tsx:35`). As a result, `/dashboard` always redirects to `/login`, regardless of role. The role/login/logout machinery is effectively inert.
- `LoginForm` and `SignupForm` are pure markup — no submit handler, no call to `login()` or to the API, and the "Sign up" link uses a raw `<a href>` rather than a router `Link` (full page reload).
- `src/lib/api-client.ts` anticipates token-based auth: a request interceptor attaches `Authorization: Bearer <accessToken>` and `X-Workspace-Id` from `localStorage`, and `apiEndpoints` defines `/auth/login`, `/auth/register`, `/auth/refresh`, `/auth/logout`, `/auth/me` plus users/workspace/invitation endpoints. A 401-handling response interceptor is present but commented out. Nothing imports `apiClient` yet.
- There is no token refresh logic, no session validation on load, and tokens would live in `localStorage` (XSS-readable) rather than httpOnly cookies.

### Data fetching

- **TanStack Query v5** is installed and a `QueryClientProvider` wraps the app, but **no component or route currently uses `useQuery`/`useMutation`**.
- Two `QueryClient`s exist:
  - `src/App.tsx:7` creates a bare `new QueryClient()` — this is the one actually used.
  - `src/lib/query-client.ts` exports a carefully configured client (5-min `staleTime`, 30-min `gcTime`, status-aware retry policy, `refetchOnWindowFocus: false`) — **this one is never imported**.
- Actual data sources today: static JSON (`src/lib/data.json` imported by the dashboard; a duplicate copy sits at `src/app/dashboard/data.json`) and an in-memory mock layer (`src/lib/mock.ts`, ~500 lines of typed fake e-commerce/blog/reports data with async getter functions) that only the `src/backup/` routes consume.
- `axios` is the intended HTTP client via the `apiClient` instance (10s timeout, `VITE_API_URL` base URL).

### State management

There is no dedicated state library (no Redux/Zustand/Jotai). State is handled by:

- **Router context** (`RouterContext` in `src/routes/__root.tsx`) as the app-level state carrier for auth (`role`, `login`, `logout`, `isAdmin`, `isClient`, `isAuthenticated`, `queryClient`), populated per-render from `useRouterContextState`.
- **`localStorage`** for persistence: `userRole` (written by the hook), and `accessToken` / `workspaceId` (read by the API client, though nothing writes them yet).
- **Local component state** for UI concerns (sidebar via `SidebarProvider` context, `use-mobile` hook, chart/table state inside the dashboard components).
- Server-state caching is delegated to React Query once it's actually used.

### Internationalization

`i18n.ts` (repo root) configures i18next with `i18next-http-backend` (loads JSON from `public/locales/{en,fr}/{common,translations}.json`), browser language detection, English fallback, and `debug: true` (noisy console output, should be dev-only). The root route's `Suspense` covers translation loading. Almost no component currently calls `useTranslation` in the active route tree.

### Styling

Tailwind CSS 4 via the `@tailwindcss/vite` plugin, with theme tokens in `src/index.css`, `class-variance-authority` + `tailwind-merge`/`clsx` (`cn()` in `src/lib/utils.ts`), and `next-themes` for dark mode. **Despite the repo folder name (`react-sass-boilerplate`), there is no Sass in the project** — no `.scss` files and no `sass` dependency.

### Environment configuration

- Vite convention: only `VITE_`-prefixed vars are exposed to client code via `import.meta.env`.
- `.env` and `.env.development` both exist with identical content: `NODE_ENV=development` and `VITE_API_URL=http://api:5173` (a Docker-network-style hostname that won't resolve outside a compose network; `api-client.ts` falls back to `http://localhost:3000/api/v1` when unset).
- **`.env` is committed to git** and is not listed in `.gitignore`. It holds nothing sensitive today, but the pattern invites leaking secrets later.
- `NODE_ENV` in a `.env` file has no effect on Vite (Vite manages mode itself) — it's dead configuration.
- Deployment config: `Dockerfile` (multi-stage build → nginx), `Dockerfile.dev` (hot-reload dev container), and `nginx.conf` (SPA `try_files` fallback, long-cache static assets, basic security headers, gzip). See risks below — the Dockerfiles do not match this repo.

## Major dependencies

| Dependency | Version | Role |
|---|---|---|
| react / react-dom | ^19.1.1 | UI framework |
| @tanstack/react-router (+ router-plugin, devtools) | ^1.132.x | File-based routing, code-gen, code splitting |
| @tanstack/react-query (+ devtools) | ^5.90.2 | Server-state caching (installed, not yet used) |
| @tanstack/react-table | ^8.21.3 | Dashboard data table |
| axios | ^1.12.2 | HTTP client (scaffolded, not yet used) |
| tailwindcss + @tailwindcss/vite | ^4.1.14 | Styling |
| Radix UI packages (dialog, dropdown, select, …) | various | Headless primitives behind `components/ui/` |
| class-variance-authority, clsx, tailwind-merge | — | Component variant/class utilities |
| i18next + react-i18next + http-backend + language-detector | ^25 / ^16 | Internationalization |
| zod | ^3.25.76 | Schema validation (only used in `src/backup/`) |
| @dnd-kit/* | — | Drag-and-drop for the dashboard table |
| recharts | ^2.15.4 | Dashboard charts |
| lucide-react, @tabler/icons-react | — | Two overlapping icon libraries |
| sonner, vaul, next-themes | — | Toasts, drawers, theming |
| jsonwebtoken (+ @types) | ^9.0.2 | **Node-only JWT library in a browser app — unusable in the client bundle and unused; should be removed** |
| vite + @vitejs/plugin-react-swc | ^7.1.7 / ^4.1.0 | Build tooling |
| typescript | ~5.8.3 | Type checking (strict mode) |
| eslint 9 + typescript-eslint + react-hooks/refresh plugins | — | Linting (flat config) |
| @playwright/test | ^1.55.1 | E2E testing |

## Available scripts

From `package.json`:

| Script | Command | Notes |
|---|---|---|
| `npm run dev` | `vite` | Dev server on `0.0.0.0:5173`, polling file watch (Docker-friendly) |
| `npm run build` | `tsc && vite build` | Type-check then production build |
| `npm run lint` | `eslint .` | Flat config, `dist/` ignored |
| `npm run preview` | `vite preview` | Serve the production build locally |
| `npm run test:e2e` | `playwright test` | Runs `tests/` across Chromium/Firefox/WebKit |

There is no unit-test runner (no Vitest/Jest), no `format` script (no Prettier config), and no CI workflow in the repo.

## Known technical risks

1. **Authentication is non-functional and silently broken.** `isAuthenticated` is hardcoded to `false` (`src/lib/use-router-context-state.tsx:35`), so the `/dashboard` guard always redirects to `/login`; the login form has no submit handler, so there is no way to authenticate. The role-persistence logic that does exist trusts a bare `localStorage` value with no token or server validation.
2. **The Dockerfiles belong to a different project.** Both `Dockerfile` and `Dockerfile.dev` assume a pnpm + Turborepo monorepo (`pnpm-workspace.yaml`, `turbo.json`, `apps/client`, `packages/*`) — none of which exist here (the repo uses npm with `package-lock.json`). Any docker build will fail at the first `COPY`. The `nginx.conf` is also referenced at a path (`apps/client/nginx.conf`) that doesn't exist.
3. **`.env` is committed to version control** and not gitignored. Combined with the token-in-`localStorage` design in `api-client.ts` (XSS-exposed, no refresh flow, 401 handling commented out), the security posture around config and credentials is weak.
4. **Two QueryClients, one of them dead.** The tuned client in `src/lib/query-client.ts` is never imported; the app uses an unconfigured `new QueryClient()` from `App.tsx`. When data fetching is eventually wired up, defaults (aggressive refetching, no retry policy) will apply, contrary to what the codebase appears to configure.
5. **Significant dead code and drift.** `src/backup/` (an entire legacy route tree, including a Windows `Zone.Identifier` artifact file), `src/lib/mock.ts`, duplicate `data.json` files (`src/lib/` and `src/app/dashboard/`), the unused `jsonwebtoken` dependency, two icon libraries, and debug `console.log` calls in the auth hook and `_auth` layout. This inflates the bundle-adjacent surface and misleads readers about what's live.
6. **No automated quality gates.** The only test is Playwright's default example spec (it tests playwright.dev, not this app), there are no unit tests, no CI, and i18next runs with `debug: true` unconditionally.
7. **Naming/documentation mismatch.** The repo is named `react-sass-boilerplate` but contains no Sass (it's Tailwind), and the README is the untouched Vite template — neither describes the actual stack, which will confuse new contributors.

## Recommended first three improvements

1. **Make authentication real.** Wire `LoginForm`/`SignupForm` to `apiEndpoints.auth` via React Query mutations, derive `isAuthenticated` from an actual session (token presence validated by `/auth/me`) instead of the hardcoded `false`, enable the 401 response interceptor with a refresh flow, and remove the `console.log` debugging. This unblocks the entire `_authenticated` section of the app, which is currently unreachable.
2. **Fix the delivery pipeline.** Rewrite `Dockerfile`/`Dockerfile.dev` for this repo's actual npm + single-package layout (or delete them until needed), gitignore `.env` and commit a `.env.example` instead, and add a minimal CI workflow that runs `npm run lint`, `npm run build`, and a real Playwright smoke test against the app (replacing the example spec).
3. **Delete the dead weight and consolidate.** Remove `src/backup/`, the duplicate `data.json`, `jsonwebtoken`, and one of the two icon libraries; make the app use the configured client from `src/lib/query-client.ts` instead of the bare one in `App.tsx`; gate i18next `debug` on `import.meta.env.DEV`; and update the README/repo naming to describe the actual stack. This shrinks the audit surface so the remaining code is trustworthy.
