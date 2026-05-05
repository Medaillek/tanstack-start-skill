# SSR & Rendering: Hydration Errors, Selective SSR, SPA Mode, Prerendering & ISR

> Covers: `hydration-errors`, `selective-ssr`, `spa-mode`, `static-prerendering`, `isr`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/hydration-errors

---

## Why It Matters

SSR mismatches cause React hydration errors and flashes of incorrect content. TanStack Start provides multiple strategies to fix them, and multiple rendering modes to match deployment requirements.

---

## Hydration Errors

### Common Causes

- `Intl` locale/timezone differences between server and client
- `Date.now()` or `Math.random()` calls during render
- Browser-only APIs (localStorage, window, navigator) used during SSR
- Random IDs (crypto.randomUUID(), nanoid())

### Strategy 1 — Match server and client (recommended)

Use a cookie to synchronize timezone/locale:

```ts
// src/start.ts
const localeTzMiddleware = createMiddleware().server(async ({ next }) => {
  const header = getRequestHeader('accept-language')
  const headerLocale = header?.split(',')[0] || 'en-US'
  const cookieLocale = getCookie('locale') || headerLocale
  const cookieTz = getCookie('tz') || 'UTC'

  setCookie('locale', cookieLocale, { path: '/', maxAge: 60 * 60 * 24 * 365 })
  return next({ context: { locale: cookieLocale, timeZone: cookieTz } })
})
```

### Strategy 2 — Let client set its timezone cookie

```tsx
import { ClientOnly } from '@tanstack/react-router'

function SetTimeZoneCookie() {
  React.useEffect(() => {
    const tz = Intl.DateTimeFormat().resolvedOptions().timeZone
    document.cookie = `tz=${tz}; path=/; max-age=31536000`
  }, [])
  return null
}

export function AppBoot() {
  return (
    <ClientOnly fallback={null}>
      <SetTimeZoneCookie />
    </ClientOnly>
  )
}
```

### Strategy 3 — Wrap in `<ClientOnly>`

```tsx
import { ClientOnly } from '@tanstack/react-router'

;<ClientOnly fallback={<span>—</span>}>
  <RelativeTime ts={someTs} />
</ClientOnly>
```

### Strategy 4 — Disable SSR for the route

```ts
export const Route = createFileRoute('/unstable')({
  ssr: 'data-only',  // or false
  component: () => <VisuallyUnstableComponent />,
})
```

### Strategy 5 — Last resort: suppress

```tsx
<time suppressHydrationWarning>{new Date().toLocaleString()}</time>
```

Use sparingly. Suppresses the warning but does not fix the underlying problem.

---

## Selective SSR

### The `ssr` property

| Value | `beforeLoad`/`loader` | Component render |
|-------|-----------------------|-----------------|
| `true` (default) | Server + Client | Server + Client |
| `'data-only'` | Server + Client | Client only |
| `false` | Client only | Client only |

```ts
export const Route = createFileRoute('/canvas-editor')({
  ssr: false,
  component: () => <CanvasEditor />,
})
```

### Functional form (runtime decision)

```ts
export const Route = createFileRoute('/docs/$docType/$docId')({
  validateSearch: z.object({ details: z.boolean().optional() }),
  ssr: ({ params, search }) => {
    // params and search are discriminated unions: { status: 'success', value } | { status: 'error', error }
    if (params.status === 'success' && params.value.docType === 'sheet') {
      return false
    }
    if (search.status === 'success' && search.value.details) {
      return 'data-only'
    }
    // returning undefined means use default (true)
  },
})
```

### Inheritance: can only get MORE restrictive

```
root (ssr: true, default)
  posts (ssr: false)          ← all children inherit false
    $postId (ssr: true)       ← stays false (can't become less restrictive)
```

### Global default

```ts
// src/start.ts
export const startInstance = createStart(() => ({
  defaultSsr: false,  // disable SSR for all routes by default
}))
```

### Root route with SSR disabled

```tsx
export const Route = createRootRoute({
  shellComponent: RootShell,  // required when ssr: false on root
  ssr: false,
  component: RootComponent,
})

function RootShell({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <head><HeadContent /></head>
      <body>{children}<Scripts /></body>
    </html>
  )
}
```

---

## SPA Mode

No SSR, served as static HTML shell from CDN. Server functions still work.

```ts
// vite.config.ts
tanstackStart({
  spa: {
    enabled: true,
    maskPath: '/',           // default
    prerender: {
      outputPath: '/_shell.html',  // default
      crawlLinks: false,
      retryCount: 0,
    },
  },
})
```

### CDN redirect rule (Netlify example)

```
# public/_redirects
/_serverFn/* /_serverFn/:splat 200
/api/* /api/:splat 200
/* /_shell.html 200
```

### Detect shell rendering

```tsx
const isShell = useRouter().isShell()
if (isShell) {
  // Rendering the pre-generated shell, not a real route
}
```

---

## Static Prerendering

Generate static HTML files at build time.

```ts
// vite.config.ts
tanstackStart({
  prerender: {
    enabled: true,
    autoStaticPathsDiscovery: true,  // auto-discover static routes
    crawlLinks: true,                // follow links to discover more pages
    concurrency: 14,
    filter: ({ path }) => !path.startsWith('/admin'),
    retryCount: 2,
    failOnError: true,
  },
  pages: [
    { path: '/sitemap.xml', prerender: { enabled: true } },
  ],
})
```

**Auto-discovery exclusions:**
- Routes with path parameters (`/users/$id`)
- Layout routes (prefixed with `_`)
- Routes without components (API routes)

---

## Incremental Static Regeneration (ISR)

CDN caching via `Cache-Control` headers — works with any CDN.

```ts
// Route with cache headers (CDN caching)
export const Route = createFileRoute('/blog/$slug')({
  loader: async ({ params }) => fetchPost(params.slug),
  headers: () => ({
    'Cache-Control': 'public, max-age=3600, stale-while-revalidate=86400',
  }),
  staleTime: 5 * 60_000,   // client-side: 5 min fresh
  gcTime: 30 * 60_000,     // client-side: 30 min in memory
})
```

### Cache-Control directives

| Directive | Meaning |
|-----------|---------|
| `public` | CDN can cache (never for authenticated data) |
| `private` | Browser only, no CDN |
| `max-age=3600` | Fresh for 1 hour (browser) |
| `s-maxage=3600` | Fresh for 1 hour (CDN only) |
| `stale-while-revalidate=86400` | Serve stale while regenerating (up to 24h) |

### CDN-specific headers

```ts
// Cloudflare
headers: () => ({
  'Cache-Control': 'public, max-age=3600',
  'CDN-Cache-Control': 'max-age=7200',  // overrides for Cloudflare
})

// Vercel
headers: () => ({
  'Cache-Control': 'public, s-maxage=3600, stale-while-revalidate=86400',
})
```

### On-demand revalidation (CDN purge)

```ts
// routes/api/revalidate.ts
export const Route = createFileRoute('/api/revalidate')({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const { path, secret } = await request.json()
        if (secret !== process.env.REVALIDATE_SECRET) {
          return Response.json({ error: 'Invalid token' }, { status: 401 })
        }
        await purgeCdnCache(path)  // CDN provider API call
        return Response.json({ revalidated: true })
      },
    },
  },
})
```

### User-specific pages (never cache publicly)

```ts
export const Route = createFileRoute('/dashboard')({
  headers: () => ({ 'Cache-Control': 'private, max-age=60' }),
})
```

---

## References

- [Hydration Errors](https://tanstack.com/start/latest/docs/framework/react/guide/hydration-errors)
- [Selective SSR](https://tanstack.com/start/latest/docs/framework/react/guide/selective-ssr)
- [SPA Mode](https://tanstack.com/start/latest/docs/framework/react/guide/spa-mode)
- [Static Prerendering](https://tanstack.com/start/latest/docs/framework/react/guide/static-prerendering)
- [ISR](https://tanstack.com/start/latest/docs/framework/react/guide/isr)
