# 12. Accessibility (a11y)

- **Semantic HTML** — use correct elements (`<button>`, `<a>`, `<nav>`, `<main>`, `<form>`).
- **ARIA attributes** — use when semantic HTML isn't sufficient. Prefer native semantics.
- **Keyboard navigation** — all interactive elements must be focusable and operable via keyboard.
- **Focus management** — use `focus-visible:` ring styles in Tailwind. Ensure custom modals trap focus.
- **Color contrast** — minimum 4.5:1 for normal text, 3:1 for large text (WCAG AA).
- **Screen reader text** — use `sr-only` class for visually hidden but screen-reader-accessible content.
- **Form labels** — every input must have an associated `<label>` or `aria-label`.
- **Error announcements** — use `aria-live="polite"` for dynamic error messages.
- **Skip navigation link** — provide a "Skip to content" link at the top of the page.

```tsx
// ✅ Good: Accessible icon button
<button aria-label="Close dialog" className="rounded-md p-2 hover:bg-gray-100 focus-visible:ring-2">
  <XIcon className="h-5 w-5" aria-hidden="true" />
</button>

// ✅ Good: Screen-reader-only text
<span className="sr-only">Open navigation menu</span>
```
