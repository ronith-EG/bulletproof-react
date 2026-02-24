# 4. Data Fetching & Caching

## Next.js 15 Caching Defaults

> **Breaking change in v15:** `fetch()`, GET Route Handlers, and client navigations are **no longer cached by default**. You must explicitly opt-in to caching.

## Best Practices

- **Fetch data in Server Components** — avoid `useEffect` for initial data loads.
- **Use explicit cache directives**:

  ```tsx
  // Static data — cache indefinitely
  fetch(url, { cache: "force-cache" });

  // Revalidate every 60 seconds
  fetch(url, { next: { revalidate: 60 } });

  // Always fresh (default in v15)
  fetch(url, { cache: "no-store" });
  ```

- **Use `unstable_cache` / `cache()`** for non-fetch data sources (database queries).
- **Implement on-demand revalidation** via `revalidatePath()` or `revalidateTag()` for CMS webhooks or after mutations.
- **Deduplicate requests**: Next.js automatically deduplicates identical `fetch()` calls within a single render pass — don't manually optimize this.
- **Avoid waterfalls**: Use `Promise.all()` or parallel data fetching when requests are independent.
- **Use Suspense boundaries** to stream independent data sections.

```tsx
// ✅ Good: Parallel fetching
async function DashboardPage() {
  const [user, analytics, notifications] = await Promise.all([
    getUser(),
    getAnalytics(),
    getNotifications(),
  ]);
  return (
    <Dashboard
      user={user}
      analytics={analytics}
      notifications={notifications}
    />
  );
}
```
