# Skill: Apply Core Patterns

## Goal
Apply the ten repeated engineering decisions as concrete implementation patterns whenever generating or modifying code in this codebase.

## When to Use
- Before writing any new file: check which patterns apply to the layer being created.
- When reviewing AI-generated code before proposing it to the user.
- When a user asks to "add X" without specifying how — use these patterns to fill the gaps.

---

## Pattern 1 — Barrel Export Chain

**Trigger:** Creating any new component, page, or service export.

**Apply:**
```ts
// 1. Local barrel (e.g., components/myDomain/index.ts)
export { default as MySection } from "./MySection";
export { default as MyList } from "./MyList";
export { default as MyItem } from "./MyItem";

// 2. Skeleton barrel (components/skeleton/index.ts) — add:
export { default as MyItemSkeleton } from "./MyItemSkeleton";

// 3. Root barrel (components/index.ts) — add if new domain:
export * from "./myDomain";
```

**Check:** After every file creation, ask: "is this reachable via its barrel?" If not, the barrel is incomplete.

---

## Pattern 2 — Async Action Triple

**Trigger:** Writing any async store action.

**Apply — always this exact structure, no variations:**
```ts
myAction: async (params) => {
  set(state => ({ ...state, gettingMyThing: true }));        // 1. flag on
  try {
    const data = await myService(params);                    // 2. call service
    set(state => ({ ...state, myThing: data }));             // 3. store result
  } catch {
    set(state => ({                                          // 4. global error
      ...state,
      error: { message: "Đã có lỗi xảy ra, vui lòng thử lại sau!" },
    }));
  } finally {
    set(state => ({ ...state, gettingMyThing: false }));     // 5. flag off
  }
},
```

**Name the flag:** `getting*` for reads, `creating*` for mutations, `searching*` for queries.

---

## Pattern 3 — Service Normalization Pair

**Trigger:** Adding any new API call.

**Apply — services.ts:**
```ts
export const getMyThings = async (params: GetMyThingsParams): Promise<MyThings> => {
  const raw = await request<RawMyThingsResponse>("GET", API.GET_MY_THINGS, params);
  return {
    items: raw.data?.map(item => ({
      ...item,
      id: item.id?.toString(),            // number → string
      createdAt: new Date(item.createdAt), // timestamp → Date
    })),
    page: raw.current,
    total: raw.total,
    currentPageSize: raw.pageSize,
  };
};
```

**Apply — services.mock.ts (identical signature, mock data):**
```ts
export const getMyThings = async (params: GetMyThingsParams): Promise<MyThings> =>
  new Promise(resolve => {
    setTimeout(() => resolve({ items: db.myThings.map(...), total: ..., page: 0, currentPageSize: ... }), 300);
  });
```

**Rule:** If the function exists in one file, it must exist in the other. Check both before finishing.

---

## Pattern 4 — Paginated Type + Constant Pair

**Trigger:** Adding any list-type domain entity.

**Apply — types/index.ts:**
```ts
export type MyThing = {
  id: number;
  title: string;
  status: MyThingStatus;
  createdAt: Date;
};

export type MyThingStatus = "active" | "archived";  // string literal union, not enum

export type MyThings = {                             // canonical pagination shape
  total: number;
  items: MyThing[];                                  // always "items" — not "data", "results", etc.
  page: number;
  currentPageSize: number;
};
```

**Apply — constants/common.ts:**
```ts
export const MY_THING_STATUS = {                     // mirrors the union for runtime use
  ACTIVE: "active",
  ARCHIVED: "archived",
} as const;

export const TOTAL_MY_THINGS_PER_PAGE = 10;
```

---

## Pattern 5 — Three-Layer Component Tree

**Trigger:** Building any domain UI feature.

**Decision order:** Item (dumb leaf) → Skeleton (zero props) → List (dumb middle) → Section (smart root).

**Dumb Item — template:**
```tsx
interface MyItemProps {
  data: MyThing;
  onPress?: (id: number) => void;   // callback, not navigate()
}
const MyItem: React.FC<MyItemProps> = ({ data, onPress }) => (
  <Container onClick={() => onPress?.(data.id)}>
    <Title>{data.title}</Title>
  </Container>
);
```

**Skeleton — template:**
```tsx
const MyItemSkeleton: React.FC = () => (   // zero props
  <Wrapper>
    <Box p={4}>
      <TextItemSkeleton height={20} />
      <Box mt={1}><TextItemSkeleton height={14} width={120} /></Box>
    </Box>
  </Wrapper>
);
```

**List — template:**
```tsx
const MyList = React.forwardRef<HTMLDivElement, { data: MyThing[]; loading?: boolean; onItemPress?: (id: number) => void }>(
  ({ data, loading = true, onItemPress }, ref) => (
    <Wrapper ref={ref}>
      {data.map((item, i) => (
        <div key={`my-thing-${item.id}`}>
          <MyItem data={item} onPress={onItemPress} />
          {i < data.length - 1 && <Hr />}
        </div>
      ))}
      {loading
        ? [...Array(5)].map((_, i) => <MyItemSkeleton key={i} />)
        : data.length === 0 ? <EmptyWrapper><EmptyDataContainer /></EmptyWrapper> : null}
    </Wrapper>
  )
);
```

**Section — template:**
```tsx
const MySection: React.FC = () => {
  const { id: orgId } = useStore(state => state.organization) || { id: "" };
  const [things, getThings, loading] = useStore(state => [
    state.myThings, state.getMyThings, state.gettingMyThings,
  ]);
  const { items: data = [], total = 0, page = 0 } = things || {};

  useEffect(() => {
    if (orgId && !things) getThings({ page: 0, limit: TOTAL_MY_THINGS_PER_PAGE });
  }, [orgId]);

  return (
    <InfiniteScroll dataLength={data.length} next={() => getThings({ page: page + 1, limit: TOTAL_MY_THINGS_PER_PAGE })}
      hasMore={data.length < total} loader={null} scrollableTarget="host-page-id">
      <MyList data={data} loading={loading} />
    </InfiniteScroll>
  );
};
```

---

## Pattern 6 — State Scoping Decision Tree

**Trigger:** Any time you need to store a value. Ask these questions in order:

```
Is this derived from a URL param?
  YES → read from useParams / useSearchParams. Do not copy to state.

Is this server data or shared across pages?
  YES → Zustand store slice.

Is this a form input or a UI step toggle (e.g., form → success)?
  YES → local useState in the page or sub-component.

Is this an error from an async operation?
  YES → store.setError(). Never local state.
```

---

## Pattern 7 — Cross-Cutting via HOC

**Trigger:** Two or more item variants share the same navigation or platform-call behaviour.

**Apply:**
```ts
function WithMyItemClick<T>(Component: ComponentType<T & { onPress?: () => void }>) {
  return (props: T) => {
    const navigate = useNavigate();
    const handlePress = () => navigate("/destination", { animate: true, direction: "forward" });
    return <Component {...props} onPress={handlePress} />;
  };
}

export default WithMyItemClick(MyItemGridVariant);  // variant 1
export default WithMyItemClick(MyItemListVariant);  // variant 2
```

The items themselves have no `useNavigate`. The HOC is the only place the route appears.

---

## Pre-Commit Checklist

Before proposing any generated code, verify:

- [ ] All new types are in `types/index.ts` and imported via `@dts`
- [ ] New status type has a mirrored constant in `constants/common.ts`
- [ ] New list type uses the `{ total, items[], page, currentPageSize }` shape
- [ ] Service function added to both `services.ts` and `services.mock.ts`
- [ ] Mock uses `setTimeout`, not bare `Promise.resolve()`
- [ ] Async action has named loading flag + try/catch/finally
- [ ] No `useStore` / `useNavigate` in Item or List components
- [ ] Every Item has a Skeleton
- [ ] All barrels updated (domain, skeleton, root)
- [ ] No `try/catch` in page or component files
- [ ] State scoping follows the decision tree (P6 above)
