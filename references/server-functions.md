# Server Functions, Static Server Functions, Server Components & Environment Functions

> Covers: `server-functions`, `static-server-functions`, `server-components`, `environment-functions`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/server-functions

---

## Why It Matters

Server functions are the primary way to expose server-side logic as type-safe RPC endpoints. They handle input validation, errors, and request context — but they are **reachable by direct POST requests** regardless of which route renders them, so auth must live in the server function, not just the route.

---

## `createServerFn` — Full Pattern

```ts
// features/posts/server/actions.ts
import { createServerFn } from '@tanstack/react-start'
import { z } from 'zod'
import { db } from '../../db'
import { posts } from '../../db/schema'

// GET (read)
export const getPost = createServerFn({ method: 'GET' })
  .inputValidator((data: unknown) => z.object({ id: z.string() }).parse(data))
  .handler(async ({ data }) => {
    return db.select().from(posts).where(eq(posts.id, data.id)).get()
  })

// POST (mutation)
export const createPost = createServerFn({ method: 'POST' })
  .inputValidator((data: unknown) =>
    z.object({ title: z.string().min(1), body: z.string() }).parse(data),
  )
  .handler(async ({ data }) => {
    return db.insert(posts).values(data).returning().get()
  })
```

### Calling from a route loader

```ts
export const Route = createFileRoute('/posts/$postId')({
  loader: ({ params }) => getPost({ data: { id: params.postId } }),
})
```

### Calling from a component (mutation)

```ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { useServerFn } from '@tanstack/react-start'

function NewPost() {
  const qc = useQueryClient()
  const mut = useMutation({
    mutationFn: useServerFn(createPost),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['posts'] }),
  })
}
```

---

## Input Types

```ts
// Basic data input
.inputValidator((data: unknown) => MySchema.parse(data))

// FormData input
.handler(async ({ data }) => {
  // data is FormData — access via data.get('field')
})
```

---

## Errors & Redirects

```ts
.handler(async ({ data }) => {
  if (!user) throw new Error('Unauthorized')          // 500 error
  if (!item) throw notFound()                          // 404
  if (redirect) throw redirect({ to: '/login' })       // redirect
})
```

---

## Request Context Utilities

```ts
import {
  getRequest,
  getRequestHeader,
  setResponseHeaders,
  setResponseStatus,
  getCookie,
  setCookie,
} from '@tanstack/react-start/server'

.handler(async () => {
  const req = getRequest()
  const token = getRequestHeader('authorization')
  const userId = getCookie('session_id')

  setResponseHeaders(new Headers({ 'X-Custom': 'value' }))
  setResponseStatus(201)
})
```

---

## ⚠️ Security: Auth Belongs in the Server Function

```ts
// ❌ WRONG — route beforeLoad only protects the page, not the RPC
export const Route = createFileRoute('/admin')({
  beforeLoad: ({ context }) => {
    if (!context.user) throw redirect({ to: '/login' })
  },
})
export const deleteUser = createServerFn({ method: 'POST' })
  .handler(async ({ data }) => {
    // ← NO AUTH CHECK. Anyone can POST directly to this endpoint.
    return db.delete(users).where(eq(users.id, data.id))
  })

// ✅ CORRECT — auth check in the server function itself
export const deleteUser = createServerFn({ method: 'POST' })
  .middleware([authMiddleware])  // validates session server-side
  .handler(async ({ data, context }) => {
    if (context.session.role !== 'admin') throw new Error('Forbidden')
    return db.delete(users).where(eq(users.id, data.id))
  })
```

### Cache-Control Safety

```ts
// ✅ public — safe for non-personalized, non-authenticated responses only
setResponseHeaders(new Headers({ 'Cache-Control': 'public, max-age=300' }))

// ✅ private — for authenticated/personalized responses
setResponseHeaders(new Headers({ 'Cache-Control': 'private, max-age=60' }))
```

---

## Static Server Functions (Experimental)

Pre-executed at build time, result cached as static JSON, hydrated from HTML on first load.

```ts
import { createServerFn } from '@tanstack/react-start'
import { staticFunctionMiddleware } from '@tanstack/start-static-server-functions'

export const getStaticConfig = createServerFn({ method: 'GET' })
  .middleware([staticFunctionMiddleware])  // must be LAST middleware
  .handler(async () => {
    return { version: '1.0.0', features: ['a', 'b'] }
  })
```

- Result is computed at build time
- On first load: hydrated from HTML (no network call)
- On subsequent calls: fetches static JSON file
- Incompatible with dynamic data (user-specific, time-sensitive)

---

## Server Components (Experimental)

Requires: `@vitejs/plugin-rsc` + React 19+ + Vite 7+

```ts
// vite.config.ts
tanstackStart({ rsc: { enabled: true } })
```

```tsx
// Simple server component (no slots)
import { renderServerComponent } from '@tanstack/react-start/rsc'

const ServerCard = async ({ id }: { id: string }) => {
  const data = await db.getItem(id)
  return <div>{data.title}</div>
}

// In a route loader:
loader: ({ params }) => renderServerComponent(<ServerCard id={params.id} />)
```

```tsx
// Composite component (with slots/children)
import { createCompositeComponent } from '@tanstack/react-start/rsc'

const ServerList = createCompositeComponent(async ({ userId }) => {
  const items = await db.getItemsForUser(userId)
  return <CompositeComponent src={items} />
})
```

- TanStack Query: requires `structuralSharing: false`
- Refresh: `router.invalidate()` to trigger re-fetch

---

## Environment Functions

All are tree-shaken per environment:

```ts
import {
  createIsomorphicFn,
  createServerOnlyFn,
  createClientOnlyFn,
} from '@tanstack/react-start'

// Runs on both, different implementations
const getTheme = createIsomorphicFn()
  .server(() => 'light')    // no-op if omitted
  .client(() => window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light')

// Throws if called on client
const readFile = createServerOnlyFn().handler(async (path: string) => {
  return fs.readFile(path, 'utf8')
})

// Throws if called on server
const vibrate = createClientOnlyFn().handler(() => {
  navigator.vibrate(200)
})
```

---

## References

- [Server Functions](https://tanstack.com/start/latest/docs/framework/react/guide/server-functions)
- [Static Server Functions](https://tanstack.com/start/latest/docs/framework/react/guide/static-server-functions)
- [Server Components](https://tanstack.com/start/latest/docs/framework/react/guide/server-components)
- [Environment Functions](https://tanstack.com/start/latest/docs/framework/react/guide/environment-functions)
