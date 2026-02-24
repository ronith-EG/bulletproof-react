# 14. Key Packages & Cheatsheet

## Recommended Package Stack

| Category              | Package                | Purpose                                        |
| --------------------- | ---------------------- | ---------------------------------------------- |
| **Build**             | Vite                   | Fast dev server and bundler                    |
| **Language**          | TypeScript             | Type safety                                    |
| **Routing**           | react-router v7        | File-based + code-split routing                |
| **Data Fetching**     | @tanstack/react-query  | Server state, caching, mutations               |
| **API Client**        | axios                  | Single pre-configured HTTP instance            |
| **Auth State**        | react-query-auth       | User state wired to react-query                |
| **Validation**        | zod                    | Schema validation (forms + API types)          |
| **Forms**             | react-hook-form        | Performant form state management               |
| **Global State**      | zustand                | Lightweight client state (notifications, etc.) |
| **Styling**           | Tailwind CSS           | Zero-runtime utility CSS                       |
| **UI Headless**       | radix-ui               | Accessible unstyled primitives                 |
| **Unit Testing**      | vitest                 | Vite-native test runner                        |
| **Component Testing** | @testing-library/react | User-centric component tests                   |
| **E2E Testing**       | playwright             | Full browser automation                        |
| **API Mocking**       | msw                    | Service Worker HTTP interception               |
| **Mock DB**           | @mswjs/data            | In-memory relational mock database             |
| **Linting**           | eslint                 | Code quality + architectural enforcement       |
| **Formatting**        | prettier               | Consistent code style                          |
| **Git Hooks**         | husky                  | Pre-commit lint/type-check/format              |
| **Code Gen**          | plop                   | Feature module scaffolding                     |
| **Component Dev**     | storybook              | Isolated UI component development              |
| **Error Tracking**    | sentry                 | Production error monitoring                    |

## File Naming Quick Reference

All files use **kebab-case**: `create-discussion.tsx`, `api-client.ts`, `use-auth.ts`

## Import Path Quick Reference

Always use absolute imports: `@/components/ui/button/button` not `../../../components/ui/button/button`

## Architecture At A Glance

```
shared (components, hooks, lib, utils, types)
    ↓
features/ (self-contained vertical slices)
    ↓
app/ (routes compose features together)
```

## The 3-Part API Pattern At A Glance

```
1. Typed fetcher function    →  getDiscussions()
2. queryOptions factory      →  getDiscussionsQueryOptions()
3. React hook                →  useDiscussions()
```
