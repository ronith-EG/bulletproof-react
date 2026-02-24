# 12. Performance

## Code Splitting

- Split at the **route level** — each page is its own chunk via `lazy()` imports
- Only essential code loads initially; additional parts are fetched lazily
- Avoid excessive splitting — too many tiny requests can hurt performance
- Focus on strategic splitting of critical/heavy parts

## Component & State Optimizations

### Split State

Don't put everything in a single state — it triggers unnecessary re-renders. Split global state into multiple stores by usage.

### Localize State

Keep state as close as possible to where it's used. This prevents re-rendering components that don't depend on the updated state.

### State Initializer Function

```javascript
// ❌ Expensive function runs on every re-render
const [state, setState] = useState(myExpensiveFn());

// ✅ Expensive function runs only once
const [state, setState] = useState(() => myExpensiveFn());
```

### Atomic State Libraries

For apps tracking many elements at once, consider libraries with atomic updates like [Jotai](https://jotai.pmnd.rs/).

### React Context Wisely

- Good for low-velocity data: themes, user data, small local state
- For medium/high-velocity data: use `use-context-selector` or switch to Zustand/Jotai (which have built-in selectors)
- Don't rush to Context — try lifting state up or proper component composition first

## The `children` Pattern — The Most Basic Optimization

The `children` prop eliminates unnecessary re-renders. JSX passed as `children` is an isolated VDOM structure that cannot be re-rendered by its parent:

```javascript
// ❌ PureComponent re-renders whenever count changes
const Counter = () => {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>{count}</button>
      <PureComponent /> {/* re-renders! */}
    </div>
  );
};

// ✅ PureComponent does NOT re-render when count changes
const App = () => (
  <Counter>
    <PureComponent />
  </Counter>
);

const Counter = ({ children }) => {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>{count}</button>
      {children} {/* won't re-render */}
    </div>
  );
};
```

## Zero-Runtime Styling

For apps with frequent updates, switch from runtime CSS-in-JS (`emotion`, `styled-components`) to zero-runtime solutions:

- **Tailwind CSS**
- **vanilla-extract**
- **CSS Modules**

These generate styles at build time, avoiding runtime style computation.

## Image Optimizations

- **Lazy load** images not in the viewport (`loading="lazy"`)
- Use modern formats like **WEBP** for faster loading
- Use `srcset` to serve optimal image sizes per device

## Data Prefetching

Prefetch data in route loaders before navigation:

```ts
export const clientLoader = (queryClient: QueryClient) => async () => {
  await queryClient.prefetchQuery(getDiscussionsQueryOptions());
};
```

This pre-populates the TanStack Query cache so data is available instantly when the page renders.

## Web Vitals

Monitor with **Lighthouse** and **PageSpeed Insights**. Google uses Web Vitals for indexing — keep scores high.
