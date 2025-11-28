# Problem: Scroll Performance with Long Lists

## The Problem

The feed screen loads posts incrementally (infinite scroll). After scrolling through 50+ posts, the application started exhibiting:

1. **Frame drops**: Scrolling became janky (30-40fps instead of 60fps)
2. **Input lag**: Tapping a like button took 200-500ms to respond
3. **Memory growth**: App memory grew linearly with scroll position
4. **White flashes**: Empty space appeared briefly during fast scroll

The fundamental issue is that React Native's rendering model is single-threaded. The JavaScript thread handles all component rendering, state updates, and event processing. When there are too many visible components, the thread cannot keep up with the 16ms per frame budget (60fps).

```
Frame Timeline (Before Optimization):
┌──────────────────────────────────────────┐
│  Frame 1: 18ms ❌ (2ms over budget)      │
│  Frame 2: 22ms ❌ (6ms over budget)      │
│  Frame 3: 15ms ✅                         │
│  Frame 4: 25ms ❌ (9ms over budget)      │
│  Frame 5: 19ms ❌ (3ms over budget)      │
│  ...                                      │
│  Average: 21ms ❌ (Target: 16ms = 60fps)  │
└──────────────────────────────────────────┘
```

## Root Cause Analysis

Using the React DevTools profiler, three root causes were identified:

### Cause 1: Expensive `onLayout` Calls on Every Item

Every post card had an `onLayout` callback that measured the card's height and stored it in a Zustand store. With 50 visible cards, this meant 50 layout measurements firing simultaneously on every render.

**Fix**: Remove `onLayout` from list items. Use `onLayout` only on the container, not individual items. Pre-calculate item heights.

### Cause 2: Unnecessary Re-renders

Every time the feed fetched new data (infinite scroll), all visible post cards re-rendered — even though only the new items at the bottom had changed. This was caused by:

1. The parent component passing a new `data` array reference every time
2. No `React.memo` on post card components
3. Inline callback functions (`() => handleLike(post.id)`) that create new references on every render

**Fix**: `React.memo` with custom comparator, stable callback references via `useCallback`.

### Cause 3: Heavy Image Processing

Each post card rendered an image at high resolution, then downscaled it using `contentFit: 'cover'`. The downscaling calculation happened on every render.

**Fix**: Pre-calculate image dimensions and cache decoded bitmaps with `expo-image`.

## The Solutions Applied

### Solution 1: Migrate from FlatList to FlashList

As described in [FlashList Performance Tuning](./04-flash-list-performance-tuning.md), FlashList provides view recycling, estimated item sizes, and priority-based rendering.

### Solution 2: Optimize Item Rendering

```typescript
// ❌ BAD: Every prop is a new reference on every render
const renderPost = (post: Post) => (
  <PostCard
    post={post}
    onLike={() => handleLike(post.id)}
    onComment={() => handleComment(post.id)}
  />
);

// ✅ GOOD: Stable component with useCallback
const PostCard = React.memo(
  ({ post, onLike, onComment }: PostCardProps) => {
    return (
      <View style={styles.card}>
        <PostHeader user={post.user} />
        <PostContent text={post.text} media={post.media} />
        <ActionBar
          isLiked={post.isLiked}
          likeCount={post.likeCount}
          onLike={onLike}
          onComment={onComment}
        />
      </View>
    );
  },
  (prev, next) =>
    prev.post.id === next.post.id &&
    prev.post.likeCount === next.post.likeCount &&
    prev.post.isLiked === next.post.isLiked
);

// Stable callbacks for the list
const handleLike = useCallback((postId: string) => {
  likeMutation.mutate(postId);
}, []);

const handleComment = useCallback((postId: string) => {
  navigation.navigate('Comments', { postId });
}, [navigation]);
```

### Solution 3: Use `getItemLayout` for FlashList

Specifying exact item sizes eliminates the need for FlashList to measure items:

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}
  getItemType={(item) => {
    if (item.media?.length > 0) return 'media-post';
    return 'text-post';
  }}
/>
```

### Solution 4: Reduce Image Render Complexity

```typescript
// ❌ BAD: Image re-processes on every render
<Image
  source={{ uri: post.media[0] }}
  style={styles.image}
  contentFit="cover"
/>

// ✅ GOOD: Cached image, fixed dimensions, no onLayout
const IMAGE_SIZE = { width: Dimensions.get('window').width, height: 300 };

<Image
  source={{ uri: post.media[0], cache: 'force-cache' }}
  style={[styles.image, IMAGE_SIZE]}
  contentFit="cover"
  cachePolicy="memory-disk"
/>
```

## Results After Optimization

```
Metric: Before → After
┌──────────────────────────────────────────┐
│ Avg frame time: 21ms → 9ms   (57% less) │
│ FPS: 40fps → 58fps  (45% improvement)    │
│ Memory at 100 items: 420MB → 180MB        │
│ Like button response: 300ms → 15ms       │
│ White flashes: Frequent → None           │
└──────────────────────────────────────────┘
```

## Key Lessons

1. **Profile before optimizing**. The React DevTools profiler shows exactly which components are slow.
2. **`React.memo` is not optional for list items**. Without it, every item re-renders on every data change.
3. **Stable callbacks (`useCallback`) are as important as `React.memo`**. If the parent passes new callback references, `React.memo` cannot skip re-renders.
4. **Avoid `onLayout` on list items**. It fires on every layout pass and blocks the JavaScript thread.
5. **Pre-calculate image dimensions**. `contentFit: 'cover'` with unknown dimensions requires extra calculation.
6. **Test on low-end devices**. Performance on a flagship phone does not reflect real-world performance.

## Related

- [FlashList Optimization](../09-performance/02-flash-list-optimization.md)
- [Caching Strategy](../09-performance/01-caching-strategy.md)
- [Feed Data Flow](../06-features/01-feed/02-feed-data-flow.md)
