# Params, Search, And Navigation

## Why It Matters

TanStack Router's type safety is strongest at the route boundary. Path params, search params,
and navigation options should be declared in route APIs so links, loaders, and components all
share the same source of truth.

## Path Params

### Preferred Patterns

- Use `$param` for required params.
- Use `{-$param}` for optional params.
- Read params with `Route.useParams()` inside route components.
- Use `getRouteApi()` in code-split files when importing `Route` directly is awkward.
- Use `params` in `loader` and `beforeLoad` instead of reparsing the URL.

Example:

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => fetchPost(params.postId),
  component: PostComponent,
})

function PostComponent() {
  const { postId } = Route.useParams()
  return <div>{postId}</div>
}
```

## Search Params

### Preferred Patterns

- Treat search as typed route state.
- Validate with `validateSearch` at the route definition.
- In Zod v4 projects, pass the schema directly.
- Prefer fallbacks for malformed values when the page can recover cleanly.
- Read validated search with `Route.useSearch()`.

Example:

```tsx
import { z } from 'zod'

const searchSchema = z.object({
  page: z.number().catch(1),
  filter: z.string().catch(''),
})

export const Route = createFileRoute('/shop/products')({
  validateSearch: searchSchema,
  component: ProductsPage,
})

function ProductsPage() {
  const { page, filter } = Route.useSearch()
  return <div>{page} {filter}</div>
}
```

## Navigation

### Preferred Patterns

- Prefer `Link` for user-triggered navigation.
- Pass `params`, `search`, `hash`, and `state` as separate options.
- Avoid interpolating dynamic values directly into `to`.
- Use `from` when relative navigation or incremental search updates need better typing.
- Use `to="."` to update search on the current route.
- Use `to=".."` to navigate to the parent route.

Example:

```tsx
<Link
  from={Route.fullPath}
  to="."
  search={(prev) => ({ ...prev, page: prev.page + 1 })}
>
  Next page
</Link>
```

Use `useNavigate` for side-effect navigation:

```tsx
const navigate = useNavigate({ from: '/posts/$postId' })

navigate({
  to: '/posts/$postId',
  params: { postId: '123' },
})
```

## Failure Modes

- Manually concatenating params into `to` strings.
- Reading raw `URLSearchParams` in route components instead of validated search state.
- Using `useNavigate` where `Link` should be rendered.
- Forgetting `from` and losing helpful relative-path inference.
- Throwing hard validation errors for recoverable search state.

## Review Checklist

- Are route params declared in the file path and consumed through route APIs?
- Is `validateSearch` defining the search boundary?
- Do links pass `params` and `search` separately?
- Is relative navigation using an appropriate `from` value?
- Are optional params intentionally inherited, cleared, or set to `undefined`?

## References

- https://tanstack.com/router/latest/docs/guide/path-params
- https://tanstack.com/router/latest/docs/guide/search-params
- https://tanstack.com/router/latest/docs/guide/navigation