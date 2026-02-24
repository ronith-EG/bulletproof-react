# 5. API Layer

## Single Pre-Configured API Client

All HTTP calls go through one Axios instance in `src/lib/api-client.ts`:

```ts
import Axios from "axios";
import { useNotifications } from "@/components/ui/notifications";
import { env } from "@/config/env";
import { paths } from "@/config/paths";

export const api = Axios.create({ baseURL: env.API_URL });

// Request interceptor: attach credentials
api.interceptors.request.use((config) => {
  config.headers.Accept = "application/json";
  config.withCredentials = true; // sends HttpOnly auth cookies
  return config;
});

// Response interceptor: error handling + auto-redirect on 401
api.interceptors.response.use(
  (response) => response.data, // unwrap data automatically
  (error) => {
    const message = error.response?.data?.message || error.message;
    useNotifications
      .getState()
      .addNotification({ type: "error", title: "Error", message });

    if (error.response?.status === 401) {
      window.location.href = paths.auth.login.getHref(window.location.pathname);
    }
    return Promise.reject(error);
  },
);
```

## API Request Declaration Pattern (3-Part File)

Each API call in a feature follows: **types + fetcher + hook**.

```ts
// src/features/discussions/api/get-discussions.ts
import { queryOptions, useQuery } from "@tanstack/react-query";
import { api } from "@/lib/api-client";
import { QueryConfig } from "@/lib/react-query";
import { Discussion, Meta } from "@/types/api";

// 1. The typed fetcher function
export const getDiscussions = (
  page = 1,
): Promise<{ data: Discussion[]; meta: Meta }> =>
  api.get("/discussions", { params: { page } });

// 2. Re-usable queryOptions (used in components AND for prefetching in loaders)
export const getDiscussionsQueryOptions = ({ page }: { page?: number } = {}) =>
  queryOptions({
    queryKey: page ? ["discussions", { page }] : ["discussions"],
    queryFn: () => getDiscussions(page),
  });

// 3. The consuming React hook
type UseDiscussionsOptions = {
  page?: number;
  queryConfig?: QueryConfig<typeof getDiscussionsQueryOptions>;
};

export const useDiscussions = ({ queryConfig, page }: UseDiscussionsOptions) =>
  useQuery({ ...getDiscussionsQueryOptions({ page }), ...queryConfig });
```

The same 3-part pattern applies to **mutations** (`useMutation` instead of `useQuery`).

## Why This Pattern

- **Typed responses** flow through the entire app via type inference
- **`queryOptions` factories** enable prefetching in route loaders _and_ direct use in components
- **Colocated declarations** make it easy to find every API endpoint available in the app
- **Single API client** ensures consistent auth headers, error handling, and base URL
