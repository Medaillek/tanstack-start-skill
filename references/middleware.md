# Middleware, Error Boundaries & Server Routes

> Covers: `middleware`, `error-boundaries`, `server-routes`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/middleware

---

## Why It Matters

Middleware is the right place for cross-cutting concerns (auth, logging, CSRF). Understanding the two middleware types, context passing, and execution order prevents silent security holes and hard-to-debug behavior.

---

## Middleware Types

| Type | `createMiddleware()` | `createMiddleware({ type: 'function' })` |
|------|---------------------|------------------------------------------|
| Scope | All server requests (SSR, routes, fns) | Server functions only |
| Methods | `.server()` | `.client()`, `.server()` |
| Input validation | No | Yes — `.inputValidator()` |
| Client-side logic | No | Yes |

**Request middleware cannot depend on server function middleware. Server function middleware can depend on both.**

---

## Request Middleware

```ts
import { createMiddleware } from '@tanstack/react-start'

const loggingMiddleware = createMiddleware().server(
  async ({ next, context, request }) => {
    console.log('[req]', request.method, request.url)
    const result = await next()  // must call next() to progress chain
    return result
  },
)
```

---

## Server Function Middleware

```ts
import { createMiddleware } from '@tanstack/react-start'
import { z } from 'zod'

const workspaceMiddleware = createMiddleware({ type: 'function' })
  .inputValidator((data: unknown) =>
    z.object({ workspaceId: z.string().uuid() }).parse(data),
  )
  .client(async ({ next, context }) => {
    // Runs on the client before/after the RPC call
    const result = await next()
    return result
  })
  .server(async ({ next, data, context }) => {
    // Runs on the server
    return next({ context: { workspaceId: data.workspaceId } })
  })
```

---

## Context Passing

### Server → next middleware (same side)

```ts
.server(async ({ next }) => {
  const session = await auth.getSession()
  return next({ context: { session } })  // merged into context for downstream
})
```

### Client → Server (`sendContext`)

```ts
.client(async ({ next, context }) => {
  return next({
    sendContext: { workspaceId: context.workspaceId },  // serialized + sent
  })
})
.server(async ({ next, context }) => {
  // context.workspaceId is available here
  return next()
})
```

### Server → Client (`sendContext` in server)

```ts
.server(async ({ next }) => {
  return next({ sendContext: { timeFromServer: new Date() } })
})
.client(async ({ next }) => {
  const result = await next()
  console.log(result.context.timeFromServer)  // received from server
  return result
})
```

---

## ⚠️ Security: Client-Sent Context

```ts
// ❌ Shape validation is NOT authorization
.server(async ({ next, context }) => {
  const workspaceId = z.string().uuid().parse(context.workspaceId)  // validates shape
  // But a logged-in user can still send any UUID they want!
  return next({ context: { workspaceId } })
})

// ✅ Validate shape AND verify access
.middleware([authMiddleware])  // loads session from DB (server-trusted source)
.server(async ({ next, context }) => {
  const workspaceId = z.string().uuid().parse(context.workspaceId)
  const member = await db.memberships.find({
    userId: context.session.userId,  // from authMiddleware — trusted
    workspaceId,
  })
  if (!member) throw new Error('Not a member of this workspace')
  return next({ context: { workspaceId } })
})
```

**Rule**: Always derive the session from a server-trusted source (cookie + DB lookup in `authMiddleware`), never from `sendContext`. Anything the client sends, the client can lie about.

---

## Global Middleware (`src/start.ts`)

```ts
// src/start.ts
import { createStart, createMiddleware } from '@tanstack/react-start'

const logMiddleware = createMiddleware().server(async ({ next, request }) => {
  console.log('[global]', request.url)
  return next()
})

const authMiddleware = createMiddleware({ type: 'function' }).server(
  async ({ next, request }) => {
    const session = await auth.getSession({ headers: request.headers })
    if (!session) throw new Error('Unauthorized')
    return next({ context: { session } })
  },
)

export const startInstance = createStart(() => ({
  requestMiddleware: [logMiddleware],
  functionMiddleware: [authMiddleware],  // applies to ALL server functions
}))
```

---

## Middleware Execution Order

Global first, then dependency-first:

```
globalMiddleware1 → globalMiddleware2 → a → b → c → d → serverFn
```

Where `d` depends on `[b, c]`, `b` depends on `[a]`.

---

## Middleware Factory (Authorization Pattern)

```ts
// middleware.ts
export const authMiddleware = createMiddleware().server(
  async ({ next, request }) => {
    const session = await auth.getSession({ headers: request.headers })
    if (!session) throw new Error('Unauthorized')
    return next({ context: { session } })
  },
)

type Permissions = Record<string, string[]>

export function authorizationMiddleware(permissions: Permissions) {
  return createMiddleware({ type: 'function' })
    .middleware([authMiddleware])
    .server(async ({ next, context }) => {
      const granted = await auth.hasPermission(context.session, permissions)
      if (!granted) throw new Error('Forbidden')
      return next()
    })
}

// Usage:
export const deletePost = createServerFn({ method: 'POST' })
  .middleware([authorizationMiddleware({ post: ['delete'] })])
  .handler(async ({ data }) => { /* ... */ })
```

---

## Custom Fetch (Advanced)

```ts
// Via middleware:
const retryMiddleware = createMiddleware({ type: 'function' }).client(
  async ({ next }) => {
    const customFetch: CustomFetch = async (url, init) => {
      // Add retry logic, telemetry, etc.
      return fetch(url, init)
    }
    return next({ fetch: customFetch })
  },
)
```

**Fetch precedence (highest → lowest):** call site → later middleware → earlier middleware → `createStart` global → default `fetch`.

---

## Error Boundaries

```ts
// src/router.tsx — default for all routes
export function getRouter() {
  return createRouter({
    routeTree,
    defaultErrorComponent: ({ error, reset }) => (
      <div>
        <p>{error.message}</p>
        <button onClick={reset}>Retry</button>
      </div>
    ),
  })
}
```

```ts
// Per-route override
import type { ErrorComponentProps } from '@tanstack/react-router'

function PostError({ error, reset }: ErrorComponentProps) {
  return <div>Post not found: {error.message} <button onClick={reset}>Retry</button></div>
}

export const Route = createFileRoute('/posts/$postId')({
  component: PostComponent,
  errorComponent: PostError,
})
```

- `reset()` re-renders the route after fixing state.
- Errors thrown in `beforeLoad`/`loader` are caught by the boundary.

---

## Server Routes

```ts
// routes/api/users/$id.ts
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/api/users/$id')({
  server: {
    middleware: [authMiddleware],           // applies to all handlers
    handlers: {
      GET: async ({ params }) => {
        const user = await db.getUser(params.id)
        if (!user) return new Response('Not found', { status: 404 })
        return Response.json(user)
      },
      DELETE: async ({ params, context }) => {
        await db.deleteUser(params.id)
        return new Response(null, { status: 204 })
      },
    },
  },
})
```

### Handler with per-method middleware

```ts
server: {
  handlers: ({ createHandlers }) =>
    createHandlers({
      GET: async ({ request }) => Response.json({ ok: true }),
      POST: {
        middleware: [validationMiddleware],  // only for POST
        handler: async ({ request }) => {
          const body = await request.json()
          return Response.json(body)
        },
      },
    }),
}
```

### Handler context

Each handler receives `{ request, params, context }`:

- `request` — Web API `Request` object
- `params` — path params (e.g. `{ id: '123' }` for `/users/$id`)
- `context` — middleware context

### Wildcard routes

```ts
// routes/files/$.ts  →  /files/*
export const Route = createFileRoute('/files/$')({
  server: {
    handlers: {
      GET: async ({ params }) => {
        const { _splat } = params  // contains the wildcard portion
        return new Response(`File: ${_splat}`)
      },
    },
  },
})
```

### Same file: app + server route

```ts
// routes/posts.tsx — has both a React component AND a server route
export const Route = createFileRoute('/posts')({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const body = await request.json()
        const post = await createPost(body)
        return Response.json(post, { status: 201 })
      },
    },
  },
  component: PostsPage,
})
```

---

## References

- [Middleware](https://tanstack.com/start/latest/docs/framework/react/guide/middleware)
- [Error Boundaries](https://tanstack.com/start/latest/docs/framework/react/guide/error-boundaries)
- [Server Routes](https://tanstack.com/start/latest/docs/framework/react/guide/server-routes)
