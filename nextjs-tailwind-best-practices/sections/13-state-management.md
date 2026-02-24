# 13. State Management

## Hierarchy of State Solutions

1. **URL state** (`searchParams`, `useSearchParams`) — for filters, pagination, tabs. Shareable and bookmarkable.
2. **React Server Components** — data fetched on server, passed as props. No client state needed.
3. **React `useState` / `useReducer`** — for local component interactivity.
4. **React Context** — for theme, locale, auth status. Place providers as deep as possible.
5. **External stores** (Zustand, Jotai) — only for complex cross-component client state.

## Best Practices

- **Prefer server-side state** — fetch in Server Components, avoid redundant client state.
- **Use URL for shareable state** — filters, sort orders, pagination, search queries.
- **Avoid prop drilling** — use composition (`children` pattern) before reaching for Context.
- **Minimize Context scope** — don't wrap the entire app. Split contexts by concern.
- **Avoid `useEffect` for data fetching** — use Server Components or React Query/SWR for client-side needs.
