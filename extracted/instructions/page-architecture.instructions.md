---
applyTo: "**/pages/**/*.tsx"
---

# Page Architecture Rules: zaui-egovernment

## Layout

- Every page **must** use `<PageLayout>` as its root element. Never use ZMP's `<Page>` directly inside a page component.
- Pass `title` for the default back-enabled header, or `customHeader` for a fully custom header node.
- Pass `bg="white"` to override the default gray (`#EAEBED`) background.
- Pass a stable `id` prop whenever the page contains an `InfiniteScroll` — the `id` is used as `scrollableTarget`.
- Forward `ref` from the page only when programmatic scroll access is needed (use `useRef` + `useImperativeHandle` via `PageLayout`'s forwarded ref).

## Routing

- All routes are declared once in `src/pages/index.tsx`. Do not define routes anywhere else.
- Route paths use **kebab-case**: `/create-feedback`, `/schedule-appointment-result`.
- Nested resource routes use `:id` param: `/feedbacks/:id`.
- Multi-screen features share a URL namespace: `/feedbacks`, `/feedbacks/:id`, `/create-feedback`.
- Import `useNavigate` from `zmp-ui`, **not** from `react-router-dom`.
- Import `useParams` / `useSearchParams` from `react-router-dom` for reading URL state.

## Navigation Guards

- When a page requires a URL param or prior store state, validate it in a single `useEffect` and redirect with `{ replace: true, animate: false }` if invalid:

```tsx
useEffect(() => {
  if (!id) {
    navigate("/", { replace: true, animate: false });
  } else {
    fetchData({ id });
  }
}, [id]);
```

- For pages that redirect if data already exists (e.g., result page after form submission), use two separate `useEffect`s — one to fetch, one to redirect — and return `null` while the redirect is pending.

## State Ownership

- **Server data and loading flags** always live in the Zustand store. Never duplicate them in local state.
- **Form input values** (controlled inputs, search queries) live in local `useState` in the page or its co-located sub-component.
- **Multi-step UI state** (form → success, step 1 → step 2) uses local `useState<boolean>` or `useState<step>` within the page. Do not create a new route for an in-page transition.
- **Navigation params** are passed via URL (`:id`, `?id=`). Do not use React Router's `location.state` for data that must survive a refresh.

## Loading & Error Handling

- Read loading flags from the store (`state.gettingX`, `state.creatingX`). Pass them as props to display components.
- Do not write `try/catch` in page components. All async error handling belongs in the store slice.
- Set errors via `store.setError()`. There is one global `error` field in `appSlice` consumed by `ErrorNotification`.
- Render loading skeletons inside the display component that receives the `loading` prop, not inside the page.

## Page Decomposition

- A page should only contain layout structure and data-wiring logic. Move all visual detail into sub-components.
- Sub-components that are **used only by one page** are co-located inside that page's folder.
- Sub-components that are **shared across pages** belong in `src/components/` under the appropriate role bucket.
- Do not export co-located sub-components from the page's barrel `index.ts` — only export the page component itself.

## File & Export Conventions

- Each page lives in a named folder: `pages/FeatureName/FeatureNamePage.tsx`.
- The folder's `index.ts` exports only named page components (`export { default as FeatureNamePage } from "./FeatureNamePage"`).
- Use named exports (not default exports) in `index.ts` barrel files.
- Pages that share a domain namespace (Feedback, Schedules) are grouped in one folder with multiple page files.
