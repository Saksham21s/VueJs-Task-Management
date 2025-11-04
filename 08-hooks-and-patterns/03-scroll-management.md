# Scroll Management

## Scroll Behavior Architecture

The scroll management system controls header and footer visibility based on scroll direction. It uses refs for performance and Zustand/Context for state sharing.

```mermaid
flowchart TD
    SCROLL[User scrolls] --> HANDLER[handleScroll]
    HANDLER --> CHECK{Scroll direction?}

    CHECK -->|Down| HIDE[Hide Header + Footer]
    CHECK -->|Up| SHOW[Show Header + Footer]
    CHECK -->|At top| RESET[Reset to visible]

    HIDE --> STATE[Update UI store]
    SHOW --> STATE
    RESET --> STATE

    STATE --> HEADER[Header component]
    STATE --> FOOTER[Footer component]
```

## Implementation

```typescript
const useScrollBehavior = () => {
  const lastOffset = useRef(0);
  const visibilityRef = useRef({ header: true, footer: true, isLocked: false });

  const handleScroll = useCallback((event) => {
    if (visibilityRef.current.isLocked) return;

    const currentOffset = event.nativeEvent.contentOffset.y;
    const diff = currentOffset - lastOffset.current;

    // Reset at top
    if (currentOffset <= 50) {
      if (!visibilityRef.current.header) {
        setHeaderVisible(true);
        setFooterVisible(true);
        visibilityRef.current = { header: true, footer: true, isLocked: false };
      }
      lastOffset.current = currentOffset;
      return;
    }

    // Sensitivity threshold to avoid flicker
    if (Math.abs(diff) < 5) return;

    if (diff > 0) {
      // Scrolling down -- hide
      if (visibilityRef.current.header) {
        setHeaderVisible(false);
        setFooterVisible(false);
        visibilityRef.current = { header: false, footer: false, isLocked: false };
      }
    } else {
      // Scrolling up -- show
      if (!visibilityRef.current.header) {
        setHeaderVisible(true);
        setFooterVisible(true);
        visibilityRef.current = { header: true, footer: true, isLocked: false };
      }
    }

    lastOffset.current = currentOffset;
  }, []);

  return { handleScroll };
};
```

## Related Documents

- For hook overview: [Custom Hooks Overview](./01-custom-hooks-overview.md)
- For UI store: [Zustand Stores](../03-state-management/02-zustand-stores.md)
- For reusable patterns: [Reusable Patterns](../07-ui-design-system/05-reusable-patterns.md)
