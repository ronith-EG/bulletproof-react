# 11. Testing Strategy

## Philosophy

> "Write tests. Not too many. Mostly integration." — Kent C. Dodds

Focus on **integration tests** (how features work together) over unit tests (individual components in isolation). Passing unit tests doesn't guarantee features work together correctly.

## Test Types

| Type            | Tool                           | Focus                                                           | Priority |
| --------------- | ------------------------------ | --------------------------------------------------------------- | -------- |
| **Unit**        | Vitest + Testing Library       | Shared utils, pure logic, complex single components             | Medium   |
| **Integration** | Vitest + Testing Library + MSW | Full feature flows (render a route, fill a form, assert result) | **High** |
| **E2E**         | Playwright                     | Critical user journeys through the real browser                 | High     |

## Recommended Tooling

### Vitest

- Vite-native test runner, similar API to Jest
- Fast, modern, highly customizable
- Works seamlessly with the Vite build setup

### Testing Library

- Tests the app the way a real user uses it
- Focuses on rendered output, not implementation details:
  - ❌ `expect(component.state.isOpen).toBe(true)`
  - ✅ `expect(screen.getByRole('dialog')).toBeVisible()`

### Playwright

- E2E testing with real browsers
- **Browser mode** — visual debugging during development (run locally)
- **Headless mode** — fast execution in CI/CD pipelines

### MSW (Mock Service Worker) — The Key Ingredient

MSW intercepts HTTP requests at the service worker level, providing a **realistic mock backend**:

```ts
// src/testing/mocks/handlers/auth.ts
http.post("/api/auth/login", async ({ request }) => {
  const body = await request.json();
  const user = db.user.findFirst({
    where: { email: { equals: body.email } },
  });
  if (!user)
    return HttpResponse.json(
      { message: "Invalid credentials" },
      { status: 401 },
    );
  return HttpResponse.json({ user, jwt: "fake-token" });
});
```

Uses `@mswjs/data` for an **in-memory relational mock database** (`src/testing/mocks/db.ts`).

**Benefits:**

- Prototype APIs before the backend exists
- Tests make real HTTP calls (no fetch/axios mocking)
- Same handlers work in: browser dev mode, unit tests, and integration tests
- Business logic of the mocked API lives in the handlers

## Test File Locations

- Unit tests: `src/components/ui/**/__tests__/*.test.tsx`
- Integration tests: `src/app/routes/**/__tests__/*.test.tsx`
- E2E tests: `e2e/tests/*.spec.ts`

Tests are colocated with the code they test via `__tests__/` folders.
