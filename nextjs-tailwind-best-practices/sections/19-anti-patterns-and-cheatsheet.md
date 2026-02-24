# 19. Common Anti-Patterns & Cheatsheet

## Anti-Patterns to Avoid

| Anti-Pattern                            | Why It's Bad                                        | Better Alternative                                     |
| --------------------------------------- | --------------------------------------------------- | ------------------------------------------------------ |
| `'use client'` on page-level components | Ships all JS to client, losing SSR benefits         | Push `'use client'` to leaf components                 |
| `useEffect` for data fetching           | Waterfalls, loading flicker, no SSR                 | Fetch in Server Components                             |
| Relying on middleware for auth          | CVE-2025-29927 bypass vulnerability                 | Use DAL pattern, verify in Server Components           |
| Huge `utils.ts` barrel file             | Hurts tree-shaking and code splitting               | Split by concern (`formatters.ts`, `validators.ts`)    |
| `@apply` for everything                 | Defeats utility-first, harder to maintain           | Use utility classes directly, extract components       |
| Arbitrary values `p-[17px]`             | Inconsistent design, not from design system         | Use theme-defined spacing values                       |
| Fetching in layout.tsx                  | Can cause waterfall; re-fetches on every navigation | Fetch in `page.tsx` or use parallel routes             |
| Global React Context for everything     | Unnecessary re-renders, poor performance            | URL state, server state, scoped context                |
| Not setting image dimensions            | Causes CLS (layout shift)                           | Always set `width`/`height` or use `fill` with `sizes` |
| Ignoring TypeScript errors              | Runtime bugs, maintenance nightmares                | Fix all errors, enable `strict: true`                  |

## Quick Reference: Command Cheatsheet

```bash
# Create new Next.js project
npx -y create-next-app@latest ./ --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"

# Development
npm run dev                    # Start dev server (Turbopack in v15)
npm run build                  # Production build
npm run start                  # Start production server
npm run lint                   # Run ESLint

# Useful packages
npm i clsx tailwind-merge      # cn() utility
npm i zod                      # Schema validation
npm i @t3-oss/env-nextjs       # Env var validation
npm i next-themes              # Dark mode support
npm i lucide-react             # Icons

# Dev dependencies
npm i -D prettier prettier-plugin-tailwindcss  # Class sorting
npm i -D @next/bundle-analyzer                 # Bundle analysis
npm i -D vitest @testing-library/react         # Testing
npm i -D playwright                            # E2E testing
```
