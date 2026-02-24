# 2. Routing & Navigation

## File Conventions

| File            | Purpose                                       |
| --------------- | --------------------------------------------- |
| `page.tsx`      | Defines a route's unique UI                   |
| `layout.tsx`    | Shared UI wrapper; persists across navigation |
| `template.tsx`  | Like layout but re-mounts on navigation       |
| `loading.tsx`   | Instant loading UI (Suspense boundary)        |
| `error.tsx`     | Error boundary for the route segment          |
| `not-found.tsx` | 404 UI for the segment                        |
| `route.ts`      | API endpoint (GET, POST, etc.)                |

## Best Practices

- **Use route groups `(groupName)`** to organize routes without affecting URL structure. Example: `(auth)` for login/register pages.
- **Use parallel routes `@slotName`** for complex layouts showing multiple independent page sections simultaneously (dashboards, modals).
- **Use intercepting routes `(.)`, `(..)`, `(..)(..)`** for modal patterns where a route can be intercepted for inline display.
- **Prefer `<Link>` over `<a>`** for internal navigation — enables prefetching and client-side transitions.
- **Use `usePathname()` and `useSearchParams()`** from `next/navigation` (not `next/router`) in the App Router.
- **Dynamic routes**: Use `[slug]` for dynamic segments, `[...slug]` for catch-all, `[[...slug]]` for optional catch-all.
- **Implement `generateStaticParams()`** for static generation of dynamic routes.

```tsx
// ✅ Good: Prefetching with Link
import Link from "next/link";

<Link href="/dashboard" prefetch={true}>
  Dashboard
</Link>;

// ✅ Good: Programmatic navigation
("use client");
import { useRouter } from "next/navigation";
const router = useRouter();
router.push("/dashboard");
```
