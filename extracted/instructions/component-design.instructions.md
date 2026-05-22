---
applyTo: "**/components/**/*.tsx"
---

# Component Design Rules: zaui-egovernment

## Smart vs Dumb Boundary

**Smart components** (connected to the Zustand store) are allowed only in:
- `components/<domain>/XxxSection.tsx` — the outermost domain component that a page embeds
- `components/layout/` — headers that display org-level data or loading state
- `components/oa/ListOA.tsx` and `OAItem.tsx`-equivalent items where the action is tightly domain-specific

**Dumb components** must own everything else. A component is dumb when it:
- Receives all data through typed props
- Emits all interactions through callback props (`onClick`, `onConfirm`, `onFollow`, `onPress`)
- Has no `useStore` call

**Rule:** never call `useStore` inside a list *item* component. Items (`FeedbackItem`, `OAItem`, `InformationGuideItem`) must receive their action callbacks as props, not pull them from the store.

## Prop Design

### Data props
Pass the full domain object as a single `data` prop when a component renders one entity:

```tsx
interface FeedbackItemProps { data: Feedback; }
interface NewsItemProps { data: Article; }
interface OrdinalNumberCardProps { schedule: ScheduleAppointment; }
```

Never destructure the domain object into individual primitive props at the call site.

### List props
All list components accept `data` + `loading`:

```tsx
interface MyListProps {
  data: MyItem[];
  loading?: boolean;  // defaults to true (skeleton visible until first load)
}
```

When `loading` is `true`, render N skeleton placeholders. When `loading` is `false` and `data.length === 0`, render `<EmptyDataContainer />`.

### Callback props
Never hardcode navigation or side effects inside dumb components. Accept callbacks instead:

```tsx
// WRONG — item decides where to navigate
const FeedbackItem = () => {
  const navigate = useNavigate();
  return <div onClick={() => navigate(`/feedbacks/${data.id}`)} />;
};

// CORRECT — caller decides
interface FeedbackItemProps {
  data: Feedback;
  onPress?: (id: number) => void;
}
```

Exception: `Section`-level smart components may call `useNavigate` when their sole job is to orchestrate navigation (e.g., `WithItemClick` HOC).

### Ref forwarding
Use `React.forwardRef` on any list or card component that a parent may need to access for scroll position or canvas capture:

```tsx
const MyList = React.forwardRef<HTMLDivElement, MyListProps>((props, ref) => (
  <Wrapper ref={ref}>...</Wrapper>
));
```

### Optional text overrides
Single-purpose display components expose one optional `*Text` or `*Label` prop with a sensible default:

```tsx
<EmptyDataContainer emptyText="Không có dữ liệu" />  // default: "Dữ liệu đang cập nhật ..."
```

## Composition Strategy

### Section → List → Item
Always build domain component trees in exactly three layers:

| Layer | Role | Store? | Example |
|---|---|---|---|
| `XxxSection` | Fetch, paginate, layout wrapper | Yes | `FeedbackSection`, `NewsSection` |
| `XxxList` | Render collection, loading/empty states | No | `FeedbackList`, `InformationGuideList` |
| `XxxItem` | Render one entity | No | `FeedbackItem`, `NewsItem` |

### Slots over configuration
Prefer a `ReactNode` slot prop over a boolean or enum config when the variation is structural:

```tsx
// CORRECT — Collapse accepts title as ReactNode
<Collapse title={<TitleContainer>...</TitleContainer>}>
  {children}
</Collapse>

// WRONG — boolean/enum flags that hardcode variants
<Collapse titleType="icon" />
```

`PageLayout.customHeader` follows the same pattern.

### HOC for cross-cutting interaction logic
Use a HOC (`WithItemClick`) to inject navigation/platform call logic into item components when the same routing behaviour applies to multiple item variants:

```tsx
export default WithItemClick(UtinityItem);   // grid layout variant
export default WithItemClick(VerticalItem);  // list layout variant
```

The HOC injects `handleClickUtinity` as a prop; the item component calls it without knowing the destination.

### Skeleton mirroring
Every item component (`XxxItem`) must have a corresponding `XxxItemSkeleton` in `components/skeleton/`. The skeleton mirrors the item's visual structure using `<TextItemSkeleton>` blocks and animated placeholder divs — no data props.

## Styling Conventions

### styled-components + twin.macro
Every component uses `styled-components` with `tw\`...\`` from `twin.macro` for Tailwind utilities:

```tsx
const Wrapper = styled.div`
  ${tw`flex items-center gap-2 bg-white`}
`;
```

Never use Tailwind `className` strings directly on a component's root element unless the component is a thin wrapper over a ZMP primitive that already uses className.

### Transient props (dollar prefix)
When passing variant props to styled components that must not reach the DOM, use the `$` prefix:

```tsx
const StyledPage = styled(Page)`
  ${({ $bg }: { $bg?: string }) => $bg ? `background-color: ${$bg};` : ""}
`;

// Usage
<StyledPage $bg={bg} />
```

### Design tokens
Use Tailwind design tokens defined in `tailwind.config.js`, not hardcoded hex values:

```tsx
${tw`text-text_2 bg-devider_1 bg-icon_bg bg-ui_bg`}  // CORRECT
style={{ color: "#767A7F" }}                           // WRONG (use only for dynamic values)
```

Dynamic colours that cannot be expressed as a static token may use inline `style` but must be documented.

### ZMP Box for spacing
Use ZMP's `<Box>` component with `p`, `m`, `flex`, `flexDirection` props for layout spacing. Do not create a styled wrapper solely to add padding/margin.

## Coupling Issues to Avoid

| Anti-pattern | Correct alternative |
|---|---|
| `useNavigate` inside a list item | Accept `onPress?: (id) => void` callback |
| `useStore(state => state.setError)` inside a generic UI component | Accept `onError?: (message: string) => void` |
| Platform API (`openWebView`, `openPhone`) called directly in items | Inject via HOC or callback prop |
| Store action (`followOA`, `createSchedule`) called directly in item | Pass action as `onFollow`, `onSubmit` etc. |
| Hardcoded route string inside a component | Caller passes destination or uses HOC |
