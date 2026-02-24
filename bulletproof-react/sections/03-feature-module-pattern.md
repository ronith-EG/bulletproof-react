# 3. Feature Module Pattern

Each feature in `src/features/<feature-name>/` is a self-contained vertical slice.

## Feature Folder Structure

```
src/features/discussions/
├── api/
│   ├── get-discussions.ts    # Query: fetcher + queryOptions + useQuery hook
│   ├── get-discussion.ts
│   ├── create-discussion.ts  # Mutation: mutationFn + useMutation hook
│   └── delete-discussion.ts
├── assets/                   # Feature-specific static files
├── components/               # Feature-specific UI components
│   ├── discussions-list.tsx
│   ├── create-discussion.tsx
│   └── discussion-view.tsx
├── hooks/                    # Feature-specific custom hooks
├── stores/                   # Feature-specific state (if needed)
├── types/                    # Feature-specific TypeScript types
└── utils/                    # Feature-specific utilities
```

> **Only include folders that are needed.** No empty `hooks/` if a feature has none.

## Key Rules

1. **No cross-feature imports** — `discussions` must never import from `comments` or `auth`. Features are composed together at the route level in `app/`.

2. **No barrel files (index.ts)** — barrel exports were previously recommended but hurt Vite tree-shaking and can cause circular dependency issues. **Import directly from the file path.**

3. **Feature independence** — if you need data from another feature, pass it as props from the route-level component that composes both features.

4. **Shared API folder alternative** — in some cases it may be more practical to keep all API calls outside features in a dedicated `api/` folder if there are many shared API calls between features.
