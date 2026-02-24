# 4. Project Standards & Tooling

## ESLint

- Base: `eslint-config-react-app` or custom flat config
- Key plugins: `import`, `check-file`, `jsx-a11y`, `react-hooks`
- Enforces `import/no-restricted-paths` for architectural boundaries
- Enforces `check-file/filename-naming-convention` for consistent file naming

## File Naming Convention: `kebab-case` Everywhere

```js
'check-file/filename-naming-convention': ['error', { '**/*.{ts,tsx}': 'KEBAB_CASE' },
  { ignoreMiddleExtensions: true }
],
'check-file/folder-naming-convention': ['error', { 'src/**/!(__tests__)': 'KEBAB_CASE' }],
```

Examples: `create-discussion.tsx`, `use-auth.ts`, `api-client.ts`

## Prettier

- Auto-format on save via IDE integration
- Config in `.prettierrc`
- If format on save fails → indicates a syntax error
- Integrates with ESLint via `eslint-plugin-prettier`

## TypeScript (`strict: true`)

- Prioritize updating type declarations first during refactors
- TypeScript catches build-time errors; Zod handles runtime validation
- Reference: [react-typescript-cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

## Husky + Git Hooks

```
.husky/pre-commit → runs: lint, type-check, format check
```

No faulty code gets committed. Validation runs before every commit.

## Absolute Imports with `@/*`

```json
// tsconfig.json
"compilerOptions": {
  "baseUrl": ".",
  "paths": { "@/*": ["./src/*"] }
}
```

Example: `import { Button } from '@/components/ui/button/button'` instead of `../../../components/ui/button/button`

Using `@/*` is preferred over multiple aliases (`@components`, `@hooks`) because:

- It's short enough to be practical
- It clearly differentiates from `node_modules` imports
- Single alias covers everything under `src/`

## Plop Code Generators

A `plopfile.cjs` with `generators/` provides scaffolding commands to create new feature modules with consistent structure automatically.
