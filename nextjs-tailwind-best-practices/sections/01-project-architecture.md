# 1. Project Architecture & Structure

## Directory Layout (App Router)

```
src/
├── app/                    # App Router — routes, layouts, pages
│   ├── (marketing)/        # Route group (no URL impact)
│   │   ├── page.tsx
│   │   └── layout.tsx
│   ├── (dashboard)/
│   │   ├── settings/
│   │   │   └── page.tsx
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── api/                # API Route Handlers
│   │   └── webhooks/
│   │       └── route.ts
│   ├── layout.tsx          # Root layout
│   ├── loading.tsx         # Global loading UI
│   ├── error.tsx           # Global error boundary
│   ├── not-found.tsx       # 404 page
│   └── globals.css         # Tailwind entry + global styles
├── components/
│   ├── ui/                 # Generic, reusable UI primitives
│   ├── forms/              # Form-specific components
│   └── layouts/            # Layout-specific components
├── features/               # Feature-based modules
│   ├── auth/
│   │   ├── components/
│   │   ├── actions/        # Server Actions
│   │   ├── hooks/
│   │   ├── lib/            # Feature-specific utils
│   │   └── types/
│   └── products/
├── lib/                    # Shared utilities & configs
│   ├── db.ts               # Database client
│   ├── auth.ts             # Auth helpers
│   ├── validators.ts       # Zod schemas
│   └── constants.ts
├── data/                   # Data Access Layer (DAL)
│   ├── user.ts
│   └── product.ts
├── hooks/                  # Shared custom hooks
├── types/                  # Global TypeScript types
├── middleware.ts            # Next.js middleware
└── tailwind.config.ts       # Tailwind configuration (v3) or CSS @theme (v4)
```

## Key Principles

- **Feature-based organization**: Group related components, actions, hooks, and types by feature domain, not by file type.
- **Co-location**: Keep files close to where they are used. Route-specific components can live alongside their `page.tsx`.
- **Barrel exports**: Use `index.ts` files sparingly — only for public API surfaces of feature modules. Excessive barrels hurt tree-shaking.
- **Separation of concerns**: Keep server logic (actions, data access) separate from UI components.
- **Data Access Layer (DAL)**: Centralize all database/API queries in a `data/` directory. Every data-fetching function should verify auth before returning data.
