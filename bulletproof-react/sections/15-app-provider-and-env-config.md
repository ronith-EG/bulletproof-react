# 15. App Provider Pattern & Environment Config

## The `AppProvider` Pattern

All global providers are composed into a single `AppProvider` component in `src/app/provider.tsx`. This creates a clean separation between infrastructure setup and page content:

```tsx
// src/app/provider.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";
import * as React from "react";
import { ErrorBoundary } from "react-error-boundary";
import { HelmetProvider } from "react-helmet-async";

import { MainErrorFallback } from "@/components/errors/main";
import { Notifications } from "@/components/ui/notifications";
import { Spinner } from "@/components/ui/spinner";
import { AuthLoader } from "@/lib/auth";
import { queryConfig } from "@/lib/react-query";

export const AppProvider = ({ children }: { children: React.ReactNode }) => {
  const [queryClient] = React.useState(
    () => new QueryClient({ defaultOptions: queryConfig }),
  );

  return (
    <React.Suspense
      fallback={
        <div className="flex h-screen w-screen items-center justify-center">
          <Spinner size="xl" />
        </div>
      }
    >
      <ErrorBoundary FallbackComponent={MainErrorFallback}>
        <HelmetProvider>
          <QueryClientProvider client={queryClient}>
            {import.meta.env.DEV && <ReactQueryDevtools />}
            <Notifications />
            <AuthLoader
              renderLoading={() => (
                <div className="flex h-screen w-screen items-center justify-center">
                  <Spinner size="xl" />
                </div>
              )}
            >
              {children}
            </AuthLoader>
          </QueryClientProvider>
        </HelmetProvider>
      </ErrorBoundary>
    </React.Suspense>
  );
};
```

### Provider Layering Order (outermost first)

1. **`React.Suspense`** — global loading fallback
2. **`ErrorBoundary`** — catches any unhandled error in the entire app
3. **`HelmetProvider`** — SEO/meta tag management (react-helmet-async)
4. **`QueryClientProvider`** — TanStack Query context
5. **`ReactQueryDevtools`** — dev-only query debugging panel
6. **`Notifications`** — global notifications toast system
7. **`AuthLoader`** — waits for auth state, shows spinner until user is loaded
8. **`{children}`** — the actual app (router)

> The `QueryClient` is created inside `useState(() => ...)` to ensure it's only instantiated once and remains stable across re-renders.

## Environment Variable Validation with Zod

Environment variables are validated at startup using a Zod schema in `src/config/env.ts`:

```ts
import * as z from "zod";

const createEnv = () => {
  const EnvSchema = z.object({
    API_URL: z.string(),
    ENABLE_API_MOCKING: z
      .string()
      .refine((s) => s === "true" || s === "false")
      .transform((s) => s === "true")
      .optional(),
    APP_URL: z.string().optional().default("http://localhost:3000"),
    APP_MOCK_API_PORT: z.string().optional().default("8080"),
  });

  // Strip Vite prefix from env vars
  const envVars = Object.entries(import.meta.env).reduce<
    Record<string, string>
  >((acc, [key, value]) => {
    if (key.startsWith("VITE_APP_")) {
      acc[key.replace("VITE_APP_", "")] = value;
    }
    return acc;
  }, {});

  const parsedEnv = EnvSchema.safeParse(envVars);

  if (!parsedEnv.success) {
    throw new Error(
      `Invalid env provided.\nThe following variables are missing or invalid:\n${Object.entries(
        parsedEnv.error.flatten().fieldErrors,
      )
        .map(([k, v]) => `- ${k}: ${v}`)
        .join("\n")}`,
    );
  }

  return parsedEnv.data;
};

export const env = createEnv();
```

### Why This Matters

- **Fail-fast** — if an env var is missing, the app crashes immediately with a clear error message listing exactly which variables are wrong
- **Type-safe** — `env.API_URL` is typed as `string`, `env.ENABLE_API_MOCKING` is typed as `boolean | undefined`
- **Documented** — the Zod schema serves as documentation for all required env vars
- **Prefix stripping** — Vite requires `VITE_APP_` prefix for client-exposed vars; this pattern strips it for cleaner usage

## Deployment

Serve the built app via a CDN for best delivery and performance. Recommended platforms:

- [Vercel](https://vercel.com/) — optimized for React/Next.js
- [Netlify](https://www.netlify.com/) — great for static and SSR
- [AWS CloudFront](https://aws.amazon.com/cloudfront/) — enterprise-grade CDN
- [CloudFlare](https://www.cloudflare.com/) — edge network with Workers support

## Additional Learning Resources

### React

- [Official React Documentation](https://react.dev/)
- [Tao Of React](https://alexkondov.com/tao-of-react/)
- [React Handbook](https://reacthandbook.dev/)
- [React Philosophies](https://github.com/mithi/react-philosophies)
- [React Patterns](https://reactpatterns.com/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

### JavaScript

- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS)
- [JavaScript Info](https://javascript.info/)
- [33 Concepts Every JS Developer Should Know](https://github.com/leonardomso/33-js-concepts)

### Best Practices

- [patterns.dev](https://www.patterns.dev/)
- [Naming Cheatsheet](https://github.com/kettanaito/naming-cheatsheet)
- [Clean Code JavaScript](https://github.com/ryanmcdermott/clean-code-javascript)
