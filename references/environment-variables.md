# Environment Variables

> Covers: `environment-variables`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/environment-variables

---

## Why It Matters

Leaking server-only secrets to the client bundle is a critical security issue. TanStack Start uses Vite's env variable conventions to control client/server boundaries, and has a `staticNodeEnv` optimization that tree-shakes dead branches in the server bundle.

---

## The Rules

| Variable | Access | Notes |
|----------|--------|-------|
| `VITE_MY_VAR` | Client + Server | Exposed in client bundle. **Never put secrets here.** |
| `MY_VAR` (no prefix) | Server only | Not included in client bundle. |

---

## File Priority (highest → lowest)

```
.env.local               ← always gitignored, dev overrides
.env.production          ← loaded when NODE_ENV=production
.env.development         ← loaded when NODE_ENV=development
.env                     ← base defaults
```

---

## Reading Environment Variables

```ts
// ✅ CORRECT — read INSIDE a server function handler
export const getConfig = createServerFn().handler(async () => {
  return { apiUrl: process.env.EXTERNAL_API_URL }
})

// ✅ CORRECT — client-safe vars with VITE_ prefix
const wsUrl = import.meta.env.VITE_WEBSOCKET_URL
```

```ts
// ❌ WRONG — module-level read (edge runtime: env may not exist yet)
const SECRET = process.env.MY_SECRET  // causes startup errors on edge runtimes

// ❌ WRONG — VITE_ prefix exposes to client
VITE_DB_PASSWORD=secret123  // visible in client bundle!
```

---

## TypeScript: `env.d.ts`

```ts
// src/env.d.ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_URL: string
  readonly VITE_PUBLIC_KEY: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

---

## Zod Validation Pattern (project convention)

```ts
// src/env.ts  (or scraper/src/env.ts)
import { z } from 'zod'
import * as dotenv from 'dotenv'
import path from 'path'

dotenv.config({ path: path.resolve(__dirname, '../../.env') })

const envSchema = z.object({
  DATABASE_URL: z.string().default('./data/db.sqlite'),
  GEMINI_API_KEY: z.string().min(1, 'GEMINI_API_KEY is required'),
  TELEGRAM_BOT_TOKEN: z.string().optional(),
})

const _env = envSchema.safeParse(process.env)

if (!_env.success) {
  console.error('❌ Invalid environment variables:', _env.error.format())
  process.exit(1)
}

export const env = _env.data
```

Never access `process.env` directly — always import from `env.ts`.

---

## `staticNodeEnv` (build optimization)

Enabled by default in TanStack Start. At build time, the server bundle tree-shakes code behind `if (process.env.NODE_ENV === 'development')` checks. Disable only if you need dynamic NODE_ENV at runtime:

```ts
// vite.config.ts
tanstackStart({ staticNodeEnv: false })
```

---

## References

- [Environment Variables](https://tanstack.com/start/latest/docs/framework/react/guide/environment-variables)
