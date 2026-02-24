# 15. Testing

## Testing Pyramid

1. **Unit tests** (Vitest/Jest) — utility functions, validators, transformations.
2. **Component tests** (React Testing Library) — component rendering and interactions.
3. **Integration tests** (Playwright/Cypress) — user flows, form submissions.
4. **E2E tests** (Playwright) — critical user journeys across pages.

## Best Practices

- **Test behavior, not implementation** — assert what users see and do, not internal component state.
- **Use `data-testid`** attributes for test selectors to decouple from styling.
- **Test Server Components** by testing the rendered output (integration-style).
- **Test Server Actions** with unit tests — mock database calls, assert validation errors.
- **Test accessibility** — use `axe-core` integration in your test suite.
- **Snapshot tests** — use sparingly, only for critical UI that must not change unexpectedly.
