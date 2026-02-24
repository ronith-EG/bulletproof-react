# 7. Tailwind CSS v4 Specifics

Tailwind v4 (released January 2025) introduces a new architecture:

- **CSS-first configuration** using `@theme` directive instead of `tailwind.config.js`:

  ```css
  @import "tailwindcss";

  @theme {
    --color-primary-500: #3b82f6;
    --color-primary-600: #2563eb;
    --font-family-sans: "Inter", system-ui, sans-serif;
    --radius-default: 0.5rem;
  }
  ```

- **Automatic content detection** — no need to configure `content` paths.
- **Lightning CSS integration** — handles `@import`, vendor prefixes, and nesting natively.
- **Oxide Engine** — Rust-powered, up to 5x faster full builds, 100x faster incremental builds.
- **Native cascade layers** for better specificity management.
- **`color-mix()` support** for dynamic color manipulation.
- **Smaller CSS output** — 15–25% smaller bundles automatically.
