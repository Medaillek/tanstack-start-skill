# Route Data Loading, Deferred Data, and External Data Caches

## Why It Matters

TanStack Start relies on TanStack Router loaders for route-level data orchestration.
Good loader design prevents waterfalls, improves SSR/SEO, and keeps route transitions
fast while preserving type safety.

## Route Loading Lifecycle (Mental Model)

When location changes, router work is roughly:

1. Match routes and parse params/search
2. Run `beforeLoad` serially
3. Run loaders in parallel
4. Render route components (or pending/error boundaries as needed)

The lifecycle is why route loaders are the best place to coordinate critical data
for the next screen.

## Core Loader Patterns

### Basic loader + consumption

```tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  component: PostsPage,
})

function PostsPage() {
  const posts = Route.useLoaderData()
  return <PostsList posts={posts} />
}
```

If direct `Route` import is awkward in split files, use `getRouteApi('/posts')`.

### Object loader form for loader-specific behavior

```tsx
export const Route = createFileRoute('/posts')({
  loader: {
    handler: () => fetchPosts(),
    staleReloadMode: 'blocking',
  },
})
```

Use object form when configuring loader options like `staleReloadMode`.

## Cache and Reload Controls

### Keys and dependencies

- Router cache key uses parsed pathname plus `loaderDeps`.
- Use `loaderDeps` for search values that truly influence loaded data.
- Do not pass the full search object unless every search field affects the loader.

```tsx
export const Route = createFileRoute('/posts')({
  validateSearch: z.object({
    page: z.number().catch(1),
    limit: z.number().catch(20),
  }),
  loaderDeps: ({ search }) => ({ page: search.page, limit: search.limit }),
  loader: ({ deps }) => fetchPosts(deps),
})
```

### Freshness and garbage collection

- `staleTime`: freshness window for normal navigations
- `preloadStaleTime`: freshness window for preloads
- `gcTime`: how long inactive loader data stays in memory
- `shouldReload`: extra gate for deciding reload behavior

Important defaults:

- `staleTime` defaults to `0`
- `preloadStaleTime` defaults to `30_000`
- `gcTime` defaults to `30 * 60_000`
- stale reload mode defaults to background SWR behavior

### Useful strategies

- Mostly static data: set `staleTime` to a higher value
- Never auto-stale: use `staleTime: Infinity`
- Entry/deps-only style reloads: combine `gcTime: 0` with `shouldReload: false`

## Loader Inputs You Should Actually Use

Useful loader params include:

- `params` for path variables
- `deps` for validated `loaderDeps`
- `context` for injected services or clients
- `abortController.signal` to cancel outdated requests
- `preload` to adapt behavior for preload vs navigation

```tsx
export const Route = createFileRoute('/posts')({
  loader: ({ abortController }) =>
    fetch('/api/posts', { signal: abortController.signal }).then((r) => r.json()),
})
```

## Deferred Data Loading

Use deferred data when part of the route data is slow and non-critical.

### Router-native deferred pattern

1. Await critical data in loader
2. Return slow data as unresolved promise
3. Render slow part with `Await` (or React 19 `use()`)

```tsx
import { Await, createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  loader: async () => {
    const slowCommentsPromise = fetchSlowComments()
    const post = await fetchPost()

    return { post, slowCommentsPromise }
  },
  component: PostPage,
})

function PostPage() {
  const { post, slowCommentsPromise } = Route.useLoaderData()

  return (
    <>
      <PostCard post={post} />
      <Await promise={slowCommentsPromise} fallback={<CommentsSkeleton />}>
        {(comments) => <CommentsList comments={comments} />}
      </Await>
    </>
  )
}
```

## External Data Loading (TanStack Query and similar)

Use router loaders to coordinate external caches, not to duplicate component-level
fetching logic.

### Preferred TanStack Query shape

```tsx
const postsQuery = queryOptions({
  queryKey: ['posts'],
  queryFn: fetchPosts,
})

export const Route = createFileRoute('/posts')({
  loader: ({ context: { queryClient } }) =>
    queryClient.ensureQueryData(postsQuery),
  component: PostsPage,
})

function PostsPage() {
  const { data } = useSuspenseQuery(postsQuery)
  return <PostsList posts={data} />
}
```

### External cache + deferred behavior

With external caches, defer by prefetching slow queries in loader without awaiting
them, then consume via Suspense-enabled hooks in nested components.

### Forward all load/preload/reload events to external cache

If the external cache handles dedupe/freshness, set router default preload staleness
to `0` so every preload/load event reaches the loader:

```tsx
const router = createRouter({
  routeTree,
  defaultPreloadStaleTime: 0,
})
```

## SSR Dehydrate/Hydrate for External Caches

When using external caches on SSR, create them inside router creation and wire
router `dehydrate`/`hydrate` hooks so server-fetched data is available on the
client without refetch flash.

## Pending and Error UX

- Use `pendingComponent` for slow loaders
- Tune `pendingMs` and `pendingMinMs` to avoid spinner flash
- Use route `errorComponent`/`onError` for loader failures
- For retrying failed loader routes, prefer `router.invalidate()`

## Failure Modes

- Fetching critical route data only in components, causing waterfalls
- Using search params in loaders without `loaderDeps`, causing cache mismatch
- Returning full search object in `loaderDeps` and triggering noisy reloads
- Combining external cache hooks with no loader prefetch, causing loading flicker
- Ignoring `AbortSignal`, allowing stale requests to race and overwrite data

## Review Checklist

- Is critical render data loaded from route loaders?
- Do `loaderDeps` include only fields used by the loader?
- Are `staleTime`/`preloadStaleTime`/`gcTime` values intentional?
- Is deferred data actually non-critical, with proper `Await`/Suspense fallback?
- If using TanStack Query, does loader seed cache via `ensureQueryData` or prefetch?
- Are retries and error boundaries wired with `router.invalidate()` where relevant?

## References

- https://tanstack.com/router/latest/docs/guide/data-loading
- https://tanstack.com/router/latest/docs/guide/deferred-data-loading
- https://tanstack.com/router/latest/docs/guide/external-data-loading