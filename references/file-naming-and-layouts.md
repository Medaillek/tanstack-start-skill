# File Naming And Layouts

## Why It Matters

In TanStack Router, file names are not cosmetic. They define the route tree, the URL,
and how components nest. Most routing bugs come from choosing the wrong file shape,
not from the component code itself.

## Core Naming Rules

- `__root.tsx` is the required root route file.
- `index.tsx` matches the exact parent path.
- `.` creates nested segments in flat route files.
- `$param` creates a required path parameter.
- `{-$param}` creates an optional path parameter.
- `$.tsx` creates a splat or wildcard segment.
- `_prefix` creates a pathless layout route.
- `suffix_` prevents a route from nesting under its matching parent.
- `-prefix` excludes a file or folder from route generation.
- `(group)` folders group routes without affecting the URL path.
- `route.tsx` can represent the route file for a directory path.

## Choose The Route Shape

### Use index routes for exact parent matches

Examples:

- `routes/index.tsx` => `/`
- `routes/posts/index.tsx` => `/posts`

### Use a layout parent when children should render inside it

Examples:

- `routes/posts.tsx`
- `routes/posts.$postId.tsx`

This produces a nested tree where the `posts` component wraps the post detail.

### Use a pathless layout when you want shared UI or logic without a URL segment

Examples:

- `_app.tsx`
- `_app.dashboard.tsx`
- `_app.settings.tsx`

This is the right choice for shared auth checks, section chrome, or provider setup that
should not appear in the URL.

### Use grouped folders for organization only

Example:

- `routes/(marketing)/about.tsx` still maps to `/about`

### Use unnested routes only when layout inheritance is the problem

The `_` suffix is an escape hatch. Use it when a route should live near related files but
must render outside the normal parent layout tree.

## Failure Modes

- Creating a parent file but forgetting to render `Outlet`.
- Using a pathless layout when a real URL segment was intended.
- Overusing unnested routes and breaking layout composition.
- Renaming route files manually without accounting for generated path changes.
- Treating grouped folders as URL segments.

## Review Checklist

- Does the file name match the intended URL?
- Should the route be nested, pathless, grouped, or unnested?
- Does the parent layout actually render `Outlet`?
- Are excluded helper files prefixed with `-` when colocated in route folders?
- Is `routeTree.gen.ts` being regenerated instead of hand-edited?

## References

- https://tanstack.com/router/latest/docs/routing/file-based-routing
- https://tanstack.com/router/latest/docs/routing/file-naming-conventions
- https://tanstack.com/router/latest/docs/routing/routing-concepts