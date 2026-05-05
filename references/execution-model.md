# Execution Model, Code Patterns & Import Protection

> Covers: `execution-model`, `code-execution-patterns`, `import-protection`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/execution-model

---

## Why It Matters

TanStack Start is **isomorphic by default**: route loaders run on both server and client. Understanding where code runs prevents security leaks (server secrets on the client), runtime errors (browser APIs on the server), and hydration mismatches.

---

## Core Primitives

### `createServerFn` — RPC server function

```ts
import { createServerFn } from '@tanstack/react-start'

export const getUser = createServerFn({ method: 'GET' })
  .inputValidator((data: unknown) => z.object({ id: z.string() }).parse(data))
  .handler(async ({ data }) => {
    // Only runs on the server. Access DB, env vars freely.
    return db.query.users.findFirst({ where: eq(users.id, data.id) })
  })
```

- Always executes on the **server**, regardless of where it's called.
- Callable from client components, route loaders, or other server functions.
- From loaders: `loader: () => getUser({ data: { id: params.id } })`
- From components: `useServerFn(getUser)` or direct call in an event handler.

### `createServerOnlyFn` — throws on client

```ts
import { createServerOnlyFn } from '@tanstack/react-start'

export const adminAction = createServerOnlyFn().handler(async () => {
  // Will throw if accidentally called from client bundle.
})
```

### `createClientOnlyFn` — throws on server

```ts
import { createClientOnlyFn } from '@tanstack/react-start'

export const openModal = createClientOnlyFn().handler(() => {
  document.getElementById('modal')?.showModal()
})
```

### `createIsomorphicFn` — per-environment implementation

```ts
import { createIsomorphicFn } from '@tanstack/react-start'

export const getEnvInfo = createIsomorphicFn()
  .server(() => ({ platform: 'node', env: process.env.NODE_ENV }))
  .client(() => ({ platform: 'browser', env: import.meta.env.MODE }))
```

- If only one side is implemented, the other is a no-op (returns `undefined`).
- Both `.server()` and `.client()` are tree-shaken from their respective bundles.

---

## Route Loaders Are Isomorphic

```ts
// routes/posts/$postId.tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => {
    // ⚠️ Runs on SERVER during initial SSR request.
    // ⚠️ Also runs on CLIENT during client-side navigation.
    // DO NOT read process.env here (edge runtime issue + client exposure).
    return getPost({ data: { id: params.postId } }) // use a createServerFn
  },
})
```

---

## Import Protection

Prevent wrong-environment imports at the module level.

### File-suffix convention

| Suffix | Behavior |
|--------|----------|
| `*.server.ts` | Mocked/errored when imported in client bundle |
| `*.client.ts` | Mocked/errored when imported in server bundle |

### Explicit marker imports

```ts
// At the top of a server-only module:
import '@tanstack/react-start/server-only'

// At the top of a client-only module:
import '@tanstack/react-start/client-only'
```

### Configuration in `vite.config.ts`

```ts
tanstackStart({
  importProtection: {
    client: {
      specifiers: ['my-server-lib'],   // block these imports on client
      files: ['src/server/**'],        // block files matching these patterns
    },
    server: {
      specifiers: ['my-browser-lib'],  // block these imports on server
    },
  },
})
```

- Default behavior: `behavior: 'mock'` (dev), `behavior: 'error'` (build).
- Type-only imports are always ignored (no runtime effect).

---

## `ClientOnly` Component & `useHydrated` Hook

```tsx
import { ClientOnly } from '@tanstack/react-router'

function MyPage() {
  return (
    <ClientOnly fallback={<div>Loading…</div>}>
      <BrowserOnlyWidget />
    </ClientOnly>
  )
}
```

Use `ClientOnly` to wrap components that use browser-only APIs (canvas, localStorage, etc.) to avoid hydration mismatches and server crashes.

---

## ❌ / ✅ Patterns

### Reading process.env at module scope

```ts
// ❌ WRONG — runs at module init on edge runtimes (before env is available)
//           also leaks to client bundle if in an isomorphic file
const API_KEY = process.env.API_KEY

// ✅ CORRECT — read inside handler, lazily
export const fetchData = createServerFn().handler(async () => {
  const apiKey = process.env.API_KEY  // safe: server fn, inside handler
  return callExternalApi(apiKey)
})
```

### Browser API in loader

```ts
// ❌ WRONG — loader runs on server too
export const Route = createFileRoute('/prefs')({
  loader: () => {
    return localStorage.getItem('theme')  // crashes on server
  },
})

// ✅ CORRECT — use a server fn or move to useEffect
export const Route = createFileRoute('/prefs')({
  ssr: false,  // or use selective SSR
  component: PrefsPage,
})
```

---

## References

- [Execution Model](https://tanstack.com/start/latest/docs/framework/react/guide/execution-model)
- [Code Execution Patterns](https://tanstack.com/start/latest/docs/framework/react/guide/code-execution-patterns)
- [Import Protection](https://tanstack.com/start/latest/docs/framework/react/guide/import-protection)
- [Environment Functions](https://tanstack.com/start/latest/docs/framework/react/guide/environment-functions)
