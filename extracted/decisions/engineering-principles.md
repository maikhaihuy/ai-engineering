# Engineering Principles

Derived from the ten decisions made repeatedly across the zaui-egovernment codebase.
Each principle is technology-agnostic and transferable to any similar project.

---

## P1 — Single Source of Truth for Each Concern

**Statement:** Every category of concern (types, routes, constants, error state) has exactly one canonical location. Consumers import from that location; they never re-declare or inline the same concern.

**Manifests as:**
- All domain types in `types/index.ts`
- All routes in `pages/index.tsx`
- All API paths in `constants/common.ts`
- All errors in `appSlice`

**Why it matters:** When a concern has one home, renaming, auditing, or replacing it requires a change in one place. Distributed declarations create silent divergence.

---

## P2 — Normalization at the Boundary

**Statement:** Raw external data (API responses, platform events) is transformed into clean domain types at the point where it enters the system. Everything downstream consumes only normalized types.

**Manifests as:**
- `services.ts` coerces dates, casts IDs, renames fields before returning
- The store and components never see raw API shapes
- `ResData<T>` envelope is unwrapped inside `request.ts`

**Why it matters:** If transformation is spread across components and slices, type drift accumulates silently. A single normalization boundary means every layer above it can trust its input types completely.

---

## P3 — Behaviour is a Module Dependency, Not a Runtime Flag

**Statement:** Switching between environments, implementations, or modes is done by changing an import path, not by reading an environment variable inside business logic.

**Manifests as:**
- `services.mock.ts` and `services.ts` share an identical interface; slices switch by changing the import
- No `if (process.env.MOCK)` inside store or component code

**Why it matters:** Runtime flags scatter conditional branches throughout the codebase. Module-level swapping keeps each implementation clean, independently testable, and free of branching noise.

---

## P4 — Explicit Loading State Per Operation

**Statement:** Each async operation owns its own named loading boolean. Loading state is never shared, inferred, or aggregated.

**Manifests as:**
- `gettingSchedule`, `creatingSchedule`, `searchingProfiles` — one flag per action
- No single `loading` flag that covers multiple operations

**Why it matters:** A shared flag forces all consumers to agree on what "loading" means. Named flags allow the UI to independently track each operation, preventing false positives (e.g., a list spinner blocking an unrelated button).

---

## P5 — Errors Are Owned by One Layer

**Statement:** Async errors are caught exactly once — in the data layer (store slice) — and surfaced through a single global channel. No layer above it handles, re-throws, or locally stores errors.

**Manifests as:**
- `try/catch` only in slice async actions
- All errors route through `appSlice.setError()`
- `try/catch` forbidden in pages and components

**Why it matters:** When every layer can catch and handle errors independently, error presentation becomes inconsistent and errors can be silently swallowed. A single error channel guarantees consistent UX and makes error behaviour auditable.

---

## P6 — Dumb Leaves, Smart Roots

**Statement:** In any component tree, stateful behaviour (store access, navigation, platform APIs) lives at the root. Leaf components are pure functions of their props.

**Manifests as:**
- `XxxSection` (root): reads store, manages pagination, handles navigation
- `XxxList` (middle): renders collection, delegates interaction upward
- `XxxItem` (leaf): receives data and callbacks, makes no decisions

**Why it matters:** Dumb leaves are trivially testable, reusable in any context, and safe to refactor. Coupling store or navigation logic into leaves creates invisible dependencies that break when context changes.

---

## P7 — Contract Shape is a Reusable Type

**Statement:** Recurring data structures (paginated lists, status values, API envelopes) are defined once as a shared type and applied consistently. Structural duplication is treated as a bug.

**Manifests as:**
- All paginated collections: `{ total, items[], page, currentPageSize }`
- All API responses: `ResData<T> = { data?, err, message }`
- String literal unions mirrored as constant objects

**Why it matters:** Structural inconsistency forces consumers to handle each resource differently. A single shared shape enables generic utilities, consistent loading patterns, and predictable pagination behaviour across all list resources.

---

## P8 — Cross-Cutting Behaviour Lives in Infrastructure, Not in Features

**Statement:** Logic that applies to multiple features (auth token injection, 401 retry, navigation side effects, platform API calls) is encapsulated in infrastructure code (request wrapper, HOC). Feature code calls infrastructure; it does not reimplement it.

**Manifests as:**
- JWT injection and retry logic in `request.ts`, not in each service function
- Navigation and platform calls in `WithItemClick` HOC, not in each item component
- Token read from store in `request.ts`, not passed by each caller

**Why it matters:** When infrastructure concerns bleed into feature code, a change to the infrastructure (e.g., changing auth headers) requires touching every feature. Centralisation makes infrastructure changes surgical.

---

## P9 — Discoverability Over Cleverness

**Statement:** Code should be findable by structure and naming before it is found by reading. Naming conventions, folder structure, and barrel exports serve as a navigational contract.

**Manifests as:**
- `getting*` / `creating*` prefixes signal loading flags without reading the slice
- `XxxSection` / `XxxList` / `XxxItem` suffix signals the layer without reading the implementation
- Two-level barrel exports allow `import { FeedbackSection } from "@components"` without knowing the subfolder
- `@dts`, `@store`, `@service`, `@constants` path aliases signal the layer by the import itself

**Why it matters:** A codebase that requires reading implementation to understand structure does not scale with team size. Navigational conventions reduce cognitive load for every future reader and tool.

---

## P10 — Scope State to the Narrowest Owner

**Statement:** State lives at the lowest layer that needs to share it. UI-only state (input value, step toggle) stays local. Server state and cross-page state live in the store. URL-derived state lives in the URL.

**Manifests as:**
- Form input values: `useState` in the page or sub-component
- Multi-step UI (form → success): `useState<boolean>` in the page, not a new route
- Server data and loading flags: Zustand store only
- Navigation params: URL (`:id`, `?id=`), never `location.state`

**Why it matters:** Over-lifting state (putting local UI state into the global store) creates unnecessary coupling and re-renders. Under-lifting (putting server state into local state) causes stale data and synchronisation bugs.
