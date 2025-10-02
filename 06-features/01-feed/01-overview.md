# Feed System Overview

## Feed Types

The application has four distinct feed types, each serving a different content discovery purpose:

| Feed Type | Purpose | Data Source | Pagination |
|-----------|---------|-------------|------------|
| Home | Primary content feed showing posts from followed users | `GET /posts` | Page-based |
| Regional | Location-based content from user's selected regions | `GET /regions/feed/{id}` | Page-based |
| Trending | Popular posts driven by hashtag velocity | `GET /popular-feed` | Page-based |
| Saved | User's bookmarked posts | `GET /saved-posts` | Page-based |

## Feed Architecture

```mermaid
flowchart TD
    subgraph UI["Presentation"]
        FS[Feed Screen]
        PC[PostCard Component]
        FL[FlashList]
        SK[Skeleton Loader]
    end

    subgraph HOOKS["Business Logic"]
        UF[useUnifiedFeed]
        SA[useScrollBehavior]
        PA[usePostActions]
    end

    subgraph SERVICES["Service Layer"]
        FSVC[feedService]
        RSVC[regionalService]
        HSVC[hashtagService]
        PSVC[postsService]
    end

    subgraph CACHE["Cache Layer"]
        TQ[TanStack Query]
        AC[AsyncStorage Persist]
    end

    subgraph API["External"]
        REST[REST API]
    end

    FS --> FL
    FL --> PC
    FS --> SK

    FS --> UF
    FS --> SA
    PC --> PA

    UF --> FSVC
    UF --> RSVC
    UF --> HSVC
    UF --> PSVC

    FSVC --> TQ
    RSVC --> TQ
    HSVC --> TQ
    PSVC --> TQ

    TQ --> AC
    TQ --> REST
```

## Unified Feed Hook

All four feed types use the same `useUnifiedFeed` hook. The feed type is determined by a parameter, and the hook routes to the correct service:

```typescript
const useUnifiedFeed = (type = 'home', params = {}) => {
  const queryKey = ['feed', type, ...(type === 'regional' ? [params.regionId, params.isState] : [])];

  const query = useInfiniteQuery({
    queryKey,
    queryFn: ({ pageParam = 1, signal }) => {
      switch (type) {
        case 'trending':
        case 'popular':
          return feedService.getPopularPosts(pageParam, signal);
        case 'saved':
          return feedService.getSavedPosts(pageParam, signal);
        case 'regional':
          return regionalService.getRegionalFeed(
            params.regionId, params.isState, pageParam, signal
          );
        case 'hashtag':
          return hashtagService.getHashtagPosts(params.tagName, pageParam, signal);
        default:
          return feedService.getHomePosts(pageParam, signal);
      }
    },
    initialPageParam: 1,
    getNextPageParam: (lastPage) => {
      // Handle multiple API response formats
      const nextParam = lastPage?.next_page ?? lastPage?.data?.next_page;
      return nextParam && !isNaN(Number(nextParam)) ? Number(nextParam) : undefined;
    },
    staleTime: 1000 * 60 * 3,   // 3 minutes for feed
    gcTime: 1000 * 60 * 30,      // 30 minutes cache
  });

  // Flatten paginated data
  const items = useMemo(() => {
    return query.data?.pages?.flatMap(page => {
      if (Array.isArray(page.data)) return page.data;
      if (page.data && Array.isArray(page.data.data)) return page.data.data;
      if (Array.isArray(page.posts)) return page.posts;
      return [];
    }) || [];
  }, [query.data]);

  return { items, isLoading: query.isLoading, isRefreshing: query.isRefetching,
    hasNextPage: query.hasNextPage, fetchMore: query.fetchNextPage, refresh: query.refetch };
};
```

## Feed Types In Detail

### Home Feed

The primary feed shows posts from users the current user follows. It uses cursor-based pagination with TanStack Query's `useInfiniteQuery`.

**Behavior:**
- Posts ordered by recency (most recent first)
- Pull-to-refresh resets the feed
- Infinite scroll loads the next page
- Skeleton loading on initial load
- Optimistic updates for likes, saves, and echoes

### Regional Feed

Posts tagged with specific geographic regions. Users select regions during onboarding and can customize their regional preferences.

**Region hierarchy:** Continent -> Country -> State -> City

### Trending Feed

Posts organized by trending hashtags. The trending algorithm considers:
- Recent post velocity (likes, comments, shares)
- Time decay (more recent activity weighted higher)
- Regional relevance (optional, based on user's selected regions)

### Saved Feed

A personal collection of posts the user has bookmarked. Uses the same infinite scroll pattern as the home feed but fetches from the `/saved-posts` endpoint.

## Related Documents

- For feed data flow: [Feed Data Flow](./02-feed-data-flow.md)
- For regional feed: [Regional Feed](./03-regional-feed.md)
- For trending and hashtags: [Trending and Hashtags](./04-trending-hashtags.md)
- For post interactions: [Post Interactions](../02-posts/03-post-interactions.md)
- For caching: [TanStack Query Cache Strategy](../../03-state-management/01-react-query-cache-strategy.md)
