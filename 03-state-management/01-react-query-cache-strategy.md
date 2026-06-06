# TanStack Query Cache Strategy

## The Philosophy

TanStack Query is the server state management backbone of the application. It handles all data that originates from the server -- posts, users, notifications, messages, comments. The key insight is that **server state is fundamentally different from client state**:

| Property | Server State | Client State |
|----------|-------------|--------------|
| Source of truth | The server/database | The client's local state |
| Freshness | Data can become stale at any time | Data is always current |
| Consistency | Must be synchronized across devices | Local to one device |
| Network dependency | Requires network to update | Works offline natively |
| Persistence | Stored on the server | Stored in local storage |

TanStack Query handles all the complexities that come with server state: caching, background refetching, stale data detection, retry on failure, pagination, and optimistic updates.

## QueryClient Configuration

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,    // 5 minutes
      gcTime: 1000 * 60 * 10,       // 10 minutes
      retry: 2,                       // Retry failed requests twice
      refetchOnWindowFocus: false,    // Not applicable for mobile
      networkMode: 'offlineFirst',    // Show cached data when offline
    },
  },
});
```

### Why These Values?

**staleTime: 5 minutes**

Stale time determines how long data is considered "fresh" before TanStack Query triggers a background refetch. Five minutes is a sweet spot for social media data:

- Too short (30 seconds): Excessive network requests drain battery and bandwidth
- Too long (30 minutes): Users see outdated content
- 5 minutes: Balances freshness with efficiency. Users rarely notice 5-minute-old data in a social feed, and the app refreshes when they pull-to-refresh anyway.

**gcTime: 10 minutes**

Garbage collection time determines how long data stays in the cache after the component that used it unmounts. Ten minutes covers the typical browse-and-return pattern:

- User navigates from Feed to Post Detail to Profile and back to Feed within 10 minutes: all caches are still warm
- User leaves the app for over 10 minutes: caches are evicted, fresh data is fetched on return

**retry: 2**

Mobile networks are unreliable. Brief dropouts are common. Two retries handle:
- First retry: Covers brief network blips (1-2 seconds)
- Second retry: Covers slightly longer interruptions (5-10 seconds)
- Beyond two retries: Something is fundamentally wrong -- fail fast and show an error

**refetchOnWindowFocus: false**

This option is useful for web apps where users switch tabs and come back. In mobile apps, this does not apply because:
- Users do not switch between mobile "tabs" like browser tabs
- The app uses pull-to-refresh for manual refresh
- Background refetching on app resume is handled separately

**networkMode: 'offlineFirst'**

When offline, TanStack Query returns cached data instead of throwing an error. This is critical for mobile apps where connectivity is intermittent. The app shows the last known data with silent background refetching when connectivity returns.

## Query Key Convention

Query keys follow a hierarchical pattern that allows targeted invalidation. The first element is the resource name, and subsequent elements narrow the scope.

```typescript
// Feed queries
['feed', 'home']                          // Home feed
['feed', 'regional', regionId, isState]   // Regional feed
['feed', 'trending']                      // Trending/popular
['feed', 'saved']                         // Saved posts
['feed', 'hashtag', tagName]              // Hashtag feed

// Post queries
['post', postId]                          // Single post detail
['post', postId, 'comments']              // Post comments

// User queries
['user', userId]                          // User profile
['user', 'counts']                        // User counts (notifications, messages)
['user', userId, 'posts']                 // User's posts

// Profile queries
['profile', userId, 'posts']              // Profile posts grid
['profile', userId, 'images']             // Profile images tab
['profile', userId, 'videos']             // Profile videos tab

// Chat queries
['chat', 'inbox']                         // Message inbox
['chat', userId, 'messages']              // Individual chat messages

// Notification queries
['notifications', 'all']                  // All notifications
['notifications', 'new']                  // Unread notifications
['notifications', 'new', 'count']         // Unread count only

// Lookup data
['regions']                               // Region list
['interests']                             // Interest categories
['trending', 'hashtags', regionId]        // Trending hashtags per region
```

### Why Hierarchical Keys?

Hierarchical keys enable **targeted cache invalidation**:

```typescript
// Invalidate ALL feed caches (home, regional, trending)
queryClient.invalidateQueries({ queryKey: ['feed'] });

// Invalidate only the home feed
queryClient.invalidateQueries({ queryKey: ['feed', 'home'] });

// Invalidate all caches for a specific user
queryClient.invalidateQueries({ queryKey: ['user', userId] });
```

This is essential for the optimistic update pattern where a single user action (like liking a post) must update the cache in multiple places simultaneously.

## Infinite Query Pattern

The app uses `useInfiniteQuery` for all paginated lists. This is a fundamental pattern for the feed system.

```typescript
const useUnifiedFeed = (type: string = 'home', params: any = {}) => {
  const queryKey = ['feed', type, ...(type === 'regional' ? [params.regionId, params.isState] : [])];

  const query = useInfiniteQuery({
    queryKey,
    queryFn: ({ pageParam = 1, signal }) => {
      switch (type) {
        case 'trending': return feedService.getPopularPosts(pageParam, signal);
        case 'saved': return feedService.getSavedPosts(pageParam, signal);
        case 'regional': return regionalService.getRegionalFeed(
          params.regionId, params.isState, pageParam, signal
        );
        default: return feedService.getHomePosts(pageParam, signal);
      }
    },
    initialPageParam: 1,
    getNextPageParam: (lastPage) => {
      const nextParam = lastPage?.next_page ?? lastPage?.data?.next_page;
      if (nextParam && !isNaN(Number(nextParam))) {
        return Number(nextParam);
      }
      return undefined; // No more pages
    },
    staleTime: 1000 * 60 * 3,  // Feed data refreshes faster (3 min)
  });

  // Flatten paginated pages into a single array
  const items = useMemo(() => {
    return query.data?.pages?.flatMap(page => {
      if (Array.isArray(page.data)) return page.data;
      if (page.data && Array.isArray(page.data.data)) return page.data.data;
      if (Array.isArray(page.posts)) return page.posts;
      if (page.data && Array.isArray(page.data.posts)) return page.data.posts;
      return [];
    }) || [];
  }, [query.data]);

  return { items, isLoading: query.isLoading, ... };
};
```

### How Infinite Query Works

```mermaid
sequenceDiagram
    participant Screen
    participant TQ as TanStack Query
    participant Cache
    participant API

    Screen->>TQ: useInfiniteQuery(['feed', 'home'])
    TQ->>Cache: Check cache
    alt Cache miss
        TQ->>API: GET /posts?page=1
        API-->>TQ: Page 1 data + next_page: 2
        TQ->>Cache: Store page 1
        TQ-->>Screen: Render page 1 items
    end

    Screen->>TQ: onEndReached (scroll to bottom)
    TQ->>API: GET /posts?page=2
    API-->>TQ: Page 2 data + next_page: 3
    TQ->>Cache: Append page 2
    TQ-->>Screen: Render pages 1-2 items

    Screen->>TQ: Pull to refresh
    TQ->>API: GET /posts?page=1 (fresh)
    API-->>TQ: Fresh page 1 data
    TQ->>Cache: Reset pages, store fresh page 1
    TQ-->>Screen: Render fresh items
```

## Optimistic Updates with Rollback

Optimistic updates are the most important UX pattern in the app. When a user performs an action (like, follow, save), the UI updates immediately while the API call is in flight.

```typescript
const useLikePost = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ postId, isLike }) => postsService.likePost(postId, isLike),

    // Step 1: Cancel outgoing queries and save previous state for rollback
    onMutate: async ({ postId, isLike }) => {
      await queryClient.cancelQueries({ queryKey: ['feed'] });
      const previousFeed = queryClient.getQueriesData({ queryKey: ['feed'] });

      // Step 2: Update cache optimistically
      queryClient.setQueriesData({ queryKey: ['feed'] }, (old) => {
        if (!old?.pages) return old;
        return {
          ...old,
          pages: old.pages.map(page => ({
            ...page,
            data: page.data.map((post) =>
              String(post.id) === String(postId)
                ? {
                    ...post,
                    is_liked_post: !post.is_liked_post,
                    total_likes: post.is_liked_post
                      ? Number(post.total_likes) - 1
                      : Number(post.total_likes) + 1,
                  }
                : post
            ),
          })),
        };
      });

      // Step 3: Return context for rollback
      return { previousFeed };
    },

    // Step 4: On error, rollback to previous state
    onError: (err, variables, context) => {
      context?.previousFeed?.forEach(([key, data]) => {
        queryClient.setQueryData(key, data);
      });
      showToast('Failed to update like', 'error');
    },

    // Step 5: On success or error, invalidate to ensure consistency
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['feed'] });
    },
  });
};
```

### Why Optimistic Updates Matter

In social media, every millisecond of perceived latency reduces engagement. When a user taps the like button, they expect to see the heart fill immediately. Waiting for an API round trip (500ms-2000ms on mobile) creates a noticeable delay that feels unresponsive.

Optimistic updates make the app feel fast by:
1. Updating the UI instantly from the cache
2. Confirming with the server in the background
3. Rolling back transparently if the server rejects the change

## Cache Invalidation Strategy

The app uses a structured invalidation strategy to keep the cache consistent without over-fetching.

```mermaid
flowchart TD
    ACTION[User Action] --> OPT[Optimistic Cache Update]
    OPT --> API[API Call]
    API --> SUCCESS{Success?}

    SUCCESS -->|Yes| INVAL[Invalidate Related Queries]
    SUCCESS -->|No| ROLLBACK[Rollback Cache]

    INVAL --> SPECIFIC[Specific Invalidation]
    INVAL --> BROAD[Broad Invalidation]

    SPECIFIC --> |"e.g., invalidate just one post"| POST[['post', postId]]
    BROAD --> |"e.g., invalidate all feeds"| FEED[['feed']]
```

**Invalidation rules:**

| Action | Invalidate | Why |
|--------|-----------|-----|
| Like a post | `['feed']`, `['post', postId]` | Like count changes in feed and detail |
| Create a post | `['feed']`, `['profile', userId]` | New post appears in feed and profile |
| Follow a user | `['user', userId]` | Follow status changes |
| Send a message | `['chat', 'inbox']` | Inbox order and unread count change |
| Clear notifications | `['notifications']`, `['user', 'counts']` | Both lists and counts change |

## Automatic Cache Purge

The app includes a periodic cache purge that runs on every app start. Every 48 hours, all TanStack Query caches are cleared to prevent stale data accumulation.

```typescript
const CACHE_BUST_KEY = 'CACHE_PURGE_TIMESTAMP';
const PURGE_INTERVAL = 1000 * 60 * 60 * 48; // 48 hours

useEffect(() => {
  const checkCachePurge = async () => {
    const lastPurge = await AsyncStorage.getItem(CACHE_BUST_KEY);
    const now = Date.now();

    if (!lastPurge || (now - parseInt(lastPurge)) > PURGE_INTERVAL) {
      queryClient.clear();           // Clear all query caches
      TanStack QueryClient.clear();  // Reset query client state
      await AsyncStorage.setItem(CACHE_BUST_KEY, now.toString());
    }
  };
  checkCachePurge();
}, []);
```

**Why a 48-hour purge?** Over time, the query cache accumulates data from multiple sessions. While TanStack Query's gcTime evicts unused data, a full purge ensures that:
- Old data structures from previous app versions do not cause issues
- The cache does not grow unboundedly
- Users see fresh content at least every 2 days

## Signal Propagation for Request Cancellation

TanStack Query automatically provides an `AbortSignal` to every query function. This signal is passed through to the Axios request, allowing automatic cancellation when:

- The component unmounts
- The query key changes (user navigates away)
- The query is retried (previous attempt is cancelled)

```typescript
const getPosts = (page: number, signal?: AbortSignal) => {
  return apiClient.get('/posts', {
    params: { page },
    signal,  // Pass signal to Axios
    timeout: 15000,
  });
};
```

This prevents:
- Memory leaks from in-flight requests on unmounted components
- Race conditions where an old response overwrites newer data
- Unnecessary network usage

## Related Documents

- For client state: [Zustand Stores](./02-zustand-stores.md)
- For API client details: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
- For caching at scale: [Caching Strategy](../09-performance/01-caching-strategy.md)
- For optimistic updates in posts: [Post Interactions](../06-features/02-posts/03-post-interactions.md)
