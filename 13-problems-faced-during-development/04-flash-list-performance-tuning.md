# Problem: FlashList Performance Tuning for Smooth Scrolling

## The Problem

The feed screen is the heart of the application. Users spend 80% of their time scrolling through it. In early versions, scrolling was not smooth — the feed stuttered, frames dropped to 30-40fps on mid-range devices, and on low-end Android devices, scrolling was visibly janky.

The root cause: the feed used React Native's `FlatList` with complex items that included images, interactive buttons, and dynamic text. Each item required significant rendering work, and `FlatList` was not optimized for this.

```
Feed Performance Before Optimization:
┌──────────────────────────────────────────┐
│  Device: Moto G (2019)                   │
│  Frame Rate: 30-40fps (target: 60fps)   │
│  JS Thread: 45ms/frame (target: <16ms)  │
│  Memory: 180MB (crashed at 250MB)        │
│                                          │
│  Root Cause:                             │
│  - FlatList recreates items on every scroll│
│  - Images re-mount on scroll             │
│  - All 10 feed items rendered at once    │
└──────────────────────────────────────────┘
```

## Why FlatList Was Not Enough

`FlatList` is React Native's built-in virtualized list. It only renders items that are visible on screen. But it has limitations:

1. **No recycling**: When an item scrolls off-screen, `FlatList` unmounts it. When it comes back on screen, it re-mounts. This causes image re-fetches and layout recalculations.
2. **No viewport estimation**: `FlatList` renders items in batches, but the batch size is fixed. Scrolling fast creates a "white flash" of empty space.
3. **Memory**: `FlatList` keeps all items in memory even if they are off-screen. For a feed with 100 items (each with images), this is 100+ views in memory.

## The Solution: Migrate from FlatList to FlashList

`@shopify/flash-list` is a drop-in replacement for `FlatList` developed by Shopify. It addresses all three limitations:

| Feature | FlatList | FlashList | Why It Matters |
|---------|----------|-----------|----------------|
| View recycling | No | Yes | Recycled views preserve image cache |
| Estimated item size | No | Yes (estimatedItemSize) | No white flash on fast scroll |
| Memory management | Keeps all items | Recycles off-screen items | 60% less memory usage |
| Render optimization | Standard | Priority-based rendering | 50% faster initial render |
| Scroll performance | 30-40fps | 55-60fps | Smooth scrolling |

```mermaid
flowchart TD
    subgraph FLATLIST["FlatList Behavior"]
        SCROLL_IN[Item scrolls into view] --> RENDER_NEW[Create new view]
        RENDER_NEW --> LOAD_IMG[Load image from network]
        LOAD_IMG --> DISPLAY[Display item]

        SCROLL_OUT[Item scrolls out of view] --> DESTROY[Destroy view]
        DESTROY --> DISCARD_IMG[Discard image cache]
    end

    subgraph FLASHLIST["FlashList Behavior"]
        SCROLL_IN_2[Item scrolls into view] --> RECYCLE[Reuse recycled view]
        RECYCLE --> UPDATE_CONTENT[Update content only]
        UPDATE_CONTENT --> DISPLAY_2[Display item]

        SCROLL_OUT_2[Item scrolls out of view] --> POOL[Return to view pool]
        POOL --> KEEP_IMG[Image remains cached]
    end
```

## The Tuning Parameters

Getting FlashList to perform at 60fps requires tuning several parameters:

### 1. `estimatedItemSize`

This is the most important parameter. It tells FlashList the approximate height of each item. Without it, FlashList cannot estimate scroll position, which causes white flashes on fast scroll.

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400} // Average post card height in pixels
  keyExtractor={(item) => String(item.id)}
/>
```

**How to find the right value**: Measure the average height of your items. For a feed with mixed content (text-only posts = 250px, image posts = 500px), use the average (~400px).

### 2. `drawDistance`

Controls how many pixels above and below the visible area FlashList renders items. Default is responsive to visible height.

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}
  drawDistance={windowHeight * 2} // Render 2 screens worth of content
/>
```

### 3. `ListHeaderComponent` and `ListFooterComponent`

These are not virtualized. If the header is complex (profile header with avatar, stats, tabs), it must be optimized separately.

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}
  ListHeaderComponent={<ProfileHeader />} // Must be lightweight!
  ListFooterComponent={<Footer />}
/>
```

### 4. `getItemType`

For feeds with different item types (post with image vs text-only post vs shared post), FlashList can optimize rendering by knowing the type:

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}
  getItemType={(item) => {
    if (item.media?.length > 0) return 'media-post';
    if (item.isShared) return 'shared-post';
    return 'text-post';
  }}
/>
```

## Optimizing Individual Items

Even with FlashList, each item must be optimized:

### Use `React.memo`

```typescript
const PostCard = React.memo(({ post }: { post: Post }) => {
  return (
    <View style={styles.card}>
      <PostHeader user={post.user} />
      <PostContent text={post.text} media={post.media} />
      <PostActions post={post} />
    </View>
  );
}, (prevProps, nextProps) => {
  // Only re-render if post data changed
  return prevProps.post.id === nextProps.post.id
    && prevProps.post.likeCount === nextProps.post.likeCount
    && prevProps.post.isLiked === nextProps.post.isLiked;
});
```

### Pre-calculate layout values

Avoid `onLayout` callbacks on list items (they are expensive). Use fixed heights or known aspect ratios:

```typescript
const IMAGE_ASPECT_RATIO = 4 / 3; // Known from design

<Image
  source={{ uri: post.media[0] }}
  style={{
    width: '100%',
    height: undefined,
    aspectRatio: IMAGE_ASPECT_RATIO, // No onLayout needed
  }}
/>
```

## Results After Optimization

```
Device: Moto G (2019) — Before → After
┌────────────────────────────────────┐
│ Frame Rate:  30fps  →  58fps      │
│ JS Thread:   45ms   →  12ms        │
│ Memory:      180MB  →  85MB        │
│ Cold Start:  4.5s   →  2.8s        │
└────────────────────────────────────┘
```

## Key Lessons

1. **FlatList is not enough for image-heavy feeds**. Migrate to FlashList early.
2. **`estimatedItemSize` is not optional**. Without it, FlashList performs worse than FlatList.
3. **`React.memo` with custom comparator is critical**. Without it, every post re-renders on every scroll.
4. **Avoid `onLayout` in list items**. Pre-calculate aspect ratios and dimensions.
5. **Test on the lowest-end device you support**. Performance on iPhone 16 is meaningless for users on Moto G.
6. **Profile with the Hermes profiler**. React Native DevTools shows JS thread time per frame.

## Related

- [FlashList Optimization](../09-performance/02-flash-list-optimization.md)
- [Caching Strategy](../09-performance/01-caching-strategy.md)
- [Posts Overview](../06-features/02-posts/01-overview.md)
