# Entry Points: Server, Client, Early Hints & CDN Assets

> Covers: `server-entry-point`, `client-entry-point`, `early-hints`, `cdn-asset-urls`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/server-entry-point

---

## Why It Matters

Entry points are optional by default — TanStack Start auto-generates them. Customize them when you need per-request context, CDN asset rewrites, HTTP 103 Early Hints, custom error handling, or Cloudflare Workers integration.

---

## Server Entry Point (`src/server.ts`)

### Minimal (auto-generated equivalent)

```ts
// src/server.ts
import handler, { createServerEntry } from '@tanstack/react-start/server-entry'

export default createServerEntry({
  fetch(request) {
    return handler.fetch(request)
  },
})
```

### Custom handler

```ts
import {
  createStartHandler,
  defaultStreamHandler,
  defineHandlerCallback,
} from '@tanstack/react-start/server'
import { createServerEntry } from '@tanstack/react-start/server-entry'

const customHandler = defineHandlerCallback((ctx) => {
  // Custom logic before/after SSR
  return defaultStreamHandler(ctx)
})

export default createServerEntry({
  fetch: createStartHandler(customHandler),
})
```

### Typed request context

```ts
type MyRequestContext = { tenantId: string; requestId: string }

declare module '@tanstack/react-start' {
  interface Register {
    server: { requestContext: MyRequestContext }
  }
}

export default createServerEntry({
  async fetch(request) {
    const tenantId = request.headers.get('x-tenant-id') ?? 'default'
    return handler.fetch(request, {
      context: { tenantId, requestId: crypto.randomUUID() },
    })
  },
})
```

Context is available in all middleware, server functions, and server routes as `context.tenantId`, `context.requestId`.

---

## Client Entry Point (`src/client.tsx`)

### Minimal (auto-generated equivalent)

```tsx
// src/client.tsx
import { StartClient } from '@tanstack/react-start/client'
import { StrictMode } from 'react'
import { hydrateRoot } from 'react-dom/client'

hydrateRoot(
  document,
  <StrictMode>
    <StartClient />
  </StrictMode>,
)
```

### With error boundary

```tsx
import { StartClient } from '@tanstack/react-start/client'
import { hydrateRoot } from 'react-dom/client'
import { ErrorBoundary } from './components/ErrorBoundary'

hydrateRoot(
  document,
  <StrictMode>
    <ErrorBoundary>
      <StartClient />
    </ErrorBoundary>
  </StrictMode>,
)
```

---

## Early Hints (Experimental)

HTTP 103 responses let browsers preload assets before the final HTML is ready. Start collects route assets and calls your handler — you write the 103 response using your runtime's API.

### Two phases

| Phase | Timing | Content |
|-------|--------|---------|
| `static` | After route match, before `beforeLoad` | JS/CSS manifest assets for matched routes |
| `dynamic` | After `router.load()`, unless redirected | Route `head().links` entries |

### Basic setup

```ts
// src/server.ts
import handler, { createServerEntry } from '@tanstack/react-start/server-entry'

export default createServerEntry({
  fetch(request) {
    return handler.fetch(request, {
      onEarlyHints: ({ phase, links }) => {
        if (phase !== 'static' || !links.length) return
        // `links` is an array of HTTP Link header values
        // Send them as a 103 response using your runtime's API
      },
    })
  },
})
```

### srvx / Nitro on Node (send after dynamic phase for redirect-safe hints)

```ts
import handler from '@tanstack/react-start/server-entry'
import type { ServerRequest } from 'srvx'

export default {
  fetch(request: Request) {
    const serverRequest = request as ServerRequest
    return handler.fetch(request, {
      onEarlyHints: ({ phase, allLinks }) => {
        if (phase !== 'dynamic') return  // wait for both static + dynamic
        const res = serverRequest.runtime?.node?.res
        if (res?.writeEarlyHints && allLinks.length) {
          res.writeEarlyHints({ link: allLinks })
        }
      },
    })
  },
}
```

### Response Link header (CDN fallback)

```ts
handler.fetch(request, {
  responseLinkHeader: {
    filter: ({ phase }) => phase === 'static',  // only cache-safe links
  },
})
```

**⚠️ Security**: Only add public, cache-stable links to the response Link header. Avoid links that are user-specific, signed, expiring, or derived from cookies/A-B tests — a shared cache may replay them for other users.

---

## CDN Asset URLs (Experimental)

Rewrite JS/CSS asset URLs at runtime (e.g. prepend a CDN origin known only at deploy time).

### Simple prefix

```ts
const handler = createStartHandler({
  handler: defaultStreamHandler,
  transformAssets: process.env.CDN_ORIGIN || '',
})
```

### With `crossOrigin`

```ts
transformAssets: {
  prefix: process.env.CDN_ORIGIN || '',
  crossOrigin: 'anonymous',
}
```

### Per-request (geo-routing)

```ts
import { getRequest } from '@tanstack/react-start/server'

transformAssets: {
  cache: false,  // run on every request
  transform: ({ kind, url }) => {
    const region = getRequest().headers.get('x-region') || 'us'
    const base = region === 'eu' ? 'https://cdn-eu.example.com' : 'https://cdn.example.com'
    return { href: `${base}${url}`, crossOrigin: kind === 'modulepreload' ? 'anonymous' : undefined }
  },
}
```

### What `transformAssets` covers

| Asset type | `kind` value | Tag |
|-----------|-------------|-----|
| JS preload | `modulepreload` | `<link rel="modulepreload">` |
| CSS | `stylesheet` | `<link rel="stylesheet">` |
| Client entry | `clientEntry` | `<script>` |

**What it does NOT cover**: assets imported directly in components (`import logo from './logo.svg'`). For those, use Vite's `experimental.renderBuiltUrl`.

### Fix client-side navigation to also use CDN

```ts
// vite.config.ts
export default defineConfig({
  base: '',  // generates relative import() paths in client bundle
  // ...
})
```

With `base: ''`, lazy-loaded route chunks during client-side navigation resolve relative to the CDN origin (since the entry module was loaded from CDN).

---

## References

- [Server Entry Point](https://tanstack.com/start/latest/docs/framework/react/guide/server-entry-point)
- [Client Entry Point](https://tanstack.com/start/latest/docs/framework/react/guide/client-entry-point)
- [Early Hints](https://tanstack.com/start/latest/docs/framework/react/guide/early-hints)
- [CDN Asset URLs](https://tanstack.com/start/latest/docs/framework/react/guide/cdn-asset-urls)
