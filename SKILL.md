---
name: tanstack-start-routing
description: >
  TanStack Start routing patterns for React using TanStack Router file-based routing. Use when
  creating, refactoring, or reviewing routes, nested layouts, root documents, dynamic params,
  search params, route groups, navigation, route data loading, deferred data loading, external
  data loading, server functions, middleware, SSR, deployment,
  authentication, or environment variables in Start projects that use src/routes, src/router.tsx,
  and routeTree.gen.ts. Triggers on: add page, fix routing, createFileRoute, __root.tsx, index
  route, pathless layout, dynamic route, validateSearch, Link, useNavigate, createServerFn,
  loader, loaderDeps, staleTime, shouldReload, defer, Await, middleware, SSR, hydration, SPA
  mode, prerender, deploy, auth, environment variables.
argument-hint: 'Describe the routing change, server function, or TanStack Start feature to implement.'
license: MIT
compatibility: React projects using TanStack Start and TanStack Router file-based routing.
metadata:
  author: Medaillek
  abstract: >
    Comprehensive guidance for TanStack Start. Covers router setup, root documents, file naming,
    nested and pathless layouts, dynamic params, typed search params, type-safe navigation, route
    data loading and caching, deferred streaming patterns, external cache integration, execution
    model, environment variables, server functions, middleware, error boundaries, server routes,
    SSR, hydration, SPA mode, prerendering, ISR, entry points, CDN assets, deployment,
    authentication, and common integrations.
---

# TanStack Start — Full Reference

Guidance for implementing TanStack Start React applications end-to-end.
Covers routing, server functions, SSR, middleware, deployment, and more.

## When to Apply

Reference this skill when:

- Adding a new page under `src/routes`
- Refactoring URL structure or nesting
- Creating or fixing `__root.tsx`
- Building nested layouts, index routes, or pathless layouts
- Adding dynamic, wildcard, or optional path params
- Validating and reading search params with strong types
- Implementing navigation with `Link`, `Navigate`, or `useNavigate`
- Designing route-level data loading, caching, and preloading behavior
- Deferring slow route data while rendering critical data first
- Coordinating route loaders with an external cache (for example TanStack Query)
- Reviewing route naming, route grouping, or `routeTree.gen.ts` usage
- Writing server functions (`createServerFn`)
- Adding middleware or server routes
- Fixing hydration errors or configuring selective SSR
- Setting up SPA mode, static prerendering, or ISR
- Configuring custom entry points or CDN asset URLs
- Deploying to Cloudflare, Netlify, Railway, Node.js, Bun, or Vercel
- Adding authentication or protecting routes
- Setting up Tailwind, path aliases, SEO head tags, or observability

## Reference Files

Read the files that match the area you're working on. See `references/_sections.md` for the full index.

### Routing

| Reference                                | Focus                                                    |
| ---------------------------------------- | -------------------------------------------------------- |
| `references/router-and-root.md`          | `src/router.tsx`, `__root.tsx`, `HeadContent`, `Scripts` |
| `references/file-naming-and-layouts.md`  | File-based routes, pathless layouts, route groups        |
| `references/params-search-navigation.md` | Path params, `validateSearch`, `Link`, `useNavigate`     |

### Data Loading

| Reference                    | Focus                                                                   |
| ---------------------------- | ----------------------------------------------------------------------- |
| `references/data-loading.md` | Route loaders, loader cache controls, deferred loading, external caches |

### Server & Runtime

| Reference                             | Focus                                                                         |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| `references/execution-model.md`       | Code splitting, isomorphic code, `.server.ts`/`.client.ts`, `ClientOnly`      |
| `references/environment-variables.md` | `VITE_` prefix, Zod validation, module-scope safety                           |
| `references/server-functions.md`      | `createServerFn`, input validation, auth, cache control                       |
| `references/middleware.md`            | Request/function middleware, context passing, error boundaries, server routes |

### Rendering

| Reference                         | Focus                                                          |
| --------------------------------- | -------------------------------------------------------------- |
| `references/ssr-and-rendering.md` | Hydration errors, selective SSR, SPA mode, prerendering, ISR   |
| `references/entry-points.md`      | `src/server.ts`, `src/client.tsx`, Early Hints, CDN asset URLs |

### Deployment & Auth

| Reference                      | Focus                                                                  |
| ------------------------------ | ---------------------------------------------------------------------- |
| `references/deployment.md`     | Cloudflare, Netlify, Railway, Node.js, Bun, Vercel                     |
| `references/authentication.md` | Session cookies, route protection, server function guards, Better Auth |

### Integrations

| Reference                    | Focus                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------ |
| `references/integrations.md` | Path aliases, Tailwind v4, SEO/head, Markdown, observability, LLM optimization |

## Quick Decision Guide

**Adding a page?** → `file-naming-and-layouts.md` + `router-and-root.md`

**Adding route data/loading cache behavior?** → `data-loading.md`

**Adding server data APIs?** → `server-functions.md`

**Fixing hydration/SSR?** → `ssr-and-rendering.md`

**Adding auth?** → `authentication.md` + `middleware.md`

**Adding middleware or API routes?** → `middleware.md`

**Deploying?** → `deployment.md`

**SEO / head tags?** → `integrations.md`

## Core Rules

- `routeTree.gen.ts` is auto-generated — never edit manually.
- `__root.tsx` is mandatory and always rendered on every route.
- Auth belongs in server functions, not only in route `beforeLoad`.
- Never access `process.env` directly — always use `env.ts` (Zod-validated).
- Server functions use `{ method: 'GET' }` for reads, `{ method: 'POST' }` for mutations.
- Middleware context from clients must be shape-validated AND authorization-checked separately.

## References

- https://tanstack.com/start/latest/docs/framework/react/overview
- https://tanstack.com/router/latest/docs/routing/file-based-routing
- https://tanstack.com/router/latest/docs/routing/file-naming-conventions
- https://tanstack.com/router/latest/docs/guide/path-params
- https://tanstack.com/router/latest/docs/guide/search-params
- https://tanstack.com/router/latest/docs/guide/navigation
- https://tanstack.com/router/latest/docs/guide/data-loading
- https://tanstack.com/router/latest/docs/guide/deferred-data-loading
- https://tanstack.com/router/latest/docs/guide/external-data-loading
- https://tanstack.com/start/latest/docs/framework/react/guide/server-functions
- https://tanstack.com/start/latest/docs/framework/react/guide/middleware
- https://tanstack.com/start/latest/docs/framework/react/guide/hosting
