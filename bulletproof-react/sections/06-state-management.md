# 6. State Management

State is categorized into 5 types — each managed with different tools:

## 1. Component State — `useState` / `useReducer`

For state local to a component. Lift up only when needed by multiple components.

- `useState` — for simpler, independent state values
- `useReducer` — for complex state where a single action updates multiple values

> Always start with local state. Only elevate if truly needed.

## 2. Application State — Zustand / Context

For global UI concerns: notifications, modals, color mode toggles.

```ts
// src/components/ui/notifications/notifications-store.ts (Zustand)
import { create } from "zustand";

export const useNotifications = create<NotificationsStore>((set) => ({
  notifications: [],
  addNotification: (n) =>
    set((s) => ({ notifications: [...s.notifications, n] })),
  dismissNotification: (id) =>
    set((s) => ({
      notifications: s.notifications.filter((n) => n.id !== id),
    })),
}));
```

**Good options:** React Context + hooks, Zustand, Jotai, Redux Toolkit, MobX, XState

> Avoid unnecessarily globalizing all state from the start. Localize as much as possible.

## 3. Server Cache State — TanStack Query

**Never store remote data in a global JS state store.** Use TanStack Query (react-query) for all server data:

- **Queries** for reads (`useQuery`)
- **Mutations** for writes (`useMutation`)
- **Prefetching** with `queryClient.prefetchQuery` in route loaders
- Automatic deduplication, background refresh, optimistic updates

**Other options:** SWR, Apollo Client, urql, RTK Query

## 4. Form State — React Hook Form + Zod

```ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(5),
});
const form = useForm({ resolver: zodResolver(schema) });
```

Best practices:

- Create an abstracted `<Form>` wrapper component adapting the library to app needs
- Create consistent input field components (`<Input>`, `<Select>`, `<Textarea>`)
- Integrate validation directly through Zod schemas

**Other options:** Formik, React Final Form. Validation: Zod or Yup.

## 5. URL State — React Router / Next.js Router

Filters, search, pagination, tabs — store in URL params so state is shareable and bookmarkable.

Use React Router's `useSearchParams` or Next.js router for reading/writing URL state.
