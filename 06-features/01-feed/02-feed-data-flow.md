# Feed Data Flow

## Complete Data Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Hook
    participant TQ as TanStack Query
    participant Cache
    participant Service
    participant API

    User->>Screen: Opens feed
    Screen->>Hook: useUnifiedFeed('home')
    Hook->>TQ: useInfiniteQuery(['feed', 'home'])

    TQ->>Cache: Check cache
    alt Cache Hit (fresh)
        Cache-->>TQ: Cached data
        TQ-->>Hook: Pages array
        Hook-->>Screen: Items array
        Screen->>User: Render feed
    else Cache Miss
        TQ->>Service: getHomePosts(page=1)
        Service->>API: GET /posts?page=1
        API-->>Service: { posts, next_page }
        Service-->>TQ: Normalized response
        TQ->>Cache: Store page 1
        TQ-->>Hook: Pages array
        Hook-->>Screen: Items array
        Screen->>User: Render feed with skeleton
    end

    User->>Screen: Scrolls to bottom
    Screen->>Hook: onEndReached()
    Hook->>TQ: fetchNextPage()
    TQ->>Service: getHomePosts(page=2)
    Service->>API: GET /posts?page=2
    API-->>Service: { posts, next_page }
    Service-->>TQ: Normalized response
    TQ->>TQ: Append to pages array
    TQ-->>Hook: Updated pages
    Hook-->>Screen: Updated items
    Screen->>User: More items loaded

    User->>Screen: Pull to refresh
    Screen->>Hook: onRefresh()
    Hook->>TQ: refetch()
    TQ->>Cache: Clear pages
    TQ->>Service: getHomePosts(page=1)
    Service->>API: GET /posts?page=1
    API-->>Service: Fresh data
    Service-->>TQ: Normalized response
    TQ->>TQ: Reset pages array
    TQ-->>Hook: Fresh items
    Hook-->>Screen: Refreshed items
    Screen->>User: Feed refreshed
```

## Data Flow for User Actions

When a user likes a post in the feed, the data flow is:

1. **Optimistic update**: Cache is updated immediately
2. **API call**: Like is sent to the server
3. **Rollback on error**: Cache is restored to previous state
4. **Invalidation**: Related caches are invalidated for consistency

```mermaid
flowchart LR
    LIKE[User taps Like] --> OPT[Optimistic Cache Update]
    OPT --> UI[UI shows liked state instantly]
    OPT --> API[POST /posts/like]

    API --> SUCCESS{Server response}
    SUCCESS -->|200| INVAL[Invalidate post detail cache]
    SUCCESS -->|Error| ROLLBACK[Rollback to previous state]
    ROLLBACK --> UI2[UI reverts to unliked state]
```

## Query Key Strategy for Feed

The feed query key structure enables targeted cache invalidation:

```typescript
// Query keys for different feed types
['feed', 'home']                           // Home feed
['feed', 'regional', regionId, isState]    // Regional feed
['feed', 'trending']                       // Trending feed
['feed', 'saved']                          // Saved posts
['feed', 'hashtag', tagName]               // Hashtag feed
['profile-posts', userId, tab]             // User profile posts

// Invalidation examples
queryClient.invalidateQueries({ queryKey: ['feed'] });         // All feeds
queryClient.invalidateQueries({ queryKey: ['feed', 'home'] }); // Home only
```

When a post action happens (like, comment, echo), all feed caches are updated optimistically:

```typescript
// When liking a post, update across ALL feed caches
const updateCache = (postId, updater) => {
  queryClient.setQueriesData({ queryKey: ['feed'] }, pageUpdater);
  queryClient.setQueriesData({ queryKey: ['profile-posts'] }, pageUpdater);
  queryClient.setQueriesData({ queryKey: ['post', postId] }, postUpdater);
};
```

## Infinite Scroll Mechanics

```mermaid
flowchart TD
    START[Screen renders FlashList] --> RENDER[Render items from pages array]
    RENDER --> SCROLL[User scrolls down]

    SCROLL --> THRESHOLD{Nearing bottom?<br/>onEndReachedThreshold: 0.5}
    THRESHOLD -->|Yes| FETCH[fetchNextPage]
    THRESHOLD -->|No| SCROLL

    FETCH --> CHECK{hasNextPage?}
    CHECK -->|Yes| LOADING[Show loading indicator]
    LOADING --> API[GET /posts?page=N+1]
    API --> APPEND[Append to pages array]
    APPEND --> RENDER

    CHECK -->|No| STOP[No more pages]
```

## Related Documents

- For feed overview: [Feed Overview](./01-overview.md)
- For caching strategy: [TanStack Query Cache Strategy](../../03-state-management/01-react-query-cache-strategy.md)
- For post interactions: [Post Interactions](../02-posts/03-post-interactions.md)
- For FlashList optimization: [FlashList Optimization](../../09-performance/02-flash-list-optimization.md)
