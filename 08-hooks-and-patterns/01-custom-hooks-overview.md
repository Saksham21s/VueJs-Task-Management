# Custom Hooks Overview

## Hook Architecture

Hooks are the backbone of the business logic layer. They orchestrate data fetching, state management, side effects, and user interactions.

```mermaid
flowchart TD
    SCREEN[Screen Component] --> ORCH[Orchestrator Hook]
    ORCH --> SUB1[Sub-hook: Data Fetching]
    ORCH --> SUB2[Sub-hook: Actions/Mutations]
    ORCH --> SUB3[Sub-hook: Derived State]
    ORCH --> SUB4[Sub-hook: Lifecycle]

    SUB1 --> SERVICE[Service Layer]
    SUB2 --> SERVICE
    SUB3 --> MEMO[useMemo / Selectors]
    SUB4 --> EFFECT[useEffect]

    SERVICE --> API[External APIs]
```

## Hook Categories

| Category | Location | Example | Responsibility |
|----------|----------|---------|----------------|
| Feature Orchestrators | `src/features/*/hooks/` | `useChatRoom`, `useFeedScreen`, `useLoginForm` | Compose sub-hooks into a single return value |
| Feature Sub-hooks | `src/features/*/hooks/` | `useMessagesQuery`, `useRealtimeMessages` | Single responsibility: query, mutation, data transform |
| Shared Hooks | `src/hooks/` | `useAuth`, `usePushNotifications`, `useUserCounts` | Reusable across features |
| Context Hooks | `src/hooks/` | `useUIState`, `useUIActions` | Access context providers |

## The Orchestrator Pattern

```typescript
const useFeedScreen = () => {
  // 1. Data fetching sub-hook
  const { posts, isLoading, refresh } = useFeedPosts();

  // 2. Scroll behavior sub-hook
  const { handleScroll, isHeaderVisible } = useScrollBehavior();

  // 3. Navigation sub-hook
  const { navigateToPost, navigateToProfile } = useFeedNavigation();

  // Combine into clean return value
  return {
    posts,
    isLoading,
    isHeaderVisible,
    onScroll: handleScroll,
    onRefresh: refresh,
    onPostPress: navigateToPost,
    onProfilePress: navigateToProfile,
  };
};
```

## Related Documents

- For data fetching: [Data Fetching Hooks](./02-data-fetching-hooks.md)
- For scroll management: [Scroll Management](./03-scroll-management.md)
- For layer architecture: [Layer Architecture](../01-architecture/02-layer-architecture.md)
