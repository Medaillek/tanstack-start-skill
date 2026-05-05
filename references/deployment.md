# Deployment & Hosting

> Covers: `hosting`
> Source: https://tanstack.com/start/latest/docs/framework/react/guide/hosting

---

## Why It Matters

TanStack Start is built on Vite + Nitro, which supports multiple deployment targets. Choosing the right provider and configuration affects performance, cost, and operational complexity.

---

## Recommended Providers

| Provider | Type | Notes |
|----------|------|-------|
| **Cloudflare Workers** | Edge | Official partner. Best for global edge performance. |
| **Netlify** | Serverless | Official partner. Zero-config plugin. |
| **Railway** | Container/Node | Official partner. Zero-config, GitHub integration. |
| **Vercel** | Serverless | Use Nitro. `s-maxage` headers recommended. |
| **Node.js / Docker** | Long-running | `node .output/server/index.mjs` |
| **Bun** | Long-running | React 19+ required. Custom server.ts available. |
| **Appwrite Sites** | Serverless | Connect GitHub repo, select TanStack Start. |

---

## Default Build & Start

```json
// package.json scripts
{
  "build": "vite build",
  "start": "node .output/server/index.mjs"
}
```

---

## Cloudflare Workers

```sh
pnpm add -D @cloudflare/vite-plugin wrangler
```

```ts
// vite.config.ts
import { cloudflare } from '@cloudflare/vite-plugin'

export default defineConfig({
  plugins: [
    cloudflare({ viteEnvironment: { name: 'ssr' } }),
    tanstackStart(),
    viteReact(),
  ],
})
```

```json
// wrangler.jsonc
{
  "name": "my-app",
  "compatibility_date": "2025-09-02",
  "compatibility_flags": ["nodejs_compat"],
  "main": "@tanstack/react-start/server-entry"
}
```

```sh
npx wrangler login
pnpm run deploy
```

---

## Netlify

```sh
pnpm add -D @netlify/vite-plugin-tanstack-start
```

```ts
// vite.config.ts
import netlify from '@netlify/vite-plugin-tanstack-start'

export default defineConfig({
  plugins: [tanstackStart(), netlify(), viteReact()],
})
```

```sh
npx netlify deploy
```

Manual config (`netlify.toml`):
```toml
[build]
  command = "vite build"
  publish = "dist/client"
[dev]
  command = "vite dev"
  port = 3000
```

---

## Railway

1. Push code to GitHub
2. Connect repo at [railway.com](https://railway.com)
3. Railway auto-detects build settings and deploys

No configuration needed. Provides built-in databases, preview environments, HTTPS.

---

## Nitro (generic)

```sh
npm install nitro
```

```ts
// vite.config.ts
import { nitro } from 'nitro/vite'

export default defineConfig({
  plugins: [tanstackStart(), nitro(), viteReact()],
})
```

Nitro supports: Vercel, AWS Lambda, Azure, Deno, Bun, Node, and more. See [nitro.build/deploy](https://nitro.build/deploy).

### Bun-specific preset

```ts
nitro({ preset: 'bun' })
```

⚠️ Bun deployment requires React 19+.

---

## Node.js Performance Tip (FastResponse)

Replace the global `Response` with srvx's optimized `FastResponse` for ~5% throughput improvement on Node.js:

```ts
// src/server.ts
import { FastResponse } from 'srvx'
globalThis.Response = FastResponse
```

---

## Environment Variables at Deploy Time

Never commit secrets. Use your hosting provider's environment variable configuration:

- Cloudflare: `wrangler secret put MY_SECRET` or dashboard
- Netlify: Dashboard → Site settings → Environment variables
- Railway: Service settings → Variables
- Docker: `--env-file .env` or Kubernetes secrets

---

## References

- [Hosting](https://tanstack.com/start/latest/docs/framework/react/guide/hosting)
