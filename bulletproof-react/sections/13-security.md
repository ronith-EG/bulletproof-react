# 13. Security

## Authentication Token Storage

- **Preferred:** `HttpOnly` cookies — inaccessible to JavaScript, protected from XSS attacks. The real API should enforce the `HttpOnly` attribute.
- **Avoid:** `localStorage` — vulnerable to XSS token theft. If any XSS vulnerability exists, tokens in localStorage can be stolen by malicious actors.

## XSS Prevention

### Sanitize All User Input

Sanitize user-generated content before displaying it in the application to prevent Cross-Site Scripting attacks.

```tsx
// Example: sanitize markdown preview
import DOMPurify from "dompurify";

export const MarkdownPreview = ({ content }: { content: string }) => {
  const sanitized = DOMPurify.sanitize(content);
  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
};
```

> Never use `dangerouslySetInnerHTML` with unsanitized data.

## User Data Handling

User info is a global piece of state available from anywhere via `react-query-auth`:

```ts
const { useUser, useLogin, useLogout, useRegister } = configureAuth(authConfig);
```

The app considers the user authenticated if a `user` object is present in the query cache.

## Authorization Models

### RBAC (Role-Based Access Control)

Access determined by user roles (e.g., `USER`, `ADMIN`):

```tsx
<Authorization allowedRoles={[ROLES.ADMIN]}>
  <AdminOnlyFeature />
</Authorization>
```

### PBAC (Permission-Based Access Control)

More granular — access based on specific criteria like resource ownership:

```tsx
// Only the comment author can delete their comment
<Authorization policyCheck={canDeleteComment(currentUser, comment)}>
  <DeleteCommentButton />
</Authorization>
```

Use RBAC for broad role-based gating. Use PBAC when you need fine-grained permission checks.

## Security Checklist

- ✅ Store tokens in `HttpOnly` cookies, never `localStorage`
- ✅ Sanitize all user-generated content before rendering
- ✅ Validate all inputs server-side (client-side Zod validation is for UX, not security)
- ✅ Use HTTPS everywhere
- ✅ Implement API error interceptor that handles 401 (auto-redirect to login)
- ✅ Implement RBAC and/or PBAC for UI authorization
- ✅ Review [OWASP Client-Side Top 10](https://owasp.org/www-project-top-10-client-side-security-risks/)
- ✅ Always implement matching server-side authorization — client-side checks are UX, not security gates
