# 9. Performance Optimization

## Next.js Performance

- **Use `next/image`** — automatic optimization, lazy loading, responsive sizes, format conversion (WebP/AVIF).
  ```tsx
  import Image from "next/image";
  <Image
    src="/hero.jpg"
    alt="Hero"
    width={1200}
    height={600}
    priority
    sizes="100vw"
  />;
  ```
- **Use `next/font`** — automatic self-hosting, zero layout shift.
  ```tsx
  import { Inter } from "next/font/google";
  const inter = Inter({ subsets: ["latin"], display: "swap" });
  ```
- **Use `next/script`** for third-party scripts with `strategy` prop (`afterInteractive`, `lazyOnload`, `worker`).
- **Implement `loading.tsx`** for instant perceived performance with streaming.
- **Partial Prerendering (PPR)** — use stable PPR to mix static shells with dynamic streaming content.
- **Use dynamic imports `next/dynamic`** for heavy client components to reduce initial bundle.
  ```tsx
  const HeavyEditor = dynamic(() => import("@/components/Editor"), {
    loading: () => <EditorSkeleton />,
    ssr: false,
  });
  ```
- **Analyze bundles** with `@next/bundle-analyzer` — identify and eliminate large client-side dependencies.
- **Use `React.memo()`, `useMemo()`, `useCallback()`** judiciously — only when profiling shows re-render issues.

## Tailwind Performance

- **Purge unused CSS** in production (automatic with JIT / v4 Oxide engine).
- **Minimize custom CSS** — prefer utility classes over custom stylesheets.
- **Use CSS minification** — `cssnano` in build pipeline.
- **Limit custom design tokens** — only define colors/spacing you actually use.

## Core Web Vitals Checklist

| Metric | Target  | Key Strategy                                           |
| ------ | ------- | ------------------------------------------------------ |
| LCP    | < 2.5s  | Optimize images, use `priority` on hero image, SSR/SSG |
| INP    | < 200ms | Minimize client JS, use Server Components              |
| CLS    | < 0.1   | Set explicit image dimensions, use `next/font`         |
