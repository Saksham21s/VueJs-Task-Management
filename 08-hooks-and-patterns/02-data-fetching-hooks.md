# Data Fetching Hooks

## Query Patterns

The application uses TanStack Query for all server state. Query hooks follow consistent patterns for fetching, pagination, and mutations.

```mermaid
flowchart TD
    QUERY[Query Hook] --> KEY[Query Key Design]
    QUERY --> FETCH[Query Function]
    QUERY --> OPTIONS[Query Options]

    KEY --> HIER[['resource', 'scope', identifier]]
    FETCH --> FN[Service call with signal]
    OPTIONS --> STALE[staleTime: 5 min]
    OPTIONS --> CACHE[gcTime: 10 min]
    OPTIONS --> RETRY[retry: 2]

    MUTATION[Mutation Hook] --> OPTIMISTIC[Optimistic Update]
    MUTATION --> INVALIDATE[Cache Invalidation]
    OPTIMISTIC --> ROLLBACK[Rollback on Error]
```

## Infinite Query Pattern

```typescript
const useInfiniteFeed = (type: string) => {
  return useInfiniteQuery({
    queryKey: ['feed', type],
    queryFn: ({ pageParam = 1, signal }) => feedService.getPosts(type, pageParam, signal),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage?.next_page ?? undefined,
    staleTime: 1000 * 60 * 3,
  });
};
```

## Query Key Design

```typescript
['feed', 'home']                  // Home feed
['feed', 'regional', regionId]    // Regional feed
['post', postId]                  // Single post
['user', userId]                  // User profile
['chat', 'inbox']                 // Chat inbox
['notifications', type]           // Notifications
```

## Related Documents

- For TanStack Query: [TanStack Query Cache Strategy](../03-state-management/01-react-query-cache-strategy.md)
- For hook overview: [Custom Hooks Overview](./01-custom-hooks-overview.md)
- For scroll management: [Scroll Management](./03-scroll-management.md)
