# 9. Authentication & Authorization

## Auth Setup (`src/lib/auth.tsx`)

Uses `react-query-auth` to wire up user state with TanStack Query:

```ts
import { configureAuth } from "react-query-auth";
import { z } from "zod";
import { api } from "./api-client";

// Validation schemas co-located with auth
export const loginInputSchema = z.object({
  email: z.string().min(1, "Required").email("Invalid email"),
  password: z.string().min(5, "Required"),
});

export const registerInputSchema = z
  .object({
    email: z.string().min(1, "Required"),
    firstName: z.string().min(1, "Required"),
    lastName: z.string().min(1, "Required"),
    password: z.string().min(5, "Required"),
  })
  .and(
    z
      .object({ teamId: z.string().min(1), teamName: z.null().default(null) })
      .or(
        z.object({
          teamName: z.string().min(1),
          teamId: z.null().default(null),
        }),
      ),
  );

export const { useUser, useLogin, useLogout, useRegister, AuthLoader } =
  configureAuth({
    userFn: () => api.get("/auth/me").then((r) => r.data),
    loginFn: async (data) => {
      const response = await api.post("/auth/login", data);
      return response.user;
    },
    registerFn: async (data) => {
      const response = await api.post("/auth/register", data);
      return response.user;
    },
    logoutFn: () => api.post("/auth/logout"),
  });
```

**The app considers the user authenticated if a `user` object exists in the query cache.**

## Route Protection

```tsx
export const ProtectedRoute = ({ children }: { children: React.ReactNode }) => {
  const user = useUser();
  const location = useLocation();

  if (!user.data) {
    return (
      <Navigate to={paths.auth.login.getHref(location.pathname)} replace />
    );
  }
  return children;
};
```

Used in the router to wrap protected route trees.

## Token Storage

- **Preferred:** `HttpOnly` cookies (inaccessible to JS, protected from XSS). The API sets the cookie on login.
- **Avoid:** `localStorage` — vulnerable to XSS token theft.
- The Axios client sends `withCredentials: true` to include cookies automatically.

## Authorization — RBAC + PBAC

### RBAC (Role-Based Access Control)

```tsx
// Restrict UI elements by user role
<Authorization allowedRoles={[ROLES.ADMIN]}>
  <DeleteButton />
</Authorization>
```

Roles like `USER` and `ADMIN` determine access to features. For example, only admins can delete discussions.

### PBAC (Permission-Based Access Control)

```tsx
// More granular: only the resource owner can perform the action
<Authorization policyCheck={canDeleteComment(user, comment)}>
  <DeleteButton />
</Authorization>
```

PBAC is used when access depends on specific criteria (e.g., only the author of a comment can delete it).

> NOTE: Client-side auth enhances UX and complements server-side security. **Always implement robust auth on the server too.**
