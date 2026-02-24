# 8. Responsive & Adaptive Design

## Best Practices

- **Mobile-first approach**: Start with mobile styles, add complexity with `sm:`, `md:`, `lg:`, `xl:`.
- **Use logical breakpoints** matching your content, not specific devices.
- **Container queries** (`@container`) for component-level responsiveness when available.
- **Fluid typography**: Use `clamp()` or Tailwind's responsive text utilities.
- **Test on real devices** — emulators don't catch all touch/viewport issues.
- **Avoid fixed dimensions** — use `max-w-`, `min-h-`, percentages, and flex/grid for fluid layouts.

```tsx
// ✅ Good: Mobile-first responsive layout
<div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
  {items.map((item) => (
    <Card key={item.id} {...item} />
  ))}
</div>
```
