# TanStack Start Routing

AI-agent-ready routing guidance for TanStack Start React applications that use
TanStack Router file-based routing.

This skill is designed to help agents create and refactor routes safely by keeping
the core routing workflow in `SKILL.md` and the implementation details in
`references/`.

## What's Inside

The skill is organized around the main routing decisions that come up in TanStack Start:

| Area | Reference | What's Covered |
|------|-----------|----------------|
| Router setup | `router-and-root.md` | `src/router.tsx`, `getRouter()`, `__root.tsx`, document shell, `HeadContent`, `Scripts`, `Outlet`, `routeTree.gen.ts` |
| Route structure | `file-naming-and-layouts.md` | file naming conventions, nested routes, index routes, pathless layouts, route groups, unnested routes, splats |
| Typed route state | `params-search-navigation.md` | path params, optional params, `validateSearch`, Zod v4 usage, `Link`, `useNavigate`, relative navigation |
| Data loading | `data-loading.md` | route loaders, loader cache controls, deferred loading, external caches (TanStack Query) |
| Execution model | `execution-model.md` | code splitting, isomorphic code, `.server.ts`/`.client.ts`, `ClientOnly` |
| Environment variables | `environment-variables.md` | `VITE_` prefix, Zod validation, module-scope safety |
| Server functions | `server-functions.md` | `createServerFn`, input validation, auth, cache control |
| Middleware | `middleware.md` | request/function middleware, context passing, error boundaries, server routes |
| SSR & rendering | `ssr-and-rendering.md` | hydration errors, selective SSR, SPA mode, prerendering, ISR |
| Entry points | `entry-points.md` | `src/server.ts`, `src/client.tsx`, Early Hints, CDN asset URLs |
| Deployment | `deployment.md` | Cloudflare, Netlify, Railway, Node.js, Bun, Vercel |
| Authentication | `authentication.md` | session cookies, route protection, server function guards, Better Auth |
| Integrations | `integrations.md` | path aliases, Tailwind v4, SEO/head, Markdown, observability |
| Index | `_sections.md` | summary of all references |

## How It Works

```text
tanstack-start-routing/
├── README.md
├── SKILL.md
├── AGENTS.md
├── CLAUDE.md
├── LICENSE
└── references/
    ├── _sections.md
    ├── router-and-root.md
    ├── file-naming-and-layouts.md
    ├── params-search-navigation.md
    ├── data-loading.md
    ├── execution-model.md
    ├── environment-variables.md
    ├── server-functions.md
    ├── middleware.md
    ├── ssr-and-rendering.md
    ├── entry-points.md
    ├── deployment.md
    ├── authentication.md
    └── integrations.md
```

## Source Material

The skill is based on the official TanStack Start and TanStack Router documentation:

- https://tanstack.com/start/latest/docs/framework/react/guide/routing
- https://tanstack.com/router/latest/docs/routing/file-based-routing
- https://tanstack.com/router/latest/docs/routing/file-naming-conventions
- https://tanstack.com/router/latest/docs/guide/path-params
- https://tanstack.com/router/latest/docs/guide/search-params
- https://tanstack.com/router/latest/docs/guide/navigation