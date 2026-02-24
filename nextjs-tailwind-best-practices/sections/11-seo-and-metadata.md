# 11. SEO & Metadata

## Metadata API

```tsx
// app/layout.tsx — Static metadata
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL("https://example.com"),
  title: { default: "My App", template: "%s | My App" },
  description: "A comprehensive description.",
  openGraph: { type: "website", locale: "en_US", images: ["/og-image.jpg"] },
  twitter: { card: "summary_large_image" },
  robots: { index: true, follow: true },
};

// app/blog/[slug]/page.tsx — Dynamic metadata
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug);
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: { title: post.title, images: [post.coverImage] },
  };
}
```

## SEO Checklist

- ✅ Unique `<title>` and `<meta description>` per page
- ✅ Proper heading hierarchy (`h1` → `h2` → `h3`)
- ✅ `alt` text on all images
- ✅ Semantic HTML (`<article>`, `<nav>`, `<main>`, `<section>`, `<aside>`)
- ✅ `sitemap.xml` via `app/sitemap.ts`
- ✅ `robots.txt` via `app/robots.ts`
- ✅ Canonical URLs
- ✅ Structured data (JSON-LD)
- ✅ Open Graph & Twitter Card meta tags
