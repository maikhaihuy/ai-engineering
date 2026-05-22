---
applyTo: "source-repos/zaui-egovernment/src/**"
---

# Coding Instructions: Repeated Engineering Decisions

Rules derived from the ten most frequently restated decisions across the codebase.

---

## Barrel Exports (P9)

- Every folder under `src/components/` MUST have an `index.ts` that re-exports its contents.
- `src/components/index.ts` MUST re-export every subfolder with `export *`.
- Page folders MUST export only page components from their `index.ts`. Sub-components MUST NOT appear in the barrel.
- Skeleton components MUST be exported from `src/components/skeleton/index.ts`.
- After adding any component, service export, or page, the nearest barrel `index.ts` MUST be updated before the work is considered complete.

---

## Named Loading Flags (P4)

- Every async action in a slice MUST declare its own `boolean` loading flag named `getting*`, `creating*`, or `searching*` to match the action verb.
- A single shared `loading` flag covering multiple actions is FORBIDDEN.
- Loading flags MUST be initialised to `false` in the slice default state.
- The loading flag MUST be set to `true` as the first `set()` call inside the async action and reset to `false` in the `finally` block.

---

## Service Normalization (P2)

- `services.ts` MUST transform the raw API response into the clean domain type before returning. Transformation includes: `Date` construction from timestamps, `string` casting of numeric IDs, field renaming to match domain type keys.
- `services.mock.ts` MUST mirror the transformation so consumers cannot distinguish mock from real responses.
- The store and all components MUST receive only normalized domain types. Raw API shapes MUST NOT leak past the service layer.
- `services.mock.ts` functions MUST use `new Promise(resolve => setTimeout(() => resolve(data), N))`. Bare `Promise.resolve()` is FORBIDDEN.

---

## Types Centralization (P1)

- All domain types MUST be declared in `src/types/index.ts` only.
- Inline `type` or `interface` declarations inside component, page, slice, or service files are FORBIDDEN, except for local prop interfaces that are not shared.
- Types MUST be imported using the `@dts` path alias. Relative paths to `types/index.ts` are FORBIDDEN.

---

## Parallel Service Files (P3)

- Every service function MUST exist in both `services.ts` and `services.mock.ts` with an identical exported interface (same function name, same parameter type, same return type).
- The environment switch MUST be achieved by changing the import path in the slice. Runtime `if/else` or `process.env` checks inside service or slice code are FORBIDDEN.
- Adding a function to one file without adding it to the other is FORBIDDEN.

---

## Three-Layer Component Hierarchy (P6)

- Every domain UI feature MUST be structured as exactly three component layers: `XxxSection` (smart) → `XxxList` (dumb) → `XxxItem` (dumb).
- `useStore`, `useNavigate`, and platform APIs (`openWebView`, `openPhone`) MUST NOT appear in `XxxList` or `XxxItem` components.
- `XxxSection` MUST NOT render individual items directly. It MUST delegate to `XxxList`.
- `XxxList` MUST NOT fetch data. It MUST render what it is given.
- Every `XxxItem` component MUST have a corresponding `XxxItemSkeleton` in `components/skeleton/`.

---

## Global Error Channel (P5)

- All errors from async actions MUST be routed through `appSlice.setError()`.
- Local `error` state fields inside slice interfaces other than `appSlice` are FORBIDDEN.
- `try/catch` blocks inside page components are FORBIDDEN.
- `try/catch` blocks inside component files are FORBIDDEN unless the component is catching a non-async UI event (e.g., clipboard access).

---

## Paginated Collection Shape (P7)

- Every list resource MUST use the shape `{ total: number; items: T[]; page: number; currentPageSize: number }`.
- Deviations from this shape (e.g., `results` instead of `items`, `count` instead of `total`) MUST be normalized inside `services.ts` to match the canonical shape before the data reaches the store.
- `XxxList` components MUST accept `data: T[]` and `loading?: boolean` as props and implement both the loading skeleton and the empty state internally.

---

## String Literals + Mirrored Constants (P7)

- Status and categorical values MUST be typed as string literal unions: `type MyStatus = "active" | "expired"`.
- Enums for status fields are FORBIDDEN.
- Every string literal union used in runtime comparisons MUST have a mirrored constant object in `src/constants/common.ts`: `export const MY_STATUS = { ACTIVE: "active", EXPIRED: "expired" } as const`.
- Runtime code MUST compare against the constant (`MY_STATUS.ACTIVE`), not against the raw string literal (`"active"`).

---

## State Scoping (P10)

- Form input values and local UI step toggles MUST use `useState` in the page or sub-component.
- Multi-step form flows (form view → success view) MUST use a local `useState<boolean>` toggle. Creating a new route for an in-page state change is FORBIDDEN.
- Server data, loading flags, and cross-page state MUST live in the Zustand store. Duplicating server data in local `useState` is FORBIDDEN.
- Navigation parameters MUST be passed via URL (`:id`, `?id=`). `location.state` MUST NOT be used for data that must survive a page refresh.

---

## Cross-Cutting Infrastructure (P8)

- Auth token injection MUST happen inside `request.ts`. Passing the token through function parameters at any layer above `request.ts` is FORBIDDEN.
- 401 handling and token refresh MUST be implemented inside `request.ts` only.
- Navigation and platform API side effects shared across multiple item variants MUST be extracted into a HOC (`WithXxx`). Duplicating the same navigation logic in two or more item components is FORBIDDEN.
