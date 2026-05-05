# Integrations: Path Aliases, Tailwind, SEO, Markdown & Observability

> Covers: `path-aliases`, `tailwind-integration`, `seo`, `rendering-markdown`, `observability`, `llmo`
> Note: Some official pages (path-aliases, tailwind-integration, seo, llmo) returned 403 — this file synthesizes known patterns.

---

## Path Aliases

### tsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "~/*": ["./src/*"],
      "@/*": ["./src/*"]
    }
  }
}
```

### vite.config.ts

```ts
import path from 'node:path'

export default defineConfig({
  resolve: {
    alias: {
      '~': path.resolve(__dirname, './src'),
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

> In this project, `~` is used for cross-feature imports: `import { db } from '~/db'`, `import { env } from '~/env'`.

---

## Tailwind CSS v4 (Project Setup)

This project uses Tailwind CSS v4 with `@theme inline` CSS design tokens.

```sh
pnpm add -D tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tanstackStart(),
    viteReact(),
    tailwindcss(),
  ],
})
```

```css
/* src/styles/app.css */
@import 'tailwindcss';

@theme inline {
  --color-sea-ink: #173a40;
  --color-lagoon: #4fb8b2;
  --color-lagoon-deep: #328f97;
  --color-palm: #2f6a4a;
}
```

Import in root:

```ts
// src/routes/__root.tsx
import '~/styles/app.css'
```

No `tailwind.config.js` needed for v4 — configuration lives in the CSS file.

---

## SEO & Head Management

Use the `head` function on route definitions. `<HeadContent />` in the root renders them.

```ts
// __root.tsx
import { HeadContent, Scripts } from '@tanstack/react-start'

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    ],
    links: [{ rel: 'icon', href: '/favicon.ico' }],
  }),
  component: RootComponent,
})

function RootComponent() {
  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  )
}
```

### Per-route head

```ts
export const Route = createFileRoute('/blog/$slug')({
  loader: ({ params }) => fetchPost(params.slug),
  head: ({ loaderData }) => ({
    title: loaderData?.title,
    meta: [
      { name: 'description', content: loaderData?.excerpt },
      { property: 'og:title', content: loaderData?.title },
      { property: 'og:description', content: loaderData?.excerpt },
      { property: 'og:type', content: 'article' },
    ],
    links: [
      { rel: 'canonical', href: `https://example.com/blog/${loaderData?.slug}` },
    ],
  }),
  component: BlogPostPage,
})
```

### JSON-LD structured data

```ts
head: () => ({
  scripts: [
    {
      type: 'application/ld+json',
      children: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'WebSite',
        name: 'My App',
        url: 'https://example.com',
      }),
    },
  ],
})
```

---

## Rendering Markdown

### with `marked`

```sh
pnpm add marked
```

```tsx
import { marked } from 'marked'

function MarkdownContent({ content }: { content: string }) {
  return (
    <div
      className="prose"
      dangerouslySetInnerHTML={{ __html: marked.parse(content) }}
    />
  )
}
```

### with `@mdx-js/rollup` (MDX files as routes)

```sh
pnpm add -D @mdx-js/rollup @mdx-js/react
```

```ts
// vite.config.ts
import mdx from '@mdx-js/rollup'

export default defineConfig({
  plugins: [
    { enforce: 'pre', ...mdx() },
    tanstackStart(),
    viteReact(),
  ],
})
```

### with `react-markdown`

```sh
pnpm add react-markdown
```

```tsx
import ReactMarkdown from 'react-markdown'

;<ReactMarkdown>{markdownString}</ReactMarkdown>
```

---

## Observability

### OpenTelemetry (generic)

```sh
pnpm add @opentelemetry/sdk-node @opentelemetry/auto-instrumentations-node
```

```ts
// src/instrumentation.ts (loaded before server)
import { NodeSDK } from '@opentelemetry/sdk-node'
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node'

const sdk = new NodeSDK({
  traceExporter: /* your exporter */,
  instrumentations: [getNodeAutoInstrumentations()],
})
sdk.start()
```

### Sentry

```sh
pnpm add @sentry/react
```

```ts
// src/client.tsx
import * as Sentry from '@sentry/react'

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  integrations: [Sentry.tanstackRouterBrowserTracingIntegration(router)],
})
```

Use `Sentry.withSentryReactRouterV7Routing` or the TanStack-specific integration for automatic route instrumentation.

---

## LLM Optimization (llmo)

Help AI crawlers understand your site:

```ts
// routes/llms.txt.ts — serve an LLM-readable sitemap
export const Route = createFileRoute('/llms.txt')({
  server: {
    handlers: {
      GET: async () => {
        const content = `# My App\n\n> Brief description\n\nPages:\n- /about\n- /blog\n`
        return new Response(content, { headers: { 'Content-Type': 'text/plain' } })
      },
    },
  },
})
```

Best practices:
- `/llms.txt` with plain-text site description (like robots.txt for LLMs)
- JSON-LD structured data on pages (see SEO section above)
- `<meta name="description">` on all pages
- Semantic HTML and meaningful heading hierarchy
- `/sitemap.xml` for page discovery

---

## References

- [TanStack Start Docs — Guides](https://tanstack.com/start/latest/docs/framework/react/overview)
- [Tailwind CSS v4 Docs](https://tailwindcss.com/docs)
- [TanStack Router — Head Management](https://tanstack.com/router/latest/docs/framework/react/guide/head-management)
- [marked](https://marked.js.org/)
- [react-markdown](https://github.com/remarkjs/react-markdown)
- [OpenTelemetry Node](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/)
- [Sentry React](https://docs.sentry.io/platforms/javascript/guides/react/)
