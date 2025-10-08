# React.js Interview Q&A (100) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Core Concepts

Q1. What is React?
Answer:
- A JavaScript library for building UIs using a declarative, component-driven model and a virtual DOM for efficient updates.

---

Q2. What is JSX and why use it?
Answer:
- JSX is a syntax extension that lets you write HTML-like code in JS. It compiles to `React.createElement` calls, improving readability and tooling.

---

Q3. What are components (function vs class)?
Answer:
- Function components are plain functions returning JSX; class components extend `React.Component`. Hooks made function components the default choice.

---

Q4. What are props vs state?
Answer:
- Props are external and immutable inputs. State is internal, mutable data managed by a component.

---

Q5. One-way data flow—what does it mean?
Answer:
- Data flows from parent to child via props. Children notify changes via callbacks to update parent state.

---

Q6. What is the virtual DOM?
Answer:
- An in-memory tree representation used to compute minimal DOM mutations efficiently (reconciliation).

---

Q7. Keys in lists—why important?
Answer:
- Keys help React identify items between renders to apply minimal reordering. Use stable, unique IDs; avoid index as key when items can reorder/remove.

---

Q8. Controlled vs uncontrolled components?
Answer:
- Controlled: form value from state and updated via onChange.
- Uncontrolled: DOM holds value; access via refs.

```jsx
// Controlled
<input value={name} onChange={e => setName(e.target.value)} />

// Uncontrolled
<input ref={ref} defaultValue="hi" />
```

---

Q9. What is reconciliation?
Answer:
- React’s diffing algorithm comparing previous and next virtual DOM trees to compute DOM mutations.

---

Q10. When would you avoid lifting state up?
Answer:
- If it causes prop-drilling or performance issues; consider context, co-locating state, or state libraries.

---

## Hooks Fundamentals

Q11. What is a Hook?
Answer:
- A function that lets function components tap into React features (state, lifecycle, context) without classes.

---

Q12. `useState` usage and pitfalls?
Answer:
- Holds local state; updates are async and batched. Use functional updates when based on previous state.

```jsx
const [count, setCount] = useState(0);
setCount(c => c + 1);
```

---

Q13. `useEffect` vs `useLayoutEffect`?
Answer:
- `useEffect`: after paint, non-blocking.
- `useLayoutEffect`: before paint; blocks paint—use for measurements/sync DOM reads-writes.

---

Q14. Dependencies array in `useEffect`?
Answer:
- Controls when effect re-runs. Include all reactive values used in the effect (except state setters). Use ESLint plugin to help.

---

Q15. Cleanup in effects?
Answer:
- Return a function to clean up subscriptions/timeouts etc.

```jsx
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, []);
```

---

Q16. `useRef`—what for?
Answer:
- Mutable container whose `.current` persists across renders, commonly for DOM nodes or instance vars without causing re-renders.

---

Q17. `useMemo` vs `useCallback`?
Answer:
- `useMemo(fn, deps)` memoizes computed value.
- `useCallback(fn, deps)` memoizes function identity.
Use to avoid expensive recalculations or needless re-renders.

---

Q18. `useContext`—when to use?
Answer:
- Share data across tree without prop drilling (theme, auth, config). Beware of re-render scope; consider context splitting/selectors.

---

Q19. Rules of Hooks?
Answer:
- Call hooks at top level of React functions only; never in loops/conditions; only in React components or custom hooks.

---

Q20. Custom hooks—why?
Answer:
- Extract reusable stateful logic (e.g., `useFetch`, `useToggle`) decoupled from UI.

---

## Rendering & Performance

Q21. How does React batching work?
Answer:
- React batches multiple state updates within the same event loop tick into a single render to improve performance.

---

Q22. What causes re-renders?
Answer:
- State/props/context changes; parent re-renders; keys change. Avoid unnecessary changes to props/function identities.

---

Q23. How to prevent unnecessary renders?
Answer:
- `React.memo` for pure components, `useMemo`/`useCallback`, context selectors, stable keys, and avoiding inline objects/functions when hot paths.

---

Q24. What does `React.memo` do?
Answer:
- Memoizes component result; shallow-compares props. Provide a custom comparator for deep checks when necessary.

---

Q25. Why is index as key problematic?
Answer:
- Reordering/removal breaks identity, causing incorrect state association and animations.

---

Q26. What is hydration?
Answer:
- Attaching event listeners to server-rendered HTML on client; React reuses existing DOM structure.

---

Q27. Suspense—what is it?
Answer:
- A mechanism to declaratively wait for async data (or code-split chunks) and show a fallback. Pairs with React.lazy or data libraries.

---

Q28. React.lazy vs dynamic import?
Answer:
- `React.lazy` wraps dynamic import to render a component when chunk loads. Needs `<Suspense fallback={...}>`.

```jsx
const Chart = React.lazy(() => import('./Chart'));
```

---

Q29. What is concurrent rendering?
Answer:
- React can interrupt and resume rendering, prioritizing urgent updates (like user input). Exposed via features like transitions.

---

Q30. How do transitions help?
Answer:
- `startTransition` / `useTransition` mark non-urgent updates to keep UI responsive.

```jsx
const [isPending, startTransition] = useTransition();
startTransition(() => setFilter(q));
```

---

## Data Flow & State Management

Q31. When to use Context vs Redux/Zustand/Recoil?
Answer:
- Context for low-frequency global read-only or small mutable state. For complex, cross-cutting, high-frequency updates, use a state library.

---

Q32. Prop drilling—how to manage?
Answer:
- Use context, composition patterns, or state libraries. Avoid plumbing props many levels down.

---

Q33. Derived state—when to compute vs store?
Answer:
- Prefer computing from source of truth to avoid inconsistencies; memoize if expensive.

---

Q34. What is lifting state up?
Answer:
- Move shared state to the closest common ancestor to synchronize sibling components.

---

Q35. Patterns to sync URL ↔ state?
Answer:
- Routers, `useSearchParams`, or libraries to serialize state to the URL for shareability and deep links.

---

Q36. Form management options?
Answer:
- Controlled components, uncontrolled with refs, or libraries (React Hook Form, Formik) for performance/validation.

---

Q37. Why React Hook Form is fast?
Answer:
- Uncontrolled inputs + refs; registers inputs and updates minimal parts avoiding full re-render.

---

Q38. When to split components?
Answer:
- When responsibilities diverge, props grow, or rerender boundaries needed. Smaller testable units and performance wins.

---

Q39. Error boundaries—what/why?
Answer:
- Class components implementing `componentDidCatch`/`getDerivedStateFromError` to catch rendering errors in subtree and show fallback UI.

---

Q40. How to create an error boundary?
Answer:
```jsx
class Boundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(err, info) { /* log */ }
  render(){ return this.state.hasError ? <h1>Oops</h1> : this.props.children; }
}
```

---

## Lifecycle (Class vs Hooks)

Q41. Map class lifecycle to hooks?
Answer:
- `componentDidMount` → `useEffect(..., [])`
- `componentDidUpdate` → `useEffect` with deps
- `componentWillUnmount` → effect cleanup
- `shouldComponentUpdate` → `React.memo`/`useMemo`/`useCallback`

---

Q42. Why was `componentWillMount` deprecated?
Answer:
- It caused side-effects during render and had ordering issues with async rendering.

---

Q43. Where to fetch data?
Answer:
- In effects or route loaders (in frameworks). Avoid fetching directly in render.

---

Q44. How to avoid double effects in Strict Mode?
Answer:
- Effects may run twice in dev to surface bugs; ensure idempotent effects and proper cleanup.

---

Q45. What is the pitfall of missing deps in `useEffect`?
Answer:
- Stale closures or inconsistent behavior. Always list dependencies or restructure logic.

---

## Routing

Q46. Client-side routing basics?
Answer:
- Uses History API to render different components for URLs without full page reloads.

---

Q47. React Router `Link` vs `a`?
Answer:
- `Link` prevents full reload and uses history; `a` triggers navigation and reload by default.

---

Q48. URL params and search params?
Answer:
- `useParams()` for dynamic segments; `useSearchParams()` for query string.

---

Q49. Code-splitting per route?
Answer:
- Lazy load route components with `React.lazy` and Suspense.

---

Q50. Protected routes pattern?
Answer:
- Wrap routes with an auth check component; redirect if unauthenticated.

---

## Styling

Q51. Styling options in React?
Answer:
- CSS/SASS, CSS Modules, CSS-in-JS (styled-components, emotion), Tailwind, inline styles.

---

Q52. CSS Modules—benefit?
Answer:
- Scoped class names avoid collisions; tooling-friendly.

---

Q53. Inline styles drawbacks?
Answer:
- No pseudo-classes/media queries; limited features; prefer CSS or CSS-in-JS.

---

Q54. Conditional class names?
Answer:
```jsx
<div className={isActive ? 'btn active' : 'btn'} />
```

---

Q55. Theming with context?
Answer:
- Provide theme object via context; re-render consumers on change.

---

## Testing React

Q56. What to test with React Testing Library?
Answer:
- Test behavior and user-visible output; avoid implementation details; use `screen` queries and user events.

---

Q57. Snapshot tests—caveats?
Answer:
- Risk of brittle tests; use for stable UIs; prefer behavior tests.

---

Q58. Mocking fetch/axios?
Answer:
- Use MSW (Mock Service Worker) to intercept network at the browser/fetch level.

---

Q59. Testing effects and async UI?
Answer:
- Use `await findBy...`, `waitFor`, and `userEvent` to model real interactions.

---

Q60. Test memoized components?
Answer:
- Focus on inputs/outputs; ensure memoization doesn’t hide regressions; test with prop changes.

---

## SSR / SSG / Frameworks

Q61. SSR vs SSG vs CSR?
Answer:
- SSR renders per request on server; SSG pre-builds pages; CSR renders on client.

---

Q62. Hydration mismatch—what is it?
Answer:
- Server and client render different markup leading to warnings; ensure deterministic rendering.

---

Q63. Why code-splitting helps TTI?
Answer:
- Ships only necessary JS; reduces initial bundle and improves time-to-interactive.

---

Q64. Edge rendering (high-level)?
Answer:
- Rendering close to users (CDN/edge runtimes) to reduce latency; constrained APIs.

---

Q65. SEO considerations with React?
Answer:
- CSR apps need SSR/SSG or prerendering for crawlers; metadata via head tags.

---

## Advanced Hooks & Patterns

Q66. How to share state between tabs?
Answer:
- `localStorage` events / BroadcastChannel / Service worker messaging.

---

Q67. `useImperativeHandle`—when?
Answer:
- Expose imperative methods from forwarded refs, e.g., focus or scrollTo.

```jsx
const Fancy = React.forwardRef((props, ref) => {
  useImperativeHandle(ref, () => ({ focus: () => inputRef.current.focus() }));
  const inputRef = useRef();
  return <input ref={inputRef} />;
});
```

---

Q68. `useReducer`—when preferable?
Answer:
- For complex state transitions or when dispatching actions improves clarity.

---

Q69. Optimizing large lists?
Answer:
- Windowing/virtualization (react-window, react-virtual), stable keys, memoized rows.

---

Q70. Avoiding stale closures?
Answer:
- Include all deps, or use refs to hold mutable values, or functional updates for state.

---

Q71. Pattern: Render props vs HOCs vs hooks?
Answer:
- Hooks supersede many HOC/render-props cases; still useful for library APIs or cross-cutting concerns.

---

Q72. Form performance pitfalls?
Answer:
- Re-render on each keystroke in controlled forms; use uncontrolled inputs or libraries to minimize renders.

---

Q73. Context performance optimization?
Answer:
- Split contexts, memoize provider values, use selectors (e.g., `use-context-selector`).

---

Q74. Suspense for data—status?
Answer:
- Libraries (Relay, React Query) integrate with Suspense. Native data Suspense is evolving—use supported integrations.

---

Q75. Image optimization patterns?
Answer:
- Lazy loading, responsive `srcset/sizes`, decoding hints, preloading hero images.

---

## TypeScript + React

Q76. Typing props and state?
Answer:
```tsx
type Props = { title: string; onClick?: () => void };
function Button({ title, onClick }: Props){ ... }
```

---

Q77. Typing `useRef`?
Answer:
```tsx
const inputRef = useRef<HTMLInputElement | null>(null);
```

---

Q78. Typing events?
Answer:
```tsx
const onChange = (e: React.ChangeEvent<HTMLInputElement>) => { ... };
```

---

Q79. Typing `useReducer` actions?
Answer:
```tsx
type Action = { type: 'inc' } | { type: 'set'; value: number };
function reducer(s:number, a:Action){ ... }
```

---

Q80. Generics with components?
Answer:
```tsx
function List<T>({ items, render }: { items: T[]; render: (x: T) => React.ReactNode }){ ... }
```

---

## Real-World Patterns

Q81. How to cancel async work on unmount?
Answer:
- Use AbortController, or track a `mounted` ref and ignore late results.

---

Q82. Handling race conditions in effects?
Answer:
- Increment a seq id/ref; only apply latest response; or cancel previous fetch via abort.

---

Q83. Feature flags in React?
Answer:
- Context/provider or config; render branches based on flags; consider remote flags with caching.

---

Q84. Accessiblity essentials?
Answer:
- Semantic HTML, ARIA where needed, focus management, keyboard navigation, color contrast.

---

Q85. Error reporting in prod?
Answer:
- Error boundaries + logging to services (Sentry, etc.); capture component stack.

---

Q86. Internationalization (i18n)?
Answer:
- Libraries like `react-intl` or `i18next`, ICU messages, locale data loading per route.

---

Q87. Persisting state between navigations?
Answer:
- URL, storage, or state library with persistence middleware.

---

Q88. Optimistic UI updates?
Answer:
- Update UI first, rollback on failure; requires stable mutation keys and cache control (React Query).

---

Q89. Handling file uploads?
Answer:
- Use `<input type="file">`, FormData, progress via `XMLHttpRequest` or fetch with streams.

---

Q90. Progressive enhancement strategy?
Answer:
- Render core content server-side; hydrate interactions; keep no-JS fallback.

---

## Debugging & Tooling

Q91. Useful DevTools for React?
Answer:
- React DevTools (components, profiler), Redux/Zustand devtools, performance tab.

---

Q92. Profiling renders?
Answer:
- React Profiler shows render timings and why renders happen.

---

Q93. Common React ESLint rules?
Answer:
- `react-hooks/rules-of-hooks`, `react-hooks/exhaustive-deps`, `jsx-a11y/*`.

---

Q94. Bundle size analysis?
Answer:
- Tools: `source-map-explorer`, `rollup-plugin-visualizer`, Webpack bundle analyzer.

---

Q95. Tree-shaking gotchas in React apps?
Answer:
- Side-effectful imports, dynamic requires, re-export barrels preventing shakeability.

---

Q96. Environment config?
Answer:
- `.env` variables prefixed as per bundler (e.g., `VITE_`), avoid leaking secrets to client.

---

Q97. When to eject CRA or move to Vite?
Answer:
- Need faster dev server, simpler config, smaller output; migrate to Vite for speed and simplicity.

---

Q98. Common hydration warning causes?
Answer:
- Non-deterministic content (dates/random), conditionally rendered nodes, mismatched server/client data.

---

Q99. How to keep inputs responsive during heavy updates?
Answer:
- Use transitions, split state, deferred values (`useDeferredValue`) to prioritize input.

---

Q100. What is `useDeferredValue`?
Answer:
- Defers re-render of a value to keep UI responsive during expensive updates.

```jsx
const deferredQuery = useDeferredValue(query);
```

---
