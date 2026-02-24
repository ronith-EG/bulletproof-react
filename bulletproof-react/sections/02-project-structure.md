# 2. Project Structure

## Top-Level Layout

```
src/
├── app/                  # Application layer (routes, router config, root providers)
│   ├── routes/           # All route-level page components
│   ├── app.tsx           # Root App component
│   ├── provider.tsx      # Global providers (QueryClient, Router, Auth, Notifications)
│   └── router.tsx        # Router definition with lazy-loaded routes
│
├── assets/               # Static files: images, fonts, icons
├── components/           # Shared components used across the entire app
│   ├── errors/           # Error boundary components
│   ├── layouts/          # Shared layout wrappers (Sidebar, DashboardLayout)
│   ├── seo/              # SEO head management
│   └── ui/               # Generic UI primitives (Button, Form, Dialog, Table, etc.)
│
├── config/               # App configuration: env vars, route paths, constants
│   ├── env.ts            # Validated environment variables
│   └── paths.ts          # Centralized route path definitions
│
├── features/             # ★ Core of the architecture — feature-based modules
│   ├── auth/
│   ├── comments/
│   ├── discussions/
│   ├── teams/
│   └── users/
│
├── hooks/                # Shared hooks used across features
├── lib/                  # Pre-configured library instances (api-client, react-query, auth)
├── stores/               # Global client state stores (e.g. notifications Zustand store)
├── testing/              # Test utilities and MSW mocks
│   └── mocks/
│       ├── db.ts         # In-memory mock database
│       └── handlers/     # MSW request handlers per feature
├── types/                # Global TypeScript types (API response shapes, etc.)
└── utils/                # Shared pure utility functions
```

## Unidirectional Architecture Rule

```
shared (components, hooks, lib, utils, types)
        ↓  can be imported by
features/
        ↓  can be imported by
app/ (routes, router)
```

**Features must NEVER import from other features.** Compose features at the `app/` (route) level only.

Enforce with ESLint `import/no-restricted-paths`:

```js
// .eslintrc.cjs
'import/no-restricted-paths': ['error', {
  zones: [
    // No cross-feature imports
    { target: './src/features/auth',        from: './src/features', except: ['./auth'] },
    { target: './src/features/discussions', from: './src/features', except: ['./discussions'] },
    // Features/app cannot be imported by shared modules
    { target: ['./src/components', './src/hooks', './src/lib', './src/utils'],
      from: ['./src/features', './src/app'] },
    // Features cannot import from app
    { target: './src/features', from: './src/app' },
  ],
}],
```

## Where Things Go — Quick Reference

| What                                   | Where                                                    |
| -------------------------------------- | -------------------------------------------------------- |
| A component used only in `discussions` | `src/features/discussions/components/`                   |
| A component used across 2+ features    | `src/components/ui/`                                     |
| A hook used only in `auth`             | `src/features/auth/hooks/`                               |
| A hook used across features            | `src/hooks/`                                             |
| API call for `users`                   | `src/features/users/api/`                                |
| Axios instance config                  | `src/lib/api-client.ts`                                  |
| Zod schema for login form              | `src/lib/auth.tsx`                                       |
| Global notifications state             | `src/components/ui/notifications/notifications-store.ts` |
| Route path strings                     | `src/config/paths.ts`                                    |
| Environment variables                  | `src/config/env.ts`                                      |
| MSW mock handlers                      | `src/testing/mocks/handlers/<feature>.ts`                |
| Global TypeScript types                | `src/types/api.ts`                                       |
