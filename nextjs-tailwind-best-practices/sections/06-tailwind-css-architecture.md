# 6. Tailwind CSS Architecture

## Design System Setup

- **Define a complete theme** in `tailwind.config.ts` (v3) or `@theme` in CSS (v4) — colors, spacing, typography, breakpoints, shadows, border-radius.
- **Use semantic color names**: `primary`, `secondary`, `accent`, `destructive`, `muted` instead of raw Tailwind color names.
- **Extend, don't override**: Use `extend` in your theme config to add values without removing defaults.

```ts
// tailwind.config.ts (v3)
export default {
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#eff6ff",
          500: "#3b82f6",
          600: "#2563eb",
          700: "#1d4ed8",
          900: "#1e3a5f",
        },
        destructive: { DEFAULT: "#ef4444", foreground: "#ffffff" },
      },
      fontFamily: {
        sans: ["Inter", "system-ui", "sans-serif"],
        mono: ["JetBrains Mono", "monospace"],
      },
      borderRadius: {
        DEFAULT: "0.5rem",
      },
      animation: {
        "fade-in": "fadeIn 0.3s ease-in-out",
        "slide-up": "slideUp 0.4s ease-out",
      },
    },
  },
};
```

## Class Organization (Consistent Ordering)

Follow a consistent order for Tailwind classes:

1. **Layout** — `flex`, `grid`, `block`, `inline`, `hidden`
2. **Position** — `relative`, `absolute`, `fixed`, `sticky`
3. **Sizing** — `w-`, `h-`, `min-w-`, `max-w-`
4. **Spacing** — `m-`, `p-`, `gap-`
5. **Typography** — `text-`, `font-`, `leading-`, `tracking-`
6. **Backgrounds** — `bg-`, `gradient-`
7. **Borders** — `border-`, `rounded-`
8. **Effects** — `shadow-`, `opacity-`, `blur-`
9. **Transitions** — `transition-`, `duration-`, `ease-`
10. **Interactivity** — `cursor-`, `select-`
11. **States** — `hover:`, `focus:`, `active:`, `disabled:`
12. **Responsive** — `sm:`, `md:`, `lg:`, `xl:`

> **Use `prettier-plugin-tailwindcss`** to auto-sort classes.

## Component Abstraction with `cn()` Utility

```ts
// lib/utils.ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

```tsx
// ✅ Good: Reusable component with variant support
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "primary" | "secondary" | "destructive" | "ghost";
  size?: "sm" | "md" | "lg";
}

export function Button({
  variant = "primary",
  size = "md",
  className,
  ...props
}: ButtonProps) {
  return (
    <button
      className={cn(
        "inline-flex items-center justify-center rounded-md font-medium transition-colors",
        "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2",
        "disabled:pointer-events-none disabled:opacity-50",
        {
          "bg-primary-600 text-white hover:bg-primary-700":
            variant === "primary",
          "bg-gray-100 text-gray-900 hover:bg-gray-200":
            variant === "secondary",
          "bg-destructive text-white hover:bg-red-600":
            variant === "destructive",
          "hover:bg-gray-100": variant === "ghost",
        },
        {
          "h-8 px-3 text-sm": size === "sm",
          "h-10 px-4 text-sm": size === "md",
          "h-12 px-6 text-base": size === "lg",
        },
        className,
      )}
      {...props}
    />
  );
}
```

## Tailwind Anti-Patterns

- ❌ **Don't use `@apply` excessively** — it defeats the purpose of utility-first CSS. Reserve it for base-layer resets or third-party component overrides.
- ❌ **Don't create one-off magic numbers** — use theme values (`p-4` not `p-[17px]`).
- ❌ **Don't duplicate class strings** — extract components instead of copying long class lists.
- ❌ **Don't use `!important` (`!`)** — fix specificity issues at the architecture level.
