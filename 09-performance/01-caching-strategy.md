# Caching Strategy

## Multi-Tier Caching

The application uses a multi-tier caching approach to balance freshness with performance.

```mermaid
flowchart TD
    subgraph TIER1["Tier 1: In-Memory (Fastest)"]
        A[TanStack Query Cache]
        B[Zustand Store]
        C[In-Memory Token]
    end

    subgraph TIER2["Tier 2: Persistent Storage"]
        D[AsyncStorage - Query Cache]
        E[AsyncStorage - User Data]
        F[AsyncStorage - Nav State]
    end

    subgraph TIER3["Tier 3: Secure Storage"]
        G[SecureStore - JWT Token]
    end

    A -->|">persisted"| D
    B -->|">persisted"| E
    C -->|">cold start"| G
```

## Cache Lifecycle

| Cache Type | Location | Duration | Eviction |
|-----------|----------|----------|----------|
| TanStack Query | In-memory | staleTime: 5 min, gcTime: 10 min | Automatic on garbage collection |
| TanStack Persist | AsyncStorage | 48 hours max | Automatic cache purge |
| Zustand Persist | AsyncStorage | Until logout | Manual on logout |
| SecureStore | Encrypted | Until logout | Manual on logout |
| Navigation State | AsyncStorage | Until next navigation | Overwritten on navigation |

## Cache Purge Mechanism

The app automatically clears all query caches every 48 hours to prevent stale data accumulation:

```typescript
const CACHE_BUST_KEY = 'CACHE_PURGE_TIMESTAMP';
const PURGE_INTERVAL = 1000 * 60 * 60 * 48; // 48 hours

useEffect(() => {
  AsyncStorage.getItem(CACHE_BUST_KEY).then(lastPurge => {
    const now = Date.now();
    if (!lastPurge || (now - parseInt(lastPurge)) > PURGE_INTERVAL) {
      queryClient.clear();
      AsyncStorage.setItem(CACHE_BUST_KEY, now.toString());
    }
  });
}, []);
```

## Related Documents

- For TanStack Query: [TanStack Query Cache Strategy](../03-state-management/01-react-query-cache-strategy.md)
- For FlashList: [FlashList Optimization](./02-flash-list-optimization.md)
- For network: [Network Optimization](./04-network-optimization.md)
