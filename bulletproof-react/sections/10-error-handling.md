# 10. Error Handling

Three layers of error handling:

## 1. API Errors — Axios Interceptor

Caught globally in the API client's response interceptor:

- Shows a toast notification with the error message using the notifications store
- Auto-redirects to `/login` on `401 Unauthorized`
- Rejects the promise so per-call error handling can also catch it

```ts
// In src/lib/api-client.ts response interceptor
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const message = error.response?.data?.message || error.message;
    useNotifications.getState().addNotification({
      type: "error",
      title: "Error",
      message,
    });

    if (error.response?.status === 401) {
      window.location.href = paths.auth.login.getHref(window.location.pathname);
    }
    return Promise.reject(error);
  },
);
```

## 2. In-App Errors — React Error Boundaries

- Place **multiple** error boundaries at different parts of the UI tree
- If an error occurs, it is **contained locally** without crashing the entire app
- Each route can export its own `ErrorBoundary` component for react-router

```tsx
// In a route file
export const ErrorBoundary = () => {
  const error = useRouteError();
  return <MainErrorFallback error={error} />;
};
```

Best practice: Have error boundaries at:

- The root level (global catch-all)
- Each major route segment
- Critical interactive sections (forms, dashboards)

## 3. Error Tracking — Sentry

For production monitoring:

- Use [Sentry](https://sentry.io/) to automatically report runtime errors
- **Upload source maps** so Sentry maps minified errors back to source code lines
- Track which platform, browser, and OS the error occurred on
- Set up alerts for new/recurring issues

> While you can DIY error tracking, established tools like Sentry handle edge cases and scale far better.
