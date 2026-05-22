# Skill: Create a New Page (zaui-egovernment)

Use this skill when adding a new page to the zaui-egovernment mini-app. Follow every step in order.

---

## Step 1 — Add domain types (if needed)

Open `src/types/index.ts`. Add any new domain types following existing conventions:

- Scalar collections use the paginated shape:

```ts
export type MyItem = {
  id: number;
  // ...fields
};

export type MyItems = {
  total: number;
  items: MyItem[];
  page: number;
  currentPageSize: number;
};
```

- Status values use string literal unions **and** a mirrored constant in `src/constants/common.ts`:

```ts
// types/index.ts
export type MyStatus = "pending" | "done" | "failed";

// constants/common.ts
export const MY_STATUS = { PENDING: "pending", DONE: "done", FAILED: "failed" };
```

---

## Step 2 — Add service functions

Add the function with the **same signature** to both `src/service/services.ts` (real HTTP) and `src/service/services.mock.ts` (mock with `setTimeout`).

```ts
// Both files — identical interface

export interface GetMyItemParams {
  organizationId: string;
  page?: number;
}

export const getMyItems = async (params: GetMyItemParams): Promise<MyItems> => {
  // services.ts: call request<>()
  // services.mock.ts: return new Promise(resolve => setTimeout(() => resolve(mockData), 300))
};
```

Normalize the response shape (date coercion, ID type casting) inside `services.ts` before returning. The store must always receive clean domain types.

---

## Step 3 — Create a store slice

Create `src/store/myFeatureSlice.ts`:

```ts
import { StateCreator } from "zustand";
import { MyItems } from "@dts";
import { getMyItems, GetMyItemParams } from "@service/services.mock";
// cross-slice dependency (if needed):
import { OrganizationSlice } from "./organizationSlice";

export interface MyFeatureSlice {
  myItems?: MyItems;
  gettingMyItems: boolean;
  getMyItems: (params: Omit<GetMyItemParams, "organizationId">) => Promise<void>;
}

const myFeatureSlice: StateCreator<
  MyFeatureSlice & OrganizationSlice, // include cross-slice if reading org id
  [],
  [],
  MyFeatureSlice
> = (set, get) => ({
  myItems: undefined,
  gettingMyItems: false,
  getMyItems: async (params) => {
    const organizationId = get().organization?.id ?? "";
    set(state => ({ ...state, gettingMyItems: true }));
    try {
      const data = await getMyItems({ ...params, organizationId });
      set(state => ({ ...state, myItems: data }));
    } catch {
      set(state => ({ ...state, error: { message: "Đã có lỗi xảy ra, vui lòng thử lại sau!" } }));
    } finally {
      set(state => ({ ...state, gettingMyItems: false }));
    }
  },
});

export default myFeatureSlice;
```

Rules:
- One named `boolean` loading flag per async action (`getting*`, `creating*`, `searching*`).
- All errors go through `setError` / the global `error` field — no local error state.
- Read cross-slice state via `get()`. Type the `StateCreator` generic with both slices.

---

## Step 4 — Register the slice

Open `src/store/index.ts`:

```ts
import createMyFeatureSlice, { MyFeatureSlice } from "./myFeatureSlice";

type State = /* existing */ & MyFeatureSlice;

export const useStore = create<State>()(
  devtools((...a) => ({
    // existing slices...
    ...createMyFeatureSlice(...a),
  }))
);
```

---

## Step 5 — Create the page folder

```
src/pages/MyFeature/
  MyFeaturePage.tsx      ← page shell (layout + data-wiring)
  MyFeatureList.tsx      ← co-located sub-component (if page-specific only)
  index.ts               ← barrel export
```

### `MyFeaturePage.tsx` — list page with infinite scroll

```tsx
import React, { useEffect } from "react";
import PageLayout from "@components/layout/PageLayout";
import { useStore } from "@store";
import InfiniteScroll from "react-infinite-scroll-component";
import { TOTAL_MY_ITEMS_PER_PAGE } from "@constants/common";
import MyFeatureList from "./MyFeatureList";

const MyFeaturePage: React.FC = () => {
  const { id: orgId } = useStore(state => state.organization) || { id: "" };
  const [myItems, getMyItems, loading] = useStore(state => [
    state.myItems,
    state.getMyItems,
    state.gettingMyItems,
  ]);

  const { items: data = [], total = 0, page = 0 } = myItems || {};
  const hasMore = data.length < total;

  useEffect(() => {
    if (orgId && !myItems) {
      getMyItems({ page: 0, limit: TOTAL_MY_ITEMS_PER_PAGE });
    }
  }, [orgId]);

  return (
    <PageLayout title="My Feature" id="my-feature-page">
      <InfiniteScroll
        dataLength={data.length}
        next={() => getMyItems({ page: page + 1, limit: TOTAL_MY_ITEMS_PER_PAGE })}
        hasMore={hasMore}
        loader={null}
        scrollableTarget="my-feature-page"
      >
        <MyFeatureList data={data} loading={loading} />
      </InfiniteScroll>
    </PageLayout>
  );
};

export default MyFeaturePage;
```

### `MyFeaturePage.tsx` — detail page with URL param guard

```tsx
import React, { useEffect } from "react";
import PageLayout from "@components/layout/PageLayout";
import { useParams } from "react-router-dom";
import { useNavigate } from "zmp-ui";
import { useStore } from "@store";

const MyFeatureDetailPage: React.FC = () => {
  const { id } = useParams();
  const navigate = useNavigate();
  const [item, getItem] = useStore(state => [state.myItem, state.getMyItem]);

  useEffect(() => {
    if (!id) {
      navigate("/", { animate: false, replace: true });
    } else {
      getItem({ id: Number(id) });
    }
  }, [id]);

  return (
    <PageLayout title="Detail">
      {item && <MyFeatureDetail item={item} />}
    </PageLayout>
  );
};
```

### `MyFeaturePage.tsx` — multi-step form page (form → success)

```tsx
import React, { useState } from "react";
import PageLayout from "@components/layout/PageLayout";
import MyFeatureForm from "./MyFeatureForm";
import MyFeatureSuccess from "./MyFeatureSuccess";

const CreateMyFeaturePage: React.FC = () => {
  const [success, setSuccess] = useState(false);

  return (
    <PageLayout title="Create My Feature">
      {success
        ? <MyFeatureSuccess />
        : <MyFeatureForm onSuccess={() => setSuccess(true)} />}
    </PageLayout>
  );
};
```

### `index.ts`

```ts
export { default as MyFeaturePage } from "./MyFeaturePage";
// export additional pages from the same folder if needed
export { default as MyFeatureDetailPage } from "./MyFeatureDetailPage";
```

---

## Step 6 — Register the route

Open `src/pages/index.tsx` and add inside `<AnimationRoutes>`:

```tsx
import { MyFeaturePage, MyFeatureDetailPage } from "./MyFeature";

<Route path="/my-feature" element={<MyFeaturePage />} />
<Route path="/my-feature/:id" element={<MyFeatureDetailPage />} />
```

Path rules:
- kebab-case only
- nested resources: `/my-feature/:id`
- action routes: `/create-my-feature`, `/my-feature-result`

---

## Checklist

- [ ] Types added to `src/types/index.ts`
- [ ] Constants (pagination size, status map) added to `src/constants/common.ts`
- [ ] Service function added to both `services.ts` and `services.mock.ts` with identical signature
- [ ] Slice created with named loading flag, try/catch/finally, global error
- [ ] Slice registered in `src/store/index.ts` (type union + spread)
- [ ] Page folder created: `pages/MyFeature/`
- [ ] `PageLayout` used as root in every page component
- [ ] Navigation guard in `useEffect` for param-dependent pages
- [ ] Barrel `index.ts` exports only page components (not sub-components)
- [ ] Route added to `src/pages/index.tsx`
