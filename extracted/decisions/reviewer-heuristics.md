# Reviewer Heuristics

Ten heuristics derived from the repeated engineering decisions. Each heuristic is a question a reviewer asks when scanning code. A "no" answer triggers a finding.

---

## H1 — The Barrel Question

> "If I import this from the root `@components` alias, does it work?"

When you see a new component, trace the export path: `XxxItem.tsx` → `domain/index.ts` → `components/index.ts`. If any link in that chain is missing, the component is unreachable by convention and will cause import inconsistency elsewhere.

**What to look for:** direct deep imports like `import MyItem from "@components/feedback/FeedbackItem"` in page or other component files. This indicates the barrel was skipped.

**Priority:** Medium — does not break the build but violates discoverability (P9).

---

## H2 — The Loading Flag Question

> "If two async actions are in-flight simultaneously, does each have its own spinner?"

Count the loading flags in a slice. If there are more async actions than loading flags, a shared flag is hiding multiple operations. A page that shows a full-screen spinner during a background refresh is usually the symptom.

**What to look for:** a single `loading: boolean` in a slice interface that is set to `true` by more than one action.

**Priority:** High — causes incorrect UX on mobile where background refreshes are common.

---

## H3 — The Normalization Boundary Question

> "At what layer does `new Date(timestamp)` first appear?"

If date construction or ID casting appears anywhere other than `services.ts`, the normalization boundary has leaked. A `new Date(item.createdAt)` inside a component or slice means that layer is handling raw API shapes.

**What to look for:** `new Date(` or `.toString()` on an ID field anywhere outside `service/services.ts`.

**Priority:** High — causes type drift where some consumers get `Date` objects and others get timestamps.

---

## H4 — The Environment Coupling Question

> "Is there a runtime branch in this code that checks the environment?"

`if (process.env.MOCK)`, `import.meta.env.VITE_USE_MOCK`, or any runtime flag that changes data-fetching behaviour indicates the environment switch has leaked into business logic. The switch belongs at the module level (the import path), not inside functions.

**What to look for:** `process.env` or `import.meta.env` references inside service functions, slices, or components (excluding `constants/common.ts` and `vite.config`).

**Priority:** High — runtime flags scatter conditional branches throughout the codebase.

---

## H5 — The Named Flag Question

> "Can I tell what operation this loading state belongs to from its name alone?"

A flag named `loading` or `isLoading` tells you nothing about which operation it tracks. A flag named `gettingFeedbacks` is self-documenting. If a reviewer has to read the action implementation to understand what `loading` represents, the name is wrong.

**What to look for:** `loading:`, `isLoading:`, `fetching:` as field names in slice interfaces.

**Priority:** Medium — readability and debuggability.

---

## H6 — The Leaf Coupling Question

> "Does this item component work if I render it inside a test with no store provider?"

If an item component calls `useStore`, `useNavigate`, or any platform API directly, it cannot be rendered without the full application context. This makes it untestable in isolation and fragile to context changes.

**What to look for:** `useStore(`, `useNavigate(`, `openWebView(`, `openPhone(` in any file named `XxxItem.tsx`.

**Priority:** Blocker — tight coupling in leaves propagates upward.

---

## H7 — The Error Ownership Question

> "If this async operation fails, where does the error go?"

Trace the error path. If the error is caught in a page component, stored in local state, or re-thrown without being routed to `appSlice.setError()`, error handling is fragmented. Two errors from two different sources may display differently or one may be silently swallowed.

**What to look for:** `catch` block in page files, `useState` variables named `error`, `errorMessage`, or `hasError` in page or component files.

**Priority:** High — inconsistent error UX is directly visible to users.

---

## H8 — The Shape Consistency Question

> "Does this paginated response use the same field names as every other paginated response?"

If a new list resource uses `results` instead of `items`, or `count` instead of `total`, it breaks the shared pattern. Generic utilities, loading logic, and infinite scroll wiring all depend on the canonical shape.

**What to look for:** Paginated types in `types/index.ts` with field names other than `total`, `items`, `page`, `currentPageSize`. Also check if `services.ts` normalizes to this shape or passes through the raw field names.

**Priority:** High — shape inconsistency forces special-casing in every consumer.

---

## H9 — The State Elevation Question

> "Is this state at the right altitude?"

For each state variable, ask: who needs it? If a `useState` in a page holds server data that a sibling component also needs, it is under-lifted (belongs in the store). If a Zustand slice holds a form input value that no other slice or page reads, it is over-lifted (belongs in `useState`).

**What to look for:**
- `useState` with names like `feedbacks`, `articles`, `schedule` in page or component files
- Zustand slice fields named after UI-only state: `inputValue`, `searchQuery`, `currentStep`, `isSuccessVisible`

**Priority:** High — wrong altitude causes stale data or unnecessary re-renders.

---

## H10 — The Infrastructure Duplication Question

> "Is this cross-cutting logic appearing in more than one feature file?"

If the same JWT header construction, the same 401 check, or the same `navigate("/", { replace: true })` pattern appears in two or more places, it has escaped its infrastructure home. One change to the pattern will be missed in at least one location.

**What to look for:**
- `headers.append("Authorization"` outside `request.ts`
- `navigate("/", { direction: "backward" })` hardcoded in more than one component
- `openWebView(` called directly in more than one item component

**Priority:** Medium-High — the first duplication is a warning; the second is a pattern that will grow.
