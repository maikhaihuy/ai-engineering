# Skill: Add a Full Feature

## Goal
Scaffold a complete vertical slice — from domain types through service, store slice, component tree, page, and route — following all project conventions in the correct dependency order.

## When to Use
- Adding any new domain feature that involves data fetching and a dedicated page.
- Extending the app with a new list, detail, form, or result screen.
- Anytime more than one layer (service + slice + page) must be created together.

## Workflow

The layers must be created in this exact order to respect import dependencies.

```
Types → Constants → Service (real + mock) → Slice → Store registration
→ Component tree (Item → Skeleton → List → Section) → Page → Route
```

---

### Step 1 — Types (`src/types/index.ts`)

Add the domain entity and its paginated collection shape.

```ts
export type Permit = {
  id: number;
  title: string;
  status: PermitStatus;
  createdAt: Date;
  expiresAt?: Date;
};

export type PermitStatus = "active" | "expired" | "revoked";

export type Permits = {
  total: number;
  permits: Permit[];
  page: number;
  currentPageSize: number;
};
```

---

### Step 2 — Constants (`src/constants/common.ts`)

```ts
export const API = {
  // existing...
  GET_PERMITS: "/permits_api",
};

export const TOTAL_PERMITS_PER_PAGE = 10;

export const PERMIT_STATUS = {
  ACTIVE: "active",
  EXPIRED: "expired",
  REVOKED: "revoked",
} as const;
```

---

### Step 3 — Service functions (`services.ts` + `services.mock.ts`)

See the **add-service-function** skill for full details.

```ts
// Both files — identical interface
export interface GetPermitsParams {
  organizationId: string;
  page?: number;
  limit?: number;
}
export const getPermits = async (params: GetPermitsParams): Promise<Permits> => { ... };
```

---

### Step 4 — Store slice (`src/store/permitSlice.ts`)

See the **add-store-slice** skill for full details.

```ts
export interface PermitSlice {
  permits?: Permits;
  permitDetail?: Permit;
  gettingPermits: boolean;
  gettingPermitDetail: boolean;
  getPermits: (params: { page: number; limit: number }) => Promise<void>;
  getPermitDetail: (params: { id: number }) => Promise<void>;
}
```

---

### Step 5 — Register slice (`src/store/index.ts`)

```ts
import createPermitSlice, { PermitSlice } from "./permitSlice";

type State = /* existing */ & PermitSlice;

export const useStore = create<State>()(
  devtools((...a) => ({
    // existing...
    ...createPermitSlice(...a),
  }))
);
```

---

### Step 6 — Component tree

Create files in this order: Item → Skeleton → List → Section.

**`src/components/permit/PermitItem.tsx`** (dumb)
```tsx
export interface PermitItemProps {
  data: Permit;
  onPress?: (id: number) => void;
}
const PermitItem: React.FC<PermitItemProps> = ({ data, onPress }) => (
  <Container onClick={() => onPress?.(data.id)}>
    <Title>{data.title}</Title>
    <StatusBadge status={data.status} />
  </Container>
);
export default PermitItem;
```

**`src/components/skeleton/PermitItemSkeleton.tsx`** (zero props)
```tsx
const PermitItemSkeleton: React.FC = () => (
  <Wrapper>
    <Box p={4}>
      <TextItemSkeleton height={20} />
      <Box mt={1}><TextItemSkeleton height={14} width={100} /></Box>
    </Box>
  </Wrapper>
);
export default PermitItemSkeleton;
```

**`src/components/permit/PermitList.tsx`** (dumb + forwardRef)
```tsx
const PermitList = React.forwardRef<HTMLDivElement, PermitListProps>(
  ({ data, loading = true, onItemPress }, ref) => (
    <Wrapper ref={ref}>
      {data.map((item, i) => (
        <div key={`permit-${item.id}`}>
          <PermitItem data={item} onPress={onItemPress} />
          {i < data.length - 1 && <Hr />}
        </div>
      ))}
      {loading
        ? [...Array(5)].map((_, i) => <PermitItemSkeleton key={i} />)
        : data.length === 0
        ? <EmptyWrapper><EmptyDataContainer /></EmptyWrapper>
        : null}
    </Wrapper>
  )
);
```

**`src/components/permit/PermitSection.tsx`** (smart + InfiniteScroll)
```tsx
const PermitSection: React.FC = () => {
  const { id: orgId } = useStore(state => state.organization) || { id: "" };
  const [permits, getPermits, loading] = useStore(state => [
    state.permits, state.getPermits, state.gettingPermits,
  ]);
  const { permits: data = [], total = 0, page = 0 } = permits || {};

  useEffect(() => {
    if (orgId && !permits) getPermits({ page: 0, limit: TOTAL_PERMITS_PER_PAGE });
  }, [orgId]);

  return (
    <InfiniteScroll
      dataLength={data.length}
      next={() => getPermits({ page: page + 1, limit: TOTAL_PERMITS_PER_PAGE })}
      hasMore={data.length < total}
      loader={null}
      scrollableTarget="permits-page"
    >
      <PermitList data={data} loading={loading} />
    </InfiniteScroll>
  );
};
```

**Update barrels:**
```ts
// src/components/permit/index.ts
export { default as PermitSection } from "./PermitSection";
export { default as PermitList } from "./PermitList";
export { default as PermitItem } from "./PermitItem";

// src/components/skeleton/index.ts — add:
export { default as PermitItemSkeleton } from "./PermitItemSkeleton";

// src/components/index.ts — add:
export * from "./permit";
```

---

### Step 7 — Page (`src/pages/Permit/`)

```
pages/Permit/
  PermitPage.tsx
  PermitDetailPage.tsx   (if needed)
  index.ts
```

```tsx
// PermitPage.tsx
const PermitPage: React.FC = () => (
  <PageLayout title="Giấy phép" id="permits-page">
    <PermitSection />
  </PageLayout>
);

// PermitDetailPage.tsx
const PermitDetailPage: React.FC = () => {
  const { id } = useParams();
  const navigate = useNavigate();
  const [permit, getPermitDetail] = useStore(state => [
    state.permitDetail, state.getPermitDetail,
  ]);

  useEffect(() => {
    if (!id) navigate("/", { animate: false, replace: true });
    else getPermitDetail({ id: Number(id) });
  }, [id]);

  return (
    <PageLayout title="Chi tiết giấy phép">
      {permit && <PermitDetail permit={permit} />}
    </PageLayout>
  );
};

// index.ts
export { default as PermitPage } from "./PermitPage";
export { default as PermitDetailPage } from "./PermitDetailPage";
```

---

### Step 8 — Route (`src/pages/index.tsx`)

```tsx
import { PermitPage, PermitDetailPage } from "./Permit";

<Route path="/permits" element={<PermitPage />} />
<Route path="/permits/:id" element={<PermitDetailPage />} />
```

---

## Constraints
- Steps MUST be executed in order. Importing a slice before its type exists, or a component before its skeleton exists, causes build errors.
- Service functions MUST be added to both `services.ts` and `services.mock.ts` before the slice imports them.
- The Section component's `scrollableTarget` MUST match the `id` prop on `<PageLayout>`.
- A Skeleton MUST exist before the List is implemented.
- `PermitItem` MUST NOT call `useStore` or `useNavigate`. Those belong in `PermitSection` or a HOC.
- Barrel exports MUST be updated at the domain `index.ts`, `skeleton/index.ts`, and root `components/index.ts`.
- Route paths MUST be kebab-case.

## Checklist
- [ ] Domain type and paginated collection type added to `src/types/index.ts`
- [ ] API constant and page-size constant added to `src/constants/common.ts`
- [ ] Status constant object added to `src/constants/common.ts` (if applicable)
- [ ] Service function added to `services.ts` with response normalization
- [ ] Service function added to `services.mock.ts` with setTimeout delay
- [ ] Mock data added to `src/mock/db.json`
- [ ] Slice file created with loading flags and try/catch/finally
- [ ] Slice registered in `store/index.ts` (type union + spread)
- [ ] PermitItem created (dumb, callback props)
- [ ] PermitItemSkeleton created (zero props, mirrors item layout)
- [ ] PermitList created (forwardRef, loading/empty handling)
- [ ] PermitSection created (smart, InfiniteScroll, orgId guard)
- [ ] All barrel exports updated
- [ ] Page folder created with PageLayout root
- [ ] Navigation guard in detail page useEffect
- [ ] Route added to `src/pages/index.tsx`
