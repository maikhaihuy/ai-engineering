# Architecture Analysis: `zaui-egovernment`

---

## 1. Folder Organization

```
src/
├── components/     # all shared/reusable UI (no page-specific components here)
├── constants/      # grouped by domain (common, error, utilities)
├── pages/          # one folder per route, barrel-exported
├── service/        # HTTP layer isolated from store
├── store/          # one slice file per domain
├── types/          # all domain types in one file
└── utils/          # pure functions, namespace-re-exported
```

Strict separation: pages own no shared logic, components own no routing, the store owns no HTTP.

---

## 2. Page Architecture

All routes are declared in a single `src/pages/index.tsx` using `ZMPRouter` + `AnimationRoutes`. Each page directory exports via a named barrel:

```
pages/Feedback/
  ├── FeedbackPage.tsx
  ├── FeedbackDetailPage.tsx
  ├── CreateFeedbackPage.tsx
  └── index.ts          ← { FeedbackPage, FeedbackDetailPage, CreateFeedbackPage }
```

**Pattern:** pages are named exports, never default — enables multi-export from one folder (e.g. Feedback has 3 routes in one directory).

---

## 3. Shared Component Strategy

Two-level barrel export tree:

- Each sub-directory (`layout/`, `customized/`, `common/`, etc.) has its own `index.ts`
- `src/components/index.ts` re-exports everything with `export *`

Components are bucketed by **UI role**, not by domain:

| Folder | Role |
|---|---|
| `customized/` | Wrapped ZMP primitives (Button, Input, Checkbox) |
| `common/` | Display utilities (CopyButton, EmptyDataContainer, NumberDisplay) |
| `layout/` | Header variants |
| `skeleton/` | Loading placeholders |
| `icons/` | SVG icon components |

Domain-specific components (`feedback/`, `appointment-schedule/`, `information-guide/`) live in `components/` but are still considered shared because they're consumed by multiple pages.

---

## 4. State Management

**Zustand slice pattern** — each domain is a `StateCreator<>` that composes into one flat store:

```ts
// store/index.ts
type State = AppSlice & AuthSlice & FeedbackSlice & ...;

export const useStore = create<State>()(
  devtools((...a) => ({
    ...createAppStore(...a),
    ...createFeedbackSlide(...a),
    // ...
  }))
);
```

Each slice owns:
- **data** (`schedule`, `feedbacks`, etc.)
- **loading flags** (`gettingSchedule`, `creatingSchedule`) — one per async action
- **async actions** that call service functions directly and `set()` loading + error state inline

**Pattern:** slices reference cross-slice state by typing `StateCreator<SliceA & SliceB, [], [], SliceA>` — allowing `get().organization?.id` inside `scheduleSlice`.

---

## 5. Service Abstraction

Parallel files with identical exported signatures:

```
service/
├── services.ts        ← real HTTP calls via request()
├── services.mock.ts   ← Promise.resolve with db.json + setTimeout delays
└── request.ts         ← generic fetch wrapper with JWT + 401 retry
└── zalo.ts            ← platform token acquisition
```

Slices import directly from `services.mock` (currently hardcoded). The swap mechanism is the import path — a single find-replace or re-export alias would toggle environments. The `request()` function:
- Reads `token` from the Zustand store directly (not injected) — avoids prop-drilling the token
- Handles 401 by refreshing via `getToken()` and retrying once
- Wraps `ResData<T>` envelope: throws on `err !== 0` or missing `data`

---

## 6. Type Organization

All domain types live in `src/types/index.ts`, imported via the `@dts` path alias.

Recurring type shapes:

```ts
// Paginated collection pattern
type Feedbacks = {
  total: number;
  feedbacks: Feedback[];
  page: number;
  currentPageSize: number;
};
// Same shape for Articles, InformationGuides
```

One enum (`Status`) alongside object types — everything else uses string literal unions:

```ts
type ScheduleAppointmentStatus = "pending" | "rejected" | "approved";
```

The same literals are mirrored as a constant in `constants/common.ts` (`SCHEDULE_APPOINTMENT_STATUS`) for runtime comparison without importing the type.

---

## 7. Recurring Patterns

| Pattern | Location | Detail |
|---|---|---|
| **Paginated collection type** | `types/index.ts` | `{ total, items[], page, currentPageSize }` — repeated for Feedbacks, Articles, InformationGuides |
| **Async slice triple** | all store slices | `data` + `loading boolean` + `try/catch → setError` in every async action |
| **Barrel re-export** | every `index.ts` | `export * from './sub'` all the way up to component root |
| **Service data normalization** | `services.ts` | API response is reshaped in service layer (date coercion, string→number ID casting) before reaching the store |
| **Named page folders** | `pages/` | Multi-screen features grouped under one folder with one barrel |

---

## Architectural Decisions

- **Flat Zustand store** over Redux/Context — avoids selector boilerplate while keeping devtools via middleware
- **Service layer owns data shaping** — components/store never transform raw API responses; this keeps types consistent end-to-end
- **`@dts` alias for types** — prevents deep `../../types` imports and signals "this is a domain type, not a utility"
- **Mock via file swap, not flags** — no `if (process.env.MOCK)` conditionals in store/component code; behavior is purely a module dependency
- **Platform token read from store** — `request.ts` calls `store.getState()` directly rather than threading token through every call site

---

## Anti-patterns Avoided

- No component-level data fetching — all async is in the store
- No prop-drilling of auth/token state
- No mixed concerns in pages (no in-page fetch logic, no inline type definitions)
- No God component — layout, skeleton, and customized UI are all split into their own buckets
- No magic strings at the call site — API paths are in `constants/common.ts`

---

## Reusable Conventions

1. **New feature checklist:** add types to `types/index.ts` → add service function to both `services.ts` + `services.mock.ts` → add slice → register slice in `store/index.ts` → add page folder with barrel → add route to `pages/index.tsx`
2. **Pagination:** reuse the `{ total, items[], page, currentPageSize }` shape for any list resource
3. **Loading state:** always a named `boolean` field per action (`getting*`, `creating*`), never a shared loading flag
4. **Component grouping:** UI-role first (`customized/`, `skeleton/`, `icons/`), domain second (`feedback/`, `appointment-schedule/`)
