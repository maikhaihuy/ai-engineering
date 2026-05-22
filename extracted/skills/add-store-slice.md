# Skill: Add a Store Slice

## Goal
Add a new Zustand domain slice that owns a piece of server state, exposes named loading flags, and wires error handling through the global `appSlice`.

## When to Use
- A new domain entity needs to be fetched, created, or updated from the API.
- A page needs to read or mutate state that must survive re-renders or navigation.
- You are implementing any async action in the app.

## Workflow

### 1. Define the slice interface

```ts
// src/store/myDomainSlice.ts
import { StateCreator } from "zustand";
import { MyItem, MyItems } from "@dts";
import { AppSlice } from "./appSlice";
import { OrganizationSlice } from "./organizationSlice"; // only if reading org id

export interface MyDomainSlice {
  // state
  myItems?: MyItems;
  myItem?: MyItem;

  // loading flags — one per async action
  gettingMyItems: boolean;
  creatingMyItem: boolean;

  // actions
  getMyItems: (params: { page: number; limit: number }) => Promise<void>;
  createMyItem: (params: Omit<CreateMyItemParams, "organizationId">) => Promise<void>;
}
```

### 2. Implement each async action with try/catch/finally

```ts
const myDomainSlice: StateCreator<
  MyDomainSlice & OrganizationSlice & AppSlice,
  [],
  [],
  MyDomainSlice
> = (set, get) => ({
  myItems: undefined,
  myItem: undefined,
  gettingMyItems: false,
  creatingMyItem: false,

  getMyItems: async ({ page, limit }) => {
    const organizationId = get().organization?.id ?? "";
    set(state => ({ ...state, gettingMyItems: true }));
    try {
      const data = await getMyItemsService({ organizationId, page, limit });
      set(state => ({ ...state, myItems: data }));
    } catch {
      set(state => ({
        ...state,
        error: { message: "Đã có lỗi xảy ra, vui lòng thử lại sau!" },
      }));
    } finally {
      set(state => ({ ...state, gettingMyItems: false }));
    }
  },

  createMyItem: async (params) => {
    const organizationId = get().organization?.id ?? "";
    set(state => ({ ...state, creatingMyItem: true }));
    try {
      const data = await createMyItemService({ ...params, organizationId });
      set(state => ({ ...state, myItem: data }));
    } catch {
      set(state => ({
        ...state,
        error: { message: "Đã có lỗi xảy ra, vui lòng thử lại sau!" },
      }));
    } finally {
      set(state => ({ ...state, creatingMyItem: false }));
    }
  },
});

export default myDomainSlice;
```

### 3. Register in `src/store/index.ts`

```ts
import createMyDomainSlice, { MyDomainSlice } from "./myDomainSlice";

type State = /* existing */ & MyDomainSlice;

export const useStore = create<State>()(
  devtools((...a) => ({
    // existing...
    ...createMyDomainSlice(...a),
  }))
);
```

## Constraints
- One loading flag per async action. Shared flags (`loading`) are forbidden.
- Cross-slice state is read via `get()`, never passed as a parameter by the caller.
- `set()` always uses the spread pattern `state => ({ ...state, field: value })`. Partial object shorthand is forbidden.
- Errors go through the global `error` field. Local error state in slices is forbidden.
- `StateCreator` generic MUST include all cross-slice types read via `get()`.
- Import service functions from `services.mock` during development; the import path is the only change needed to switch to production.

## Example

```ts
// Reading cross-slice state
getSchedule: async () => {
  const organizationId = get().organization?.id; // reads OrganizationSlice
  set(state => ({ ...state, gettingSchedule: true }));
  try {
    const schedule = await getWorkSchedule({ organizationId: organizationId ?? "" });
    set(state => ({ ...state, schedule }));
  } catch {
    set(state => ({ ...state, schedule: undefined }));
  } finally {
    set(state => ({ ...state, gettingSchedule: false }));
  }
},
```
