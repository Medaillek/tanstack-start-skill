# Authentication & Databases

> Covers: `authentication-overview`, `authentication`, `databases`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/authentication-overview

---

## Why It Matters

Authentication must live in server functions, not just route `beforeLoad`. Routes are client-side navigation guards that can be bypassed. Server functions are the trust boundary.

---

## Architecture

```
Browser (untrusted)
  └─ React Routes (client-side guards — UX only, NOT security)
       └─ Server Functions (trusted — auth + authz must happen here)
            └─ Database
```

### Session storage options

| Method | Security | Use case |
|--------|----------|---------|
| **HTTP-only cookies** | Best | Recommended. JS cannot read them. |
| **JWT in cookie** | Good | Stateless sessions. |
| **Server-side sessions + DB** | Best + revocable | When you need instant revocation. |
| localStorage / sessionStorage | ❌ | Never — XSS-accessible. |

---

## Route Protection (UX Layer)

Protect routes via layout route `beforeLoad`. This provides user experience (redirect to login), NOT security.

```ts
// routes/_authenticated.tsx  — pathless layout route
import { createFileRoute, redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async ({ context }) => {
    if (!context.session) {
      throw redirect({ to: '/login', search: { redirect: location.href } })
    }
  },
})

// routes/_authenticated/dashboard.tsx  — protected page
export const Route = createFileRoute('/_authenticated/dashboard')({
  component: DashboardPage,
})
```

---

## Server Function Auth (Security Layer)

```ts
// features/posts/server/actions.ts
import { createServerFn } from '@tanstack/react-start'
import { getRequest } from '@tanstack/react-start/server'
import { auth } from '~/lib/auth'

export const deletePost = createServerFn({ method: 'POST' })
  .inputValidator((data: unknown) => z.object({ postId: z.string() }).parse(data))
  .handler(async ({ data }) => {
    // Auth in the server function — this is the real security boundary
    const session = await auth.getSession({ headers: getRequest().headers })
    if (!session) throw new Error('Unauthorized')

    const post = await db.query.posts.findFirst({ where: eq(posts.id, data.postId) })
    if (post?.authorId !== session.userId) throw new Error('Forbidden')

    await db.delete(posts).where(eq(posts.id, data.postId))
  })
```

---

## HTTP-Only Session Cookie Pattern

```ts
// Secure cookie attributes
const cookieOptions = {
  httpOnly: true,        // JS cannot read
  secure: true,          // HTTPS only
  sameSite: 'lax' as const,  // CSRF protection
  path: '/',
  maxAge: 60 * 60 * 24 * 7,  // 1 week
  // Use __Host- prefix for strongest security:
  // __Host-session: requires Secure + no Domain + path=/
}

// Set session cookie in server function
setCookie('session', sessionToken, cookieOptions)

// Read in middleware
const sessionToken = getCookie('session')
```

---

## Auth Providers

### Partner (official integrations)

| Provider | Type | Notes |
|----------|------|-------|
| **WorkOS** | Enterprise | SSO, directory sync, magic links |
| **Clerk** | SaaS | Drop-in UI components, Next.js-style DX |

### Open Source

| Provider | Notes |
|----------|-------|
| **Better Auth** | TypeScript-first, Drizzle compatible, recommended for this project |
| **Auth.js** (next-auth) | Popular, adapters for all major DBs |
| **Lucia Auth** | Lightweight, minimal abstractions |

### External / Managed

| Provider | Notes |
|----------|-------|
| **Supabase Auth** | Pairs with Supabase Postgres |
| **Auth0** | Enterprise managed auth |
| **Firebase Auth** | Google ecosystem |

---

## Better Auth (Project Recommendation)

Compatible with Drizzle ORM + SQLite.

```sh
pnpm add better-auth
```

```ts
// src/lib/auth.ts
import { betterAuth } from 'better-auth'
import { drizzleAdapter } from 'better-auth/adapters/drizzle'
import { db } from '~/db'

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: 'sqlite',
  }),
  emailAndPassword: { enabled: true },
  session: {
    cookieCache: { enabled: true, maxAge: 5 * 60 }, // 5-min cache
  },
})
```

```ts
// Middleware: load session for all requests
const authMiddleware = createMiddleware().server(async ({ next, request }) => {
  const session = await auth.api.getSession({ headers: request.headers })
  return next({ context: { session } })
})
```

---

## Databases

Any database works — call from server functions or server routes.

### Drizzle + SQLite (project default)

```ts
// app/src/db/index.ts — already in this project
import { createDb } from '@leboncoin/database'
export const db = createDb()
```

### Drizzle + Neon (serverless Postgres)

```sh
pnpm add @neondatabase/serverless drizzle-orm
```

```ts
import { neon } from '@neondatabase/serverless'
import { drizzle } from 'drizzle-orm/neon-http'

const sql = neon(process.env.DATABASE_URL!)
export const db = drizzle(sql, { schema })
```

### Prisma

```ts
import { PrismaClient } from '@prisma/client'
export const db = new PrismaClient()
```

Call `db` only in server functions or server routes — never in component code.

### Database connections in serverless

```ts
// Singleton pattern for warm Lambda/Workers execution:
let db: ReturnType<typeof createDb>

export function getDb() {
  if (!db) db = createDb()
  return db
}
```

---

## Security Checklist

- [ ] Sessions use HTTP-only, Secure, SameSite=Lax cookies
- [ ] CSRF protection on state-changing endpoints
- [ ] OAuth: validate state parameter, use PKCE for public clients
- [ ] Rate limiting on login, registration, and password reset
- [ ] Session rotation on privilege escalation
- [ ] Auth check in every server function that accesses sensitive data
- [ ] Route `beforeLoad` is UX-only; never rely on it alone for security

---

## References

- [Authentication Overview](https://tanstack.com/start/latest/docs/framework/react/guide/authentication-overview)
- [Databases](https://tanstack.com/start/latest/docs/framework/react/guide/databases)
- [Better Auth](https://www.better-auth.com/)
