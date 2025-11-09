# Network Optimization

## Request Optimization

The application optimizes network requests at multiple levels: caching, timeout, retry, cancellation, and offline behavior.

```mermaid
flowchart TD
    REQUEST[API Request] --> CACHE{In TanStack Cache?}

    CACHE -->|Fresh| RETURN[Return cached]
    CACHE -->|Stale or miss| API[Make API call]

    API --> TIMEOUT{Timeout?}
    TIMEOUT -->|General| T60[60 second timeout]
    TIMEOUT -->|Feed| T15[15 second timeout]
    TIMEOUT -->|Upload| NONE[No timeout]

    API --> CANCEL{Component unmounted?}
    CANCEL -->|Yes| ABORT[Abort via AbortController]

    API --> RETRY{Failed?}
    RETRY -->|Yes, retriable| RETRY2[Retry with backoff]
    RETRY -->|No| ERROR[Return error]

    RETRY2 --> API
```

## Timeout Strategy

| Request Type | Timeout | Rationale |
|-------------|---------|-----------|
| General API | 60 seconds | Covers slow connections |
| Feed queries | 15 seconds | Fail fast for feed |
| Media upload | No timeout | Large files need time |

## Request Cancellation

TanStack Query provides automatic cancellation via AbortSignal:

```typescript
const getPosts = (page: number, signal?: AbortSignal) => {
  return apiClient.get('/posts', { params: { page }, signal, timeout: 15000 });
};
```

## Offline-First Behavior

TanStack Query is configured with `networkMode: 'offlineFirst'` which returns cached data when offline and re-fetches when connectivity returns.

## Related Documents

- For caching strategy: [Caching Strategy](./01-caching-strategy.md)
- For FlashList: [FlashList Optimization](./02-flash-list-optimization.md)
- For API client: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
