---
applyTo: "source-repos/zaui-egovernment/src/**"
---

# Anti-Pattern Detection Rules

Each rule has: signal (what to scan for), severity, principle violated, and required fix.

---

## AP1 — Missing Barrel Link

**Signal:** A component, page, or skeleton file exists but its parent `index.ts` does not re-export it.
Also: a deep import path like `import X from "@components/feedback/FeedbackItem"` in a consumer outside that folder.

**Severity:** WARNING

**Principle violated:** P9 — Discoverability Over Cleverness

**Fix:** Add the export to the nearest `index.ts`. Update every deep import to use the root `@components` alias.

---

## AP2 — Shared Loading Flag

**Signal:**
```
// In a slice interface:
loading: boolean;
isLoading: boolean;
fetching: boolean;
```
Combined with more than one async action setting the same flag.

**Severity:** WARNING

**Principle violated:** P4 — Explicit Loading State Per Operation

**Fix:** Replace with one named flag per action: `gettingX: boolean`, `creatingX: boolean`. Update all consumers.

---

## AP3 — Normalization Outside Service Layer

**Signal:**
```ts
new Date(item.createdAt)    // in a component, page, or slice
item.id?.toString()         // in a component, page, or slice
item.id = String(item.id)   // anywhere outside services.ts
```

**Severity:** BLOCKER

**Principle violated:** P2 — Normalization at the Boundary

**Fix:** Move the transformation into `services.ts`. The store and components must receive `Date` objects and correctly typed IDs from the service layer.

---

## AP4 — Runtime Environment Branch

**Signal:**
```ts
if (process.env.MOCK) { ... }
import.meta.env.VITE_USE_MOCK
process.env.NODE_ENV === "development"   // when used to switch service implementation
```
Inside any file other than `vite.config`, `.env.*`, or `constants/common.ts`.

**Severity:** BLOCKER

**Principle violated:** P3 — Behaviour is a Module Dependency, Not a Runtime Flag

**Fix:** Remove the branch. The environment switch is the import path in the slice: `import { getX } from "@service/services.mock"` vs `@service/services`. One change per file to switch environments.

---

## AP5 — Store Access in Item Component

**Signal:**
```ts
// In any file named XxxItem.tsx:
import { useStore } from "@store"
useStore(
useStore.getState()
```

**Severity:** BLOCKER

**Principle violated:** P6 — Dumb Leaves, Smart Roots

**Fix:** Remove `useStore` from the item. Move the data/action to the parent Section via props. If the action is navigation, extract into a HOC (`WithXxx`). If the action is a store mutation, pass it as a callback prop from the Section.

---

## AP6 — Navigation in Item Component

**Signal:**
```ts
// In any file named XxxItem.tsx:
import { useNavigate } from "zmp-ui"
useNavigate()
navigate(
```

**Severity:** BLOCKER

**Principle violated:** P6 — Dumb Leaves, Smart Roots

**Fix:** Remove `useNavigate` from the item. Accept an `onPress?: (id) => void` callback prop. The caller (Section or HOC) provides the navigation logic.

---

## AP7 — Platform API in Item Component

**Signal:**
```ts
// In any file named XxxItem.tsx:
openWebView(
openPhone(
saveImage(
import { openWebView } from "@service/zalo"
```

**Severity:** BLOCKER

**Principle violated:** P6 / P8 — Dumb Leaves; Cross-Cutting Behaviour in Infrastructure

**Fix:** Extract the platform call into a HOC (`WithItemClick` or equivalent). The item receives an `onPress` callback and knows nothing about the platform API.

---

## AP8 — try/catch in Page or Component

**Signal:**
```ts
// In any file under pages/ or components/:
} catch (
} catch {
```
Exception: `catch` is acceptable inside a HOC or a non-async UI handler (e.g., clipboard fallback).

**Severity:** BLOCKER

**Principle violated:** P5 — Errors Are Owned by One Layer

**Fix:** Remove the `catch` block. Error handling belongs in the slice's async action. If the component must react to an error, read `state.error` from the store and render accordingly.

---

## AP9 — Local Error State in Component or Page

**Signal:**
```ts
const [error, setError] = useState<string>()
const [errorMessage, setErrorMessage] = useState("")
const [hasError, setHasError] = useState(false)
// In any page or component file
```

**Severity:** WARNING (BLOCKER if also storing server errors)

**Principle violated:** P5 — Errors Are Owned by One Layer

**Fix:** Remove local error state. Call `store.setError({ message: "..." })` from the slice. Display errors by reading `state.error` from the store in the global `ErrorNotification` component.

---

## AP10 — Non-Canonical Paginated Shape

**Signal:**
```ts
// In types/index.ts or returned from services.ts:
type MyThings = {
  results: MyThing[];     // should be "items"
  count: number;          // should be "total"
  offset: number;         // should be "page"
};
```

**Severity:** WARNING

**Principle violated:** P7 — Contract Shape is a Reusable Type

**Fix:** Rename fields in `types/index.ts` to `{ total, items, page, currentPageSize }`. Add normalization in `services.ts` to map the raw API field names to the canonical shape.

---

## AP11 — Enum for Status Field

**Signal:**
```ts
enum MyStatus {
  Active,
  Expired,
}
// Or:
enum MyStatus {
  Active = "active",
  Expired = "expired",
}
```

**Severity:** WARNING

**Principle violated:** P7 — Contract Shape is a Reusable Type

**Fix:** Replace with a string literal union: `type MyStatus = "active" | "expired"`. Add a mirrored constant object in `constants/common.ts`.

---

## AP12 — Missing Mirrored Constant

**Signal:**
```ts
// In a slice or component, comparing against a raw string:
if (status === "pending") { ... }
if (item.type === "approved") { ... }
```
Where `"pending"` or `"approved"` is a status literal without a corresponding constant import.

**Severity:** WARNING

**Principle violated:** P7 — Contract Shape is a Reusable Type

**Fix:** Add `MY_STATUS = { PENDING: "pending" }` to `constants/common.ts`. Replace raw string comparisons with `MY_STATUS.PENDING`.

---

## AP13 — Duplicated Infrastructure Logic

**Signal:**
```ts
// Token injection outside request.ts:
headers.append("Authorization", `Bearer ${token}`)

// Hardcoded navigation in more than one component:
navigate("/", { direction: "backward" })   // appears in 2+ files

// Platform call duplicated across items:
openWebView(link)   // called directly in 2+ item components
```

**Severity:** WARNING

**Principle violated:** P8 — Cross-Cutting Behaviour Lives in Infrastructure

**Fix:** For token: ensure it only appears in `request.ts`. For navigation: extract into a HOC or accept a callback prop. For platform calls: extract into a shared HOC.

---

## AP14 — Over-Lifted UI State

**Signal:**
```ts
// In a slice interface:
searchQuery: string;
inputValue: string;
currentStep: number;
isFormVisible: boolean;
isSuccessVisible: boolean;
```

**Severity:** WARNING

**Principle violated:** P10 — Scope State to the Narrowest Owner

**Fix:** Move the state to `useState` in the page or component that owns it. The store should not know about transient UI state.

---

## AP15 — Under-Lifted Server State

**Signal:**
```ts
// In a page component:
const [feedbacks, setFeedbacks] = useState<Feedback[]>([])
const [articles, setArticles] = useState<Article[]>([])
const [schedule, setSchedule] = useState<ScheduleAppointment>()
```

**Severity:** BLOCKER

**Principle violated:** P10 — Scope State to the Narrowest Owner

**Fix:** Remove the local state. Read from the store slice. Trigger the fetch via the slice's async action in `useEffect`.

---

## AP16 — Bare Promise.resolve in Mock

**Signal:**
```ts
// In services.mock.ts:
return Promise.resolve(mockData);
return Promise.resolve();
```
Without a wrapping `setTimeout`.

**Severity:** WARNING

**Principle violated:** P3 — Behaviour is a Module Dependency, Not a Runtime Flag

**Fix:** Wrap in `new Promise(resolve => setTimeout(() => resolve(mockData), 300))`. Without the delay, loading states never render and pagination behaviour cannot be observed during development.

---

## AP17 — Missing Skeleton Counterpart

**Signal:** A component named `XxxItem.tsx` exists in `components/<domain>/` but no corresponding `XxxItemSkeleton.tsx` exists in `components/skeleton/`.

**Severity:** WARNING

**Principle violated:** P6 — Dumb Leaves, Smart Roots (loading state contract)

**Fix:** Create `components/skeleton/XxxItemSkeleton.tsx` that mirrors the item's visual structure. Export from `components/skeleton/index.ts`.

---

## Quick Grep Reference

| AP | Grep Pattern | Files to Search |
|---|---|---|
| AP3 | `new Date\(.*\.(createdAt\|updatedAt\|date)` | `components/`, `pages/`, `store/` |
| AP4 | `process\.env\|import\.meta\.env\.VITE_USE_MOCK` | `service/`, `store/`, `components/` |
| AP5 | `useStore` | `*Item.tsx` |
| AP6 | `useNavigate` | `*Item.tsx` |
| AP7 | `openWebView\|openPhone\|saveImage` | `*Item.tsx` |
| AP8 | `} catch` | `pages/`, `components/` |
| AP9 | `useState.*[Ee]rror` | `pages/`, `components/` |
| AP12 | `=== "pending"\|=== "approved"\|=== "rejected"` | `components/`, `pages/`, `store/` |
| AP14 | `inputValue\|searchQuery\|currentStep\|isVisible` | `store/` |
| AP15 | `useState<.*\[\]>` | `pages/` |
| AP16 | `Promise\.resolve(` | `services.mock.ts` |
