# 8. Routing & Code Splitting

## Centralized Path Definitions

All route paths are defined in a single `src/config/paths.ts` file:

```ts
export const paths = {
  home: { path: "/", getHref: () => "/" },
  auth: {
    login: {
      path: "/auth/login",
      getHref: (redirectTo?: string) =>
        `/auth/login${redirectTo ? `?redirectTo=${encodeURIComponent(redirectTo)}` : ""}`,
    },
    register: { path: "/auth/register", getHref: () => "/auth/register" },
  },
  app: {
    root: { path: "/app", getHref: () => "/app" },
    dashboard: { path: "/app/dashboard", getHref: () => "/app/dashboard" },
    discussions: {
      path: "/app/discussions",
      getHref: () => "/app/discussions",
    },
    discussion: {
      path: "/app/discussions/:discussionId",
      getHref: (id: string) => `/app/discussions/${id}`,
    },
  },
} as const;
```

Benefits:

- Single source of truth for all URLs
- `path` for route definitions, `getHref()` for link generation
- Type-safe — no magic strings scattered across the codebase

## Lazy Loading at Route Level

Every route is lazy-loaded to enable automatic code splitting:

```ts
// src/app/router.tsx
export const createAppRouter = (queryClient: QueryClient) =>
  createBrowserRouter([
    {
      path: paths.home.path,
      lazy: () => import('./routes/landing').then(convert(queryClient)),
    },
    {
      path: paths.app.root.path,
      element: <ProtectedRoute><AppRoot /></ProtectedRoute>,
      ErrorBoundary: AppRootErrorBoundary,
      children: [
        {
          path: paths.app.discussions.path,
          lazy: () => import('./routes/app/discussions/discussions')
                        .then(convert(queryClient)),
        },
        // ... more child routes
      ],
    },
    { path: '*', lazy: () => import('./routes/not-found').then(convert(queryClient)) },
  ]);
```

## The `convert()` Helper

Maps route module exports (`clientLoader`, `clientAction`, `Component`) to react-router's expected format, injecting the `queryClient` for data prefetching:

```ts
const convert = (queryClient: QueryClient) => (m: any) => {
  const { clientLoader, clientAction, default: Component, ...rest } = m;
  return {
    ...rest,
    loader: clientLoader?.(queryClient),
    action: clientAction?.(queryClient),
    Component,
  };
};
```

## Code Splitting Best Practices

- Split at the **route level** — each page is its own chunk
- **Avoid excessive splitting** — too many tiny chunks increases HTTP requests
- The initial bundle should only contain the shell (layout, auth check, router)
- Additional route code is fetched on demand when the user navigates
