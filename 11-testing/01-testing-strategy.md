# Testing Strategy

## Test Architecture

The testing strategy focuses on unit tests and hook tests. The goal is to test business logic in isolation without UI dependencies.

```mermaid
flowchart TD
    subgraph TEST_TYPES["Test Types"]
        UNIT[Unit Tests<br/>Pure functions, utilities]
        HOOK[Hook Tests<br/>Business logic, queries, mutations]
        INTEGRATION[Integration Tests<br/>Feature workflows]
    end

    subgraph MOCKING["Mocking Strategy"]
        API[API Client Mock]
        STORAGE[AsyncStorage/SecureStore Mock]
        NAV[Navigation Mock]
    end

    UNIT --> JEST[Jest]
    HOOK --> RTL[React Native Testing Library]
    INTEGRATION --> RTL

    HOOK --> API
    HOOK --> STORAGE
    HOOK --> NAV
```

## Hook Test Pattern

```typescript
import { renderHook, act, waitFor } from '@testing-library/react-native';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};

it('should fetch feed posts', async () => {
  const { result } = renderHook(() => useHomeFeed(), {
    wrapper: createWrapper(),
  });

  expect(result.current.isLoading).toBe(true);

  await waitFor(() => expect(result.current.isLoading).toBe(false));

  expect(result.current.posts).toBeDefined();
});
```

## Testing Goals

| Aspect | Goal |
|--------|------|
| Hook coverage | All orchestrator hooks tested |
| Service coverage | All service methods tested |
| Utility coverage | Pure utility functions tested |
| Mutation testing | Optimistic update rollback verified |

## Related Documents

- For hooks: [Custom Hooks Overview](../08-hooks-and-patterns/01-custom-hooks-overview.md)
- For API client: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
