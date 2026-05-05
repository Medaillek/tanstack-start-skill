# TanStack Start Reference Index

## Routing

| Reference | Focus | Use When |
|-----------|-------|----------|
| `router-and-root.md` | Router creation and root document shell | Creating `src/router.tsx`, fixing `getRouter()`, editing `__root.tsx`, checking `HeadContent` and `Scripts` placement |
| `file-naming-and-layouts.md` | File-based route structure and nesting semantics | Adding or renaming route files, introducing layouts, route groups, or pathless routes |
| `params-search-navigation.md` | Dynamic params, typed search state, and navigation | Building param routes, adding `validateSearch`, implementing `Link` and `useNavigate` |

## Data Loading

| Reference | Focus | Use When |
|-----------|-------|----------|
| `data-loading.md` | Route loaders, loader cache controls, deferred data, external cache integration | Configuring `loader`/`loaderDeps`, tuning `staleTime`/`gcTime`, using `defer`/`Await`, wiring TanStack Query with loaders |

## Server & Runtime

| Reference | Focus | Use When |
|-----------|-------|----------|
| `execution-model.md` | Code execution model: isomorphic code, `.server.ts`/`.client.ts`, `ClientOnly` | Fixing "browser API in SSR" errors, splitting client-only code, understanding import protection |
| `environment-variables.md` | `VITE_` prefix, module-scope safety, Zod validation | Adding env vars, preventing secrets leaking to client, setting up `env.ts` |
| `server-functions.md` | `createServerFn` GET/POST, input validation, auth, cache headers, static server functions, server components | Adding data fetching, mutations, RPC calls, securing endpoints |
| `middleware.md` | Request/function middleware, context passing, error boundaries, server routes | Adding auth guards, logging, CSRF, custom API handlers |

## Rendering

| Reference | Focus | Use When |
|-----------|-------|----------|
| `ssr-and-rendering.md` | Hydration errors, selective SSR (`ssr: false`/`'data-only'`), SPA mode, static prerendering, ISR | Fixing React hydration mismatches, disabling SSR for canvas/chart components, deploying to CDN |
| `entry-points.md` | Custom `src/server.ts` and `src/client.tsx`, Early Hints, CDN asset URL rewrites | Injecting per-request context, adding HTTP 103, prefixing assets with a CDN origin |

## Deployment & Auth

| Reference | Focus | Use When |
|-----------|-------|----------|
| `deployment.md` | Cloudflare Workers, Netlify, Railway, Node.js/Docker, Bun, Vercel | Deploying or migrating hosting providers |
| `authentication.md` | Session cookies, route protection pattern, server function auth, Better Auth, databases | Implementing login/logout, protecting pages, integrating an auth library |

## Integrations

| Reference | Focus | Use When |
|-----------|-------|----------|
| `integrations.md` | Path aliases, Tailwind CSS v4, SEO head tags, Markdown rendering, observability (OTel/Sentry), LLM optimization | Adding `~/` alias, configuring Tailwind v4, setting page titles/meta, rendering markdown content |

## Recommended Reading Order

**New project setup:**
1. `router-and-root.md`
2. `file-naming-and-layouts.md`
3. `execution-model.md`
4. `environment-variables.md`

**Adding a feature page with data:**
1. `file-naming-and-layouts.md`
2. `params-search-navigation.md`
3. `data-loading.md`
4. `server-functions.md`

**Adding auth:**
1. `authentication.md`
2. `middleware.md`
3. `server-functions.md`

**Deploying:**
1. `deployment.md`
2. `ssr-and-rendering.md` (if using prerendering/SPA mode)

## Core Rules

- `routeTree.gen.ts` is auto-generated — never edit manually.
- `__root.tsx` is mandatory and always rendered.
- Auth belongs in server functions, not only in `beforeLoad`.
- Never access `process.env` directly — always use `env.ts` (Zod-validated).
- `params`, `search`, and `hash` should be passed as structured options, not interpolated into `to` strings.
- Middleware context from clients must be shape-validated AND authorization-checked separately.