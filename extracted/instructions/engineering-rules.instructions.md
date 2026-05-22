---
applyTo: "source-repos/zaui-egovernment/src/**"
---

# Engineering Rules: zaui-egovernment

---

## Types

- Types MUST live in `src/types/index.ts`. No inline type declarations in components, pages, or slices.
- Types MUST be imported via the `@dts` path alias only.
- Paginated collections MUST use the shape `{ total: number; items: T[]; page: number; currentPageSize: number }`.
- Status values MUST be string literal unions (`"pending" | "approved"`). Enums MUST NOT be used for status fields.
- Every string literal union used in runtime comparisons MUST have a mirrored constant object in `src/constants/common.ts`.

---

## Constants

- All API endpoint paths MUST be declared in `src/constants/common.ts` under the `API` object.
- Pagination page-size constants MUST be declared in `src/constants/common.ts` (`TOTAL_X_PER_PAGE`).
- Magic strings and magic numbers MUST NOT appear at call sites.

---

## Service Layer

- Every service function MUST exist in both `services.ts` (real HTTP) and `services.mock.ts` (mock) with identical exported interface.
- Response data MUST be normalized (date coercion, ID type casting) inside `services.ts` before returning. Store and components MUST receive clean domain types.
- HTTP calls MUST go through the `request<T>()` helper in `service/request.ts`. Direct `fetch` calls outside this helper are FORBIDDEN.
- Platform token MUST be read from the Zustand store inside `request.ts`. Token MUST NOT be threaded through call sites.
- 401 retry MUST be attempted once via `getToken()` before throwing.

---

## Store

- Each domain MUST have its own slice file: `store/xxxSlice.ts`.
- Every slice MUST be typed with `StateCreator<OwnSlice & CrossSlice, [], [], OwnSlice>` when reading cross-slice state via `get()`.
- Every slice MUST be registered in `store/index.ts`: added to the `State` type union and spread into `create()`.
- Every async action MUST have exactly one named loading flag (`getting*`, `creating*`, `searching*`). Shared loading flags are FORBIDDEN.
- Every async action MUST follow try/catch/finally: set loading true → call service → set data on success → set global error on catch → set loading false in finally.
- All errors MUST go through `setError()` from `appSlice`. Local error state in slices is FORBIDDEN.
- Cross-slice state MUST be read via `get()`. It MUST NOT be passed as a parameter by the caller.

---

## Pages

- Every page component MUST use `<PageLayout>` as its root element. Direct use of ZMP `<Page>` is FORBIDDEN.
- All routes MUST be declared in `src/pages/index.tsx` only.
- Route paths MUST use kebab-case.
- `useNavigate` MUST be imported from `zmp-ui`. Importing it from `react-router-dom` is FORBIDDEN.
- `useParams` and `useSearchParams` MUST be imported from `react-router-dom`.
- Pages that depend on a URL param MUST validate it in `useEffect` and redirect with `{ replace: true, animate: false }` when missing.
- Server data and loading flags MUST come from the store. Duplicating them in local state is FORBIDDEN.
- `try/catch` MUST NOT appear in page components. All async error handling belongs in the store slice.
- Multi-step UI transitions (form → success) MUST use local `useState` within the page. A new route MUST NOT be created for an in-page state change.
- Navigation state MUST be passed via URL (`:id`, `?id=`). React Router `location.state` MUST NOT be used for persistent data.
- Each page MUST live in `pages/FeatureName/FeatureNamePage.tsx`.
- A page folder's `index.ts` MUST export only page components. Co-located sub-components MUST NOT be exported from the barrel.

---

## Components

### Classification

- `useStore` MUST NOT be called inside list Item components.
- `useNavigate` MUST NOT be called inside list Item components.
- Platform APIs (`openWebView`, `openPhone`) MUST NOT be called directly inside Item components.
- Store actions MUST NOT be called directly inside Item components.
- All of the above belong in a Section-level component or a HOC.

### Props

- A component that renders one entity MUST accept the full domain object as a single `data` prop.
- List components MUST accept `data: T[]` and `loading?: boolean` (default `true`).
- Interaction side effects MUST be passed as callback props (`onPress`, `onFollow`, `onSubmit`). Hardcoded destinations are FORBIDDEN.
- List and card components MUST use `React.forwardRef`.

### Composition

- Domain component trees MUST follow three layers: `XxxSection` (smart) → `XxxList` (dumb) → `XxxItem` (dumb).
- Structural variation MUST use a `ReactNode` slot prop, not a boolean or enum config prop.
- Navigation and platform-call logic shared across item variants MUST be extracted into a HOC (`WithXxx`).
- Every Item component MUST have a corresponding `XxxItemSkeleton` in `components/skeleton/`.
- A List MUST render N skeleton placeholders when `loading === true`.
- A List MUST render `<EmptyDataContainer />` when `loading === false && data.length === 0`.

### Styling

- Components MUST use `styled-components` with `tw\`...\`` from `twin.macro` for all Tailwind utilities.
- Raw Tailwind `className` strings on styled component roots are FORBIDDEN.
- Props passed to styled components that must not reach the DOM MUST use the `$` transient prefix.
- Tailwind design tokens MUST be used for colours. Raw hex values in `tw\`...\`` are FORBIDDEN.
- Inline `style` MUST only be used for values that are dynamically computed at runtime.
- ZMP `<Box>` MUST be used for layout spacing. Wrapper components created solely for padding/margin are FORBIDDEN.

### Barrel Exports

- Every component sub-directory MUST have an `index.ts` that re-exports its components.
- `src/components/index.ts` MUST re-export every sub-directory with `export *`.
- Skeleton components MUST be exported from `src/components/skeleton/index.ts`.
- Customized primitives MUST be exported from `src/components/customized/index.tsx` and MUST be prefixed with `App` (`AppButton`, `AppInput`).
