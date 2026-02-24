# 10. Security

## Critical: Authentication & Authorization

> **IMPORTANT (CVE-2025-29927):** Never rely solely on middleware for authentication. Middleware authorization can be bypassed.

- **Use a Data Access Layer (DAL)** — verify auth in every data-fetching function, not just at the middleware/page level.
- **Validate sessions in Server Components and Server Actions** — these are the secure boundary.
- **Use middleware only for optimistic redirects** (cookie existence checks), not for hard auth gates.
- **Use established auth libraries**: NextAuth.js / Auth.js, Clerk, Auth0, Supabase Auth.

```tsx
// data/user.ts (DAL pattern)
import { auth } from "@/lib/auth";
import { redirect } from "next/navigation";

export async function getCurrentUser() {
  const session = await auth();
  if (!session?.user) {
    redirect("/login");
  }
  return session.user;
}

export async function getUserProfile(userId: string) {
  const currentUser = await getCurrentUser(); // Auth check built-in
  if (currentUser.id !== userId && currentUser.role !== "admin") {
    throw new Error("Unauthorized");
  }
  return db.user.findUnique({ where: { id: userId } });
}
```

## General Security

- **Store tokens in `HttpOnly` cookies** — never in `localStorage` or `sessionStorage`.
- **CSRF protection**: Server Actions have built-in CSRF protection. For Route Handlers, implement manually.
- **Input validation**: Validate ALL inputs server-side with Zod. Never trust client data.
- **Sanitize user content**: Use `DOMPurify` or similar before rendering user-generated HTML.
- **Environment variables**: Use `NEXT_PUBLIC_` prefix only for truly public values. Sensitive keys must stay server-only.
- **Rate limiting**: Implement on API routes and Server Actions (use `upstash/ratelimit` or similar).
- **Security headers**: Configure in `next.config.js`:
  ```js
  headers: () => [
    {
      source: '/(.*)',
      headers: [
        { key: 'X-Frame-Options', value: 'DENY' },
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        { key: 'Permissions-Policy', value: 'camera=(), microphone=()' },
      ],
    },
  ],
  ```
- **Keep Next.js updated** — promptly apply security patches.
