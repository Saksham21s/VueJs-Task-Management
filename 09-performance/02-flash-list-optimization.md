# FlashList Optimization

## Why FlashList

`@shopify/flash-list` replaces FlatList for all scrollable content. FlashList is significantly faster because it:

1. Recycles views instead of creating new ones
2. Uses estimated sizes for initial render optimization
3. Pre-renders items outside the viewport
4. Minimizes memory usage through aggressive recycling

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}
  drawDistance={3000}
  keyExtractor={(item) => String(item.id)}
  onEndReached={fetchMore}
  onEndReachedThreshold={0.5}
  removeClippedSubviews={true}
/>
```

## FlashList vs FlatList

| Feature | FlatList | FlashList |
|---------|----------|-----------|
| View recycling | Limited | Full (by type) |
| Memory usage | Higher | Lower |
| Scroll at 1000 items | Drops frames | Smooth |
| Initial render | Renders all visible | Estimates then measures |
| estimatedItemSize | Not required | Required |

## Related Documents

- For caching strategy: [Caching Strategy](./01-caching-strategy.md)
- For network optimization: [Network Optimization](./04-network-optimization.md)
