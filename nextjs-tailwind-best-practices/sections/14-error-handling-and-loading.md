# 14. Error Handling & Loading States

## Error Boundaries

```tsx
// app/dashboard/error.tsx
"use client";

export default function DashboardError({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div role="alert" className="flex flex-col items-center gap-4 p-8">
      <h2 className="text-xl font-semibold text-destructive">
        Something went wrong
      </h2>
      <p className="text-muted-foreground">{error.message}</p>
      <button
        onClick={reset}
        className="rounded-md bg-primary-600 px-4 py-2 text-white"
      >
        Try again
      </button>
    </div>
  );
}
```

## Loading States

```tsx
// app/dashboard/loading.tsx
export default function DashboardLoading() {
  return (
    <div className="grid grid-cols-3 gap-4 p-8">
      {Array.from({ length: 6 }).map((_, i) => (
        <div key={i} className="h-32 animate-pulse rounded-lg bg-gray-200" />
      ))}
    </div>
  );
}
```

## Best Practices

- **Use `loading.tsx`** at every route segment for instant skeleton UIs.
- **Use `error.tsx`** at segment boundaries — errors are contained, not page-wide.
- **Use `<Suspense>`** around individual async components for granular streaming.
- **Use `notFound()`** function from `next/navigation` for 404 scenarios.
- **Use `global-error.tsx`** at the root for catching root layout errors.
- **Log errors server-side** — send to monitoring (Sentry, LogRocket, Datadog).
- **Show user-friendly messages** — never expose stack traces or internal errors.
