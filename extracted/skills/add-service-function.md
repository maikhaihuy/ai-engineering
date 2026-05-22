# Skill: Add a Service Function

## Goal
Add a new API operation as a typed async function in both the real HTTP layer (`services.ts`) and the mock layer (`services.mock.ts`) with identical exported interfaces and normalized return types.

## When to Use
- A new API endpoint needs to be called from a store slice.
- An existing API operation is missing from the service layer.
- You are implementing any new data fetching or mutation.

## Workflow

### 1. Define the params and response interfaces

Define these once. They are shared by both `services.ts` and `services.mock.ts`.

```ts
export interface GetMyItemsParams {
  organizationId: string;
  page?: number;
  limit?: number;
}

// Only needed if the raw API shape differs from the domain type
interface GetMyItemsResponse {
  current: number;
  data: (Omit<MyItem, "createdAt"> & { createdAt: number })[];
  pageSize: number;
  total: number;
}
```

### 2. Implement in `services.ts` (real HTTP)

```ts
// src/service/services.ts
export const getMyItems = async (params: GetMyItemsParams): Promise<MyItems> => {
  const { organizationId, limit = TOTAL_MY_ITEMS_PER_PAGE, page = 1 } = params;

  const url = generatePath(API.GET_MY_ITEMS, { id: organizationId });

  const data = await request<GetMyItemsResponse>("GET", url, { page, pageSize: limit });

  // Normalize: coerce types, reshape to domain type
  return {
    items: data.data?.map(item => ({
      ...item,
      id: item.id?.toString(),          // number → string if needed
      createdAt: new Date(item.createdAt), // timestamp → Date
    })),
    page: data.current,
    total: data.total,
    currentPageSize: data.pageSize,
  };
};
```

### 3. Implement in `services.mock.ts` (mock)

Identical signature, resolves from `db.json` with a `setTimeout` delay.

```ts
// src/service/services.mock.ts
export const getMyItems = async (params: GetMyItemsParams): Promise<MyItems> => {
  const items: MyItems = {
    items: db.myItems.map(item => ({
      ...item,
      createdAt: new Date(item.createdAt),
    })),
    total: db.myItems.length,
    currentPageSize: db.myItems.length,
    page: 0,
  };

  return new Promise(resolve => {
    setTimeout(() => resolve(items), 300);
  });
};
```

### 4. Add the endpoint constant

```ts
// src/constants/common.ts
export const API = {
  // existing...
  GET_MY_ITEMS: "/get_my_items_api",
};

export const TOTAL_MY_ITEMS_PER_PAGE = 10;
```

### 5. Add mock data to `db.json` (if needed)

```json
// src/mock/db.json
{
  "myItems": [
    { "id": 1, "title": "Mock item", "createdAt": 1700000000000 }
  ]
}
```

## Constraints
- The exported function name and signature MUST be identical between `services.ts` and `services.mock.ts`.
- All type normalization (date coercion, ID casting, field renaming) MUST happen inside `services.ts`. The store MUST receive clean domain types.
- Mock implementations MUST use `new Promise(resolve => setTimeout(() => resolve(...), N))`. `Promise.resolve()` without a delay is insufficient for realistic loading state testing.
- `request<T>()` MUST be the only HTTP mechanism in `services.ts`. Direct `fetch` calls are forbidden.
- For POST/PUT/PATCH endpoints, pass the body as the third argument to `request()`. For GET, pass query params.
- Error propagation: do not catch inside the service function. Let errors bubble to the slice's `catch` block.

## Example

### POST endpoint

```ts
// services.ts
export interface CreateFeedbackParams {
  organizationId: string;
  title: string;
  content: string;
  imageUrls?: string[];
  typeId: number;
}

export const createFeedback = async (
  params: CreateFeedbackParams,
): Promise<void> => {
  await request<void>("POST", API.FEEDBACK, params);
};

// services.mock.ts
export const createFeedback = async (
  params: CreateFeedbackParams,
): Promise<void> =>
  new Promise(resolve => {
    setTimeout(() => resolve(), 400);
  });
```

### URL with path parameter

```ts
// services.ts — using generatePath for /articles/:id
const url = generatePath(API.GET_ARTICLES, { id: organizationId });
const data = await request<GetArticlesResponse>("GET", url, { page, pageSize: limit });
```
