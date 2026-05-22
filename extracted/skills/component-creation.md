# Skill: Create a Reusable Component (zaui-egovernment)

Use this skill when adding a new shared component to `src/components/`. Follow the steps matching your component type.

---

## Decide: which layer does your component belong to?

| If your component… | Layer | Folder |
|---|---|---|
| Fetches data from the store and orchestrates a full domain section | Smart Section | `components/<domain>/XxxSection.tsx` |
| Renders a list from props with loading/empty states | Dumb List | `components/<domain>/XxxList.tsx` |
| Renders one domain entity from props | Dumb Item | `components/<domain>/XxxItem.tsx` |
| Wraps a ZMP primitive with consistent app styling | Customized Primitive | `components/customized/` |
| Renders a placeholder while data is loading | Skeleton | `components/skeleton/` |
| Is a self-contained UI utility (collapse, date-picker, etc.) | UI Utility | `components/<utility-name>/` |
| Handles cross-cutting interaction (navigation, phone call, webview) | HOC | `components/<domain>/WithXxx.tsx` |

---

## Template A — Smart Section

A Section fetches its own data from the store. It is used directly inside a page component.

```tsx
// components/myDomain/MyDomainSection.tsx
import React, { useEffect } from "react";
import { useStore } from "@store";
import { TOTAL_MY_ITEMS_PER_PAGE } from "@constants/common";
import InfiniteScroll from "react-infinite-scroll-component";
import MyDomainList from "./MyDomainList";

const MyDomainSection: React.FC = () => {
  const { id: orgId } = useStore(state => state.organization) || { id: "" };
  const [items, getItems, loading] = useStore(state => [
    state.myItems,
    state.getMyItems,
    state.gettingMyItems,
  ]);

  const { items: data = [], total = 0, page = 0 } = items || {};
  const hasMore = data.length < total;

  useEffect(() => {
    if (orgId && !items) {
      getItems({ organizationId: orgId, page: 0, limit: TOTAL_MY_ITEMS_PER_PAGE });
    }
  }, [orgId]);

  const handleLoadMore = () => {
    if (!orgId) return;
    getItems({ organizationId: orgId, page: page + 1, limit: TOTAL_MY_ITEMS_PER_PAGE });
  };

  return (
    <InfiniteScroll
      dataLength={data.length}
      next={handleLoadMore}
      hasMore={hasMore}
      loader={null}
      scrollableTarget="page-id"   // ← must match PageLayout id prop
    >
      <MyDomainList data={data} loading={loading} />
    </InfiniteScroll>
  );
};

export default MyDomainSection;
```

Rules:
- One `useEffect` guarded by `orgId && !items` to avoid redundant fetches.
- Pass `loading` down to the List component — never render skeletons inside a Section.
- `scrollableTarget` must match the `id` passed to `<PageLayout>` on the page that hosts this section.

---

## Template B — Dumb List

A List renders a collection, its loading skeletons, and its empty state.

```tsx
// components/myDomain/MyDomainList.tsx
import React from "react";
import styled from "styled-components";
import tw from "twin.macro";
import { EmptyDataContainer } from "@components/common";
import { MyDomainItemSkeleton } from "@components/skeleton";
import { MyItem } from "@dts";
import MyDomainItem from "./MyDomainItem";

export interface MyDomainListProps {
  data: MyItem[];
  loading?: boolean;            // default true — skeletons visible until first load
  onItemPress?: (id: number) => void;
}

const Wrapper = styled.div`
  ${tw`bg-ui_bg`}
`;

const EmptyWrapper = styled.div`
  ${tw`h-[94vh]`}
`;

const Hr = styled.div`
  ${tw`border-b-[1.5px] border-[#F4F5F6]`}
`;

const MyDomainList = React.forwardRef<HTMLDivElement, MyDomainListProps>(
  ({ data, loading = true, onItemPress }, ref) => (
    <Wrapper ref={ref}>
      {data.map((item, index) => (
        <div key={`my-item-${item.id}`}>
          <MyDomainItem data={item} onPress={onItemPress} />
          {index !== data.length - 1 && <Hr />}
        </div>
      ))}

      {loading
        ? [...Array(5)].map((_, i) => (
            <MyDomainItemSkeleton key={`skeleton-${i}`} />
          ))
        : data.length === 0
        ? <EmptyWrapper><EmptyDataContainer /></EmptyWrapper>
        : null}
    </Wrapper>
  )
);

export default MyDomainList;
```

Rules:
- Always `React.forwardRef` — the parent Section or page may need a ref for scroll/canvas.
- Render skeletons when `loading === true`, regardless of whether `data` is empty.
- Render `<EmptyDataContainer />` only when `loading === false && data.length === 0`.
- Pass interaction callbacks (`onItemPress`) through from list to item — do not pull from store here.

---

## Template C — Dumb Item

An Item renders one domain entity. It never calls `useStore` or `useNavigate`.

```tsx
// components/myDomain/MyDomainItem.tsx
import React from "react";
import styled from "styled-components";
import tw from "twin.macro";
import { Box } from "zmp-ui";
import { MyItem } from "@dts";
import { DateTime } from "@utils";

export interface MyDomainItemProps {
  data: MyItem;
  onPress?: (id: number) => void;   // caller decides what happens on click
}

const Container = styled(Box)`
  ${tw`bg-white p-4`}
`;

const Title = styled.div`
  ${tw`font-medium text-[#141414]`}
`;

const SubText = styled.div`
  ${tw`text-text_2 text-[12px]`}
`;

const MyDomainItem: React.FC<MyDomainItemProps> = ({ data, onPress }) => (
  <Container onClick={() => onPress?.(data.id)}>
    <Title>{data.title}</Title>
    <SubText>{DateTime.formatDate(data.createdAt ?? new Date())}</SubText>
  </Container>
);

export default MyDomainItem;
```

Rules:
- Never import `useNavigate`, `useStore`, or any service/platform API.
- Interaction is always an optional callback prop (`onPress`, `onFollow`, `onDelete`).
- Format dates/numbers using `@utils` helpers, not inline logic.

---

## Template D — Skeleton

A Skeleton mirrors the item's visual structure using animated placeholder blocks.

```tsx
// components/skeleton/MyDomainItemSkeleton.tsx
import React from "react";
import styled from "styled-components";
import tw from "twin.macro";
import { Box } from "zmp-ui";
import TextItemSkeleton from "./TextSketeton";   // ← always the base primitive

const Wrapper = styled.div`
  ${tw``}
  &:not(:first-child) {
    margin-top: 16px;
  }
`;

const MyDomainItemSkeleton: React.FC = () => (
  <Wrapper>
    <Box p={4}>
      <TextItemSkeleton height={20} />          {/* mirrors title */}
      <Box mt={1}>
        <TextItemSkeleton height={14} width={120} />  {/* mirrors subtext */}
      </Box>
    </Box>
  </Wrapper>
);

export default MyDomainItemSkeleton;
```

Rules:
- No props — skeletons are always zero-configuration.
- Use `TextItemSkeleton` (from `skeleton/`) as the only building block for text-shaped blocks.
- Use inline styled divs with `${tw\`bg-devider_1 animate-pulse rounded\`}` for image/avatar-shaped blocks.
- Export from `components/skeleton/index.ts`.

---

## Template E — Customized Primitive

A thin styled wrapper around a ZMP component to apply app-wide visual defaults.

```tsx
// components/customized/MyInput.tsx
import React, { forwardRef } from "react";
import styled from "styled-components";
import tw from "twin.macro";
import { Input } from "zmp-ui";
import type { InputProps } from "zmp-ui/input";

const StyledInput = styled(Input)`
  ${tw`bg-ng_10 border-0`}
`;

const AppInput: React.FC<InputProps> = forwardRef((props, ref) => (
  <StyledInput {...props} ref={ref} />
));

export default AppInput;
```

Rules:
- Spread all original props (`{...props}`) — never restrict or override the base API.
- Forward refs for all input-like components.
- Export from `components/customized/index.tsx`.
- Name with `App` prefix to avoid collision with ZMP imports: `AppButton`, `AppInput`.

---

## Template F — HOC for interaction logic

A HOC injects platform-specific side effects (navigation, phone calls, webview) as a `handleClickXxx` prop.

```tsx
// components/myDomain/WithMyItemClick.tsx
import React, { ComponentType } from "react";
import { useNavigate } from "zmp-ui";

function WithMyItemClick<T>(Component: ComponentType<T & { onPress?: () => void }>) {
  return (props: T) => {
    const navigate = useNavigate();

    const handlePress = () => {
      // routing logic here — isolated from the item component
      navigate("/my-destination", { animate: true, direction: "forward" });
    };

    return <Component {...props} onPress={handlePress} />;
  };
}

export default WithMyItemClick;
```

Rules:
- The wrapped component must be otherwise dumb (no `useNavigate` of its own).
- The HOC is responsible for ALL side effects that vary by deployment context.
- Export the HOC-wrapped component as the default, not the bare component.

---

## Barrel exports

After creating any component, add its export to the nearest `index.ts`:

```ts
// components/myDomain/index.ts
export { default as MyDomainSection } from "./MyDomainSection";
export { default as MyDomainList } from "./MyDomainList";
export { default as MyDomainItem } from "./MyDomainItem";

// components/skeleton/index.ts
export { default as MyDomainItemSkeleton } from "./MyDomainItemSkeleton";

// components/index.ts  (add domain re-export if new domain)
export * from "./myDomain";
```

---

## Checklist

- [ ] Correct layer chosen (Section / List / Item / Customized / Skeleton / HOC)
- [ ] Dumb components have zero `useStore` / `useNavigate` calls
- [ ] List accepts `data[]` + `loading?: boolean`
- [ ] List renders skeletons when loading, `EmptyDataContainer` when empty
- [ ] Item accepts full domain object as single `data` prop
- [ ] Interaction is a callback prop, not inline navigate/store call
- [ ] `React.forwardRef` added to List and Card components
- [ ] Skeleton created for every new Item, added to `components/skeleton/`
- [ ] Styled with `styled-components` + `tw\`...\`` (no raw className strings on styled roots)
- [ ] Transient props use `$` prefix
- [ ] Design tokens used instead of raw hex values (except dynamic values)
- [ ] Barrel `index.ts` updated at domain and root levels
