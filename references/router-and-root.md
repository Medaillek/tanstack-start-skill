# Router And Root Route

## Why It Matters

TanStack Start routing depends on two stable foundations:

- `src/router.tsx` wires the generated route tree into a router instance.
- `src/routes/__root.tsx` defines the document shell and global layout.

If either is shaped incorrectly, the app still looks close to correct in code review but
will behave incorrectly at runtime.

## Preferred Patterns

### `src/router.tsx`

- Export `getRouter()`, not a singleton router.
- Create and return a fresh router instance each time.
- Use the generated `routeTree` from `routeTree.gen.ts`.
- Configure router-wide behavior such as `scrollRestoration` here.

Example pattern:

```tsx
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

export function getRouter() {
  return createRouter({
    routeTree,
    scrollRestoration: true,
  })
}
```

### `src/routes/__root.tsx`

- Define the top-most route with `createRootRoute`.
- Render `HeadContent` inside `<head>`.
- Render `Scripts` at the end of `<body>`.
- Render `Outlet` where matched child routes should appear.
- Put global app shell concerns here because this route always renders.

Example pattern:

```tsx
import {
  Outlet,
  createRootRoute,
  HeadContent,
  Scripts,
} from '@tanstack/react-router'

export const Route = createRootRoute({
  component: RootComponent,
})

function RootComponent() {
  return (
    <html>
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

## Failure Modes

- Exporting a single router instance instead of `getRouter()`.
- Omitting `Scripts`, which breaks client-side behavior.
- Forgetting `Outlet`, which makes child routes disappear.
- Putting route markup outside the root document structure.
- Editing `routeTree.gen.ts` instead of changing route files.

## Review Checklist

- Does `getRouter()` return a new router instance?
- Is `routeTree` imported from the generated file?
- Is `HeadContent` inside `<head>`?
- Is `Scripts` at the bottom of `<body>`?
- Is `Outlet` present where child route content should render?

## References

- https://tanstack.com/start/latest/docs/framework/react/guide/routing
- https://tanstack.com/router/latest/docs/guide/creating-a-router
- https://tanstack.com/router/latest/docs/guide/outlets