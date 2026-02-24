# 18. Code Quality & Conventions

## ESLint & Prettier

- Use `next lint` with `eslint-config-next` (includes accessibility and React rules).
- Add `prettier-plugin-tailwindcss` for automatic class sorting.
- Enable `eslint-plugin-jsx-a11y` for accessibility linting.

## Naming Conventions

| Entity         | Convention       | Example                  |
| -------------- | ---------------- | ------------------------ |
| Components     | PascalCase       | `UserProfile.tsx`        |
| Hooks          | camelCase, `use` | `useAuth.ts`             |
| Utilities      | camelCase        | `formatDate.ts`          |
| Server Actions | camelCase, verb  | `createUser.ts`          |
| Constants      | UPPER_SNAKE_CASE | `MAX_FILE_SIZE`          |
| CSS variables  | kebab-case       | `--color-primary`        |
| Route files    | lowercase        | `page.tsx`, `layout.tsx` |

## Git Conventions

- Use conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`.
- Keep PRs small and focused — one feature/fix per PR.
- Use `.gitignore` for: `.next/`, `node_modules/`, `.env.local`, `*.tsbuildinfo`.
