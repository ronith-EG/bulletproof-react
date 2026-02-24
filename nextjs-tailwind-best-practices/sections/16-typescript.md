# 16. TypeScript Best Practices

- **Enable `strict: true`** in `tsconfig.json`.
- **Use `next.config.ts`** (TypeScript config) instead of `.js`.
- **Type page props** properly:
  ```tsx
  type PageProps = {
    params: Promise<{ slug: string }>; // Next.js 15+
    searchParams: Promise<{ q?: string }>; // Next.js 15+
  };
  ```
- **Use Zod for runtime validation** — TypeScript types are compile-time only.
- **Prefer interfaces for component props**, `type` for unions and utility types.
- **Use `satisfies`** operator for type-safe configuration objects.
- **Avoid `any`** — use `unknown` and narrow types with type guards.
- **Use absolute imports** with `@/` path alias (default in Next.js).
