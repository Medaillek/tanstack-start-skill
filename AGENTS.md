# TanStack Start Routing

## Structure

```text
tanstack-start-routing/
  SKILL.md                              # Main skill file - read this first
  AGENTS.md                             # This navigation guide
  CLAUDE.md                             # Alias to AGENTS.md
  references/
    _sections.md                        # Full reference index
    router-and-root.md                  # Router setup, getRouter, root document shell
    file-naming-and-layouts.md          # File naming tokens, nested routes, layouts
    params-search-navigation.md         # Params, search validation, Link, useNavigate
    data-loading.md                     # Route loaders, cache controls, deferred loading, external caches
    execution-model.md                  # Code splitting, isomorphic code, .server.ts/.client.ts, ClientOnly
    environment-variables.md            # VITE_ prefix, Zod validation, module-scope safety
    server-functions.md                 # createServerFn, input validation, auth, cache control
    middleware.md                       # Request/function middleware, context passing, server routes
    ssr-and-rendering.md                # Hydration errors, selective SSR, SPA mode, prerendering, ISR
    entry-points.md                     # src/server.ts, src/client.tsx, Early Hints, CDN asset URLs
    deployment.md                       # Cloudflare, Netlify, Railway, Node.js, Bun, Vercel
    authentication.md                   # Session cookies, route protection, server function guards
    integrations.md                     # Path aliases, Tailwind v4, SEO/head, Markdown, observability
```

## Usage

1. Read `SKILL.md` for the main routing workflow and quick decision guide.
2. Read the matching file(s) in `references/` for the area you are working on.
3. Keep `routeTree.gen.ts` generated and do not edit it manually.

## When to Apply

Use this skill when working on:

- `src/router.tsx` or `src/routes/__root.tsx`
- Any route file in `src/routes/`
- Typed path params or search params
- Navigation with `Link`, `Navigate`, or `useNavigate`
- Route data loading, caching, deferred data, or external cache integration
- Server functions (`createServerFn`)
- Middleware or server routes
- Hydration errors, SSR, SPA mode, prerendering, or ISR
- Custom entry points or CDN asset URLs
- Deployment to Cloudflare, Netlify, Railway, Node.js, Bun, or Vercel
- Authentication and route protection
- Environment variables, path aliases, Tailwind, SEO head tags, or observability

## References

```text
references/_sections.md
references/router-and-root.md
references/file-naming-and-layouts.md
references/params-search-navigation.md
references/data-loading.md
references/execution-model.md
references/environment-variables.md
references/server-functions.md
references/middleware.md
references/ssr-and-rendering.md
references/entry-points.md
references/deployment.md
references/authentication.md
references/integrations.md
```