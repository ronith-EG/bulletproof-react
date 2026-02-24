# 17. Deployment & DevOps

## Environment Variables

- Use `.env.local` for local development (gitignored).
- Use `.env.example` as a template (committed, no secrets).
- Validate env vars at build time with `@t3-oss/env-nextjs` or Zod.
- Never use `NEXT_PUBLIC_` for secrets.

## Deployment Checklist

- ✅ Run `next build` successfully with zero errors
- ✅ Verify all environment variables are set
- ✅ Enable gzip/brotli compression
- ✅ Configure CDN caching headers
- ✅ Set up error monitoring (Sentry, etc.)
- ✅ Enable ISR/revalidation for dynamic content
- ✅ Configure `next.config.js` security headers
- ✅ Test with Lighthouse — aim for 90+ on all metrics
- ✅ Set up CI/CD with linting, type-checking, and tests

## `next.config.js` Essentials

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    formats: ["image/avif", "image/webp"],
    remotePatterns: [{ protocol: "https", hostname: "cdn.example.com" }],
  },
  experimental: {
    ppr: true, // Partial Prerendering
    typedRoutes: true, // Type-safe route links
  },
  logging: { fetches: { fullUrl: true } }, // Debug fetch calls
};
```
