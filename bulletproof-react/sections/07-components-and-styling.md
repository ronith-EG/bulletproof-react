# 7. Components & Styling

## Component Best Practices

### 1. Colocate

Keep components, functions, styles, and state as close as possible to where they are used. Improves readability and prevents unnecessary re-renders.

### 2. No Nested Render Functions

```javascript
// ❌ Bad: gets out of control quickly
function Component() {
  function renderItems() {
    return <ul>...</ul>;
  }
  return <div>{renderItems()}</div>;
}

// ✅ Good: extract into named components
function Items() {
  return <ul>...</ul>;
}
function Component() {
  return (
    <div>
      <Items />
    </div>
  );
}
```

### 3. Stay Consistent

Use consistent naming (PascalCase for components), consistent patterns. Enforce with linters and formatters.

### 4. Limit Props

If a component accepts too many props, consider splitting it or using the composition pattern via `children` or slots.

### 5. Wrap 3rd Party Components

Wrap libraries (e.g., `<Link>` from react-router) in your own thin wrapper. If the underlying library changes, only the wrapper needs updating.

### 6. Abstract into a UI Library

Shared primitive components (`Button`, `Input`, `Dialog`) live in `src/components/ui/`. Identify repetitions before creating abstractions — avoid premature abstractions.

## Component Libraries

### Fully Featured (pre-styled)

- **Chakra UI** — fast prototyping, great DX, accessible
- **Ant Design** — ideal for admin dashboards
- **MUI** — most popular, Material Design or headless
- **Mantine** — modern, many components + hooks

### Headless (unstyled, bring your own styling)

- **Radix UI** — highly accessible, great primitives
- **Headless UI** — from Tailwind Labs
- **react-aria** — from Adobe, exceptional a11y
- **Ark UI** — newer, flexible
- **Reakit** — lightweight

### Copy-paste (code you own, not a package)

- **ShadCN UI** — Radix + Tailwind, installed as source code
- **Park UI** — Ark UI + Panda CSS

## Styling Solutions

| Zero-Runtime (preferred for RSC/SSR) | Runtime             |
| ------------------------------------ | ------------------- |
| **Tailwind CSS** ✅                  | `styled-components` |
| `vanilla-extract`                    | `emotion`           |
| `Panda CSS`                          | CSS-in-JS           |
| CSS Modules                          |                     |

> For React Server Components, you **must** use zero-runtime styling solutions.
> For apps with frequent re-renders, prefer zero-runtime to avoid runtime style computation overhead.

## Storybook

Every shared UI component should have a `.stories.tsx` file:

- Develop components in isolation
- Serves as a living catalogue of all UI components
- Great for component discoverability and design review
